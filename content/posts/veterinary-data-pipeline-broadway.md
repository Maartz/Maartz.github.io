+++
title = "Syncing old veterinary software with Elixir and Broadway"
date = 2025-12-29
description = "CSV files, a bit of Rust, and a lot of bookings"
+++

When I worked for a veterinary booking platform, I had to solve a problem that looks boring on paper: get the bookings out of the software that the vets already use.

This kind of software is called a PMS, for *Practice Management System*. It runs on a Windows machine at the back of the clinic, it's been there for years, and of course it doesn't have a REST API.

There was already a sync. It worked, until it didn't, and then a vet would call support. That's how we knew.

So I rebuilt it with CSV files, a bit of Rust and Broadway. Let me show you how.

## Is it done yet?

In the first version, the PMS was in charge. It told our API to start, and then it asked again and again if we were done.

```
┌─────────────────┐         ┌─────────────────┐
│   PMS (Legacy)  │────────▶│   Booking API   │
│   On-Premise    │ "sync!" │                 │
└─────────────────┘         └────────┬────────┘
        │                            │
        │ poll poll poll             │ ???
        │◀───────────────────────────┘
        │
   "is it done yet?"
   "is it done yet?"
   "is it done yet?"
```

The main issue is that we couldn't see anything. No dashboard, no metrics. When a sync failed, the only alert we had was the phone.

We couldn't control anything either. The PMS decided when to sync and how much to send. If one of them came with 50,000 records at once, the API would slow down to a crawl, or crash. And since every vendor did things a bit differently, the code was full of special cases.

On top of that, a booking never comes alone. To create one, you need:

- an owner
- an animal, and an owner can have several of them
- the availabilities of the vet, and the unavailabilities
- a reason: vaccination, surgery, checkup...

They depend on each other, so you have to create them in the right order. And each of them can fail.

## We can't call them

The obvious answer is to turn it around, and go fetch the data ourselves. But these machines are in the clinics, behind a firewall. There's nothing to call.

*So what can they all do?*

Well, they can write a file. Even the oldest software out there knows how to export a CSV. So that's what we asked for: write your files, drop them in an S3 bucket, and we'll do the rest.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           DATA PIPELINE                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌──────────┐     ┌──────────────┐     ┌─────────────┐     ┌─────────────┐  │
│  │   PMS    │     │     S3       │     │    Rust     │     │   AWS SQS   │  │
│  │ (Legacy) │────▶│   Bucket     │────▶│   Lambda    │────▶│   Queues    │  │
│  │          │     │              │     │             │     │             │  │
│  └──────────┘     └──────────────┘     └─────────────┘     └─────────────┘  │
│    drops CSVs      /pms-001/             chunks &           one queue       │
│    per topic       /pms-002/             routes             per PMS         │
│                    /pms-003/                                                │
│                                                                             │
│                                                     │                       │
│                                                     ▼                       │
│                                          ┌─────────────────┐                │
│          ┌─────────────────┐             │     Elixir      │                │
│          │   Result Box    │◀────────────│    Broadway     │                │
│          │   (OK / KO)     │             │   Consumers     │                │
│          └─────────────────┘             └─────────────────┘                │
│           PMS reads back                   backpressure                     │
│           our IDs                          circuit breaker                  │
│                                            ordered processing               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

Let's go through it, from left to right.

## CSV files, with a number

Each PMS has its own folder, with one file per topic:

```
/pms-001/
  ├── 001_owners.csv
  ├── 002_animals.csv
  ├── 003_availability.csv
  ├── 004_unavailability.csv
  ├── 005_reasons.csv
  ├── 006_hospitals.csv
  └── 007_bookings.csv
```

The numbers are not there to look nice, they give the order. You can't create an animal if you don't know its owner, and you can't create a booking without everything else.

## A bit of Rust

When a file lands in the bucket, it wakes up a Lambda. Its job is simple: read the CSV, cut it into chunks of 500 records, and send them to a queue.

Why Rust? Because it starts in around 10 ms, when something on the JVM needs more like half a second. And because some of these files are big, so I wanted to know how much memory it would take.

It's not the real code, but it looks like this:

```rust
// Pseudocode - actual implementation was more involved
fn handle_s3_event(event: S3Event) -> Result<()> {
    let pms_id = extract_pms_id(&event.bucket_key)?;
    let topic = extract_topic(&event.bucket_key)?;
    
    // Read CSV and chunk into manageable batches
    let records = read_csv(&event)?;
    let chunks = records.chunks(500);
    
    // Get or create dedicated queue for this PMS
    let queue_url = ensure_queue_exists(pms_id)?;
    
    for (index, chunk) in chunks.enumerate() {
        let message = Message {
            pms_id,
            topic,
            sequence: index,
            total_chunks: chunks.len(),
            records: chunk,
        };
        
        sqs.send_message(queue_url, message)?;
    }
    
    Ok(())
}
```

The line that matters is `ensure_queue_exists`. Each PMS has its own queue. If one of them sends garbage, the others don't even notice. We can see which one is late, and we can pause it without touching the rest.

## Broadway

Now we've got queues full of messages, and it's time for some Elixir. [Broadway](https://hexdocs.pm/broadway/) is made for exactly this: it takes messages from somewhere, processes them in parallel, and puts them in batches at the end.

```elixir
defmodule Booking.SyncPipeline do
  use Broadway

  alias Broadway.Message

  @impl true
  def start_link(opts) do
    pms_id = Keyword.fetch!(opts, :pms_id)
    queue_url = Keyword.fetch!(opts, :queue_url)

    Broadway.start_link(__MODULE__,
      name: :"sync_pipeline_#{pms_id}",
      producer: [
        module: {
          BroadwaySQS.Producer,
          queue_url: queue_url,
          config: [region: "eu-west-1"]
        },
        concurrency: 1
      ],
      processors: [
        default: [concurrency: 10]
      ],
      batchers: [
        ok: [concurrency: 2, batch_size: 100],
        ko: [concurrency: 1, batch_size: 50]
      ],
      context: %{pms_id: pms_id}
    )
  end

  @impl true
  def handle_message(_, %Message{data: data} = message, context) do
    case process_record(data, context.pms_id) do
      {:ok, platform_id} ->
        message
        |> Message.update_data(fn _ -> {data, platform_id} end)
        |> Message.put_batcher(:ok)

      {:error, reason} ->
        message
        |> Message.update_data(fn _ -> {data, reason} end)
        |> Message.put_batcher(:ko)
    end
  end

  @impl true
  def handle_batch(:ok, messages, _batch_info, context) do
    # Write successful syncs to OK mailbox
    results = Enum.map(messages, fn %{data: {original, platform_id}} ->
      %{original_id: original.id, platform_id: platform_id}
    end)

    write_to_mailbox(context.pms_id, :ok, results)
    messages
  end

  @impl true
  def handle_batch(:ko, messages, _batch_info, context) do
    # Write failures to KO mailbox for retry/investigation
    errors = Enum.map(messages, fn %{data: {original, reason}} ->
      %{original_id: original.id, error: reason}
    end)

    write_to_mailbox(context.pms_id, :ko, errors)
    messages
  end
end
```

Each message goes through `handle_message/3`. If it worked, it goes to the `:ok` batcher with the ID we gave it. If it didn't, it goes to `:ko` with the reason. A bad record doesn't stop the others.

And here's the best part. Broadway only asks for new messages when it has room for them. So if a PMS sends 50,000 records, they wait in the queue and we take them at our own pace. That's called backpressure, and we get it for free.

*Just a minute... 10 processors in parallel? What about the order?*

Broadway doesn't guarantee any order when it works in parallel, so we had to take care of it. It's not in the code above, but the rule is simple: as long as the owners are not OK, we don't start the animals. And as long as the animals are not OK, we don't start the next file.

Inside a file, it's another story. An owner doesn't depend on another owner, so we can process several chunks of owners at the same time. One step after the other, but each step goes as fast as it can.

## Born in 1842

Old data is full of surprises. One day, a PMS sent us animals born in 1842. That's a very old cat.

One bad record is fine, it goes to `:ko` and we move on. But if a third of them are bad, someone probably exported the wrong file, and it's better to stop and have a look. That's the job of the circuit breaker:

```elixir
defmodule Booking.CircuitBreaker do
  require Logger

  # 30% of errors on the last 100 records
  @error_threshold 0.3

  def check(pms_id) do
    case get_error_rate(pms_id) do
      rate when rate > @error_threshold ->
        Logger.warning("Circuit OPEN for #{pms_id}: #{rate * 100}% error rate")
        pause_pipeline(pms_id)
        notify_ops_team(pms_id, rate)
        :circuit_open

      _ ->
        :ok
    end
  end
end
```

Above 30% of errors, we pause this PMS and we get an alert. Only this one, the others keep going.

## Giving the IDs back

There's one missing part. The PMS needs to know which ID we gave to each record, otherwise it can't update a booking later.

So we did the same thing the other way around, with files in a bucket:

```
/results/pms-001/
  ├── ok/
  │   ├── 2024-01-15T10:30:00_owners.json
  │   ├── 2024-01-15T10:30:05_animals.json
  │   └── 2024-01-15T10:31:00_bookings.json
  └── ko/
      └── 2024-01-15T10:30:02_animals_errors.json
```

The PMS comes to read them when it wants. Yes, it's still polling. But it's polling a bucket and not our API, and S3 doesn't mind.

## So, did it work?

It did. At least three PMS were syncing this way. The first sync brings between 8,000 and 20,000 bookings, and after that it's 100 to 500 each time. And remember, a booking never comes alone: 20,000 bookings is more like 100,000 records.

We also got our dashboards, with CloudWatch and Grafana. When something failed, there was a graph for it, and not only a phone.

## Wrap up

What I keep from this one is that flat files are underrated. Nobody will clap if you talk about CSV at a conference, but everything can write one, even a machine nobody dares to restart.

And if you have to deal with several clients like this, give each of them a queue. It's a bit more to manage, but the day one of them is late, you know which one.

As for Rust and Elixir, they work really well together. Rust for the small thing that has to start fast, Elixir for everything that runs all day long.

Until the next one!
