+++
title = "20 microservices, a Rails monolith, and what Elixir would have changed"
date = 2025-12-18
description = "Redis, RabbitMQ, Sidekiq, Go... and what the BEAM already has in the box"
+++

I once worked on a mobility platform, with rides and food delivery. On paper, it was impressive: 20 microservices, 10 of them in Go, a big Rails monolith in the middle, Redis everywhere and RabbitMQ to connect all this.

In real life, we spent more time taking care of the infrastructure than writing features.

Let me show you what it looked like, and what I'd do today.

## What we had

```
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer                          │
└─────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│  Rails API    │    │  Rails API    │    │  Rails API    │
│  (Puma x16)   │    │  (Puma x16)   │    │  (Puma x16)   │
└───────────────┘    └───────────────┘    └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌───────────────┐    ┌───────────────┐
│    Redis      │    │   RabbitMQ    │    │  PostgreSQL   │
│  (sessions,   │    │  (job queue,  │    │   (data)      │
│   cache)      │    │   pub/sub)    │    │               │
└───────────────┘    └───────────────┘    └───────────────┘
        │                     │
        │     ┌───────────────┴───────────────┐
        │     │                               │
        ▼     ▼                               ▼
┌───────────────────┐              ┌───────────────────┐
│   Go Services     │              │   Go Services     │
│  (concurrency,    │     ...      │  (workers,        │
│   real-time)      │              │   processing)     │
└───────────────────┘              └───────────────────┘
         x10 Go services
```

I don't want to blame anyone here, because each box has a good reason to exist.

Rails isn't great when you need to do a lot of things at the same time, so we wrote services in Go. We needed a cache shared by all the servers, so we added Redis. The services had to talk to each other, so we added RabbitMQ. And we needed background jobs, so we had Sidekiq.

Each time, there's a problem and the tool that solves it. It makes sense. And one day you look at the whole picture, and you've got 21 things to deploy.

## Then I watched a talk

One day I came across [The Soul of Erlang and Elixir](https://www.youtube.com/watch?v=JvBT4XBdoUE), by Saša Jurić. If you haven't seen it, close this tab and go watch it. I'll wait.

There's a table in his book, *Elixir in Action*, that says the same thing. He compares two real servers:

| What we need | Server A | Server B |
|---|---|---|
| HTTP server | Nginx and Phusion Passenger | Erlang |
| Request processing | Ruby on Rails | Erlang |
| Long-running requests | Go | Erlang |
| Server-wide state | Redis | Erlang |
| Persistable data | Redis and MongoDB | Erlang |
| Background jobs | Cron, Bash scripts, and Ruby | Erlang |
| Service crash recovery | Upstart | Erlang |

Server A looked a lot like us. So let's take our boxes one by one.

### Redis

We used it for the cache, the sessions, the counters and the locks. In Rails, it looks like this:

```ruby
# Rails + Redis
Rails.cache.fetch("user:#{id}", expires_in: 1.hour) do
  User.find(id).to_json
end
```

The BEAM comes with ETS, which is a table in memory, right there in the runtime:

```elixir
# Elixir + native ETS
:ets.new(:users_cache, [:set, :public, :named_table])
:ets.insert(:users_cache, {user_id, user_data})
:ets.lookup(:users_cache, user_id)
```

There's no server to install and no network in between. And if you want your data to expire after a while, there's Cachex on top of it:

```elixir
Cachex.put(:my_cache, "user:#{id}", user_data, expire: :timer.hours(1))
Cachex.get(:my_cache, "user:#{id}")
```

There's a catch though. An ETS table lives on one node. If you have three servers, you have three caches. Most of the time it's fine for a cache, but not for a lock.

### Puma

```ruby
# config/puma.rb
workers 4
threads 5, 16
# Max: 4 * 16 = 64 simultaneous requests per server
```

Here, one request takes one thread. So with 4 workers and 16 threads, we can handle 64 requests at the same time, and the next one waits.

In Phoenix, each connection has its own process. Not a process of your OS, a BEAM one, which starts at around 2 KB. You can have hundreds of thousands of them on one machine. WhatsApp went up to 2 million connections on a single server.

### Go

We wrote 10 services in Go, mostly to do things in parallel. Something like this:

```go
// Go: channels for communication
func worker(jobs <-chan Job, results chan<- Result) {
    for job := range jobs {
        results <- process(job)
    }
}

func main() {
    jobs := make(chan Job, 100)
    results := make(chan Result, 100)

    for i := 0; i < 10; i++ {
        go worker(jobs, results)
    }
}
```

Goroutines and channels are nice, nothing to say. Now, the same idea in Elixir:

```elixir
jobs
|> Task.async_stream(&process/1, max_concurrency: 10)
|> Enum.to_list()
```

Processes that send messages to each other, that's what Erlang has been doing since the 80s.

And there's something you don't get with goroutines: supervisors. If a process crashes, someone is there to start it again. In Go, you have to take care of that yourself.

### RabbitMQ

With Ruby, we used Bunny:

```ruby
# Rails + Bunny (RabbitMQ)
connection = Bunny.new
connection.start
channel = connection.create_channel
queue = channel.queue("events")

queue.subscribe do |info, properties, body|
  process_event(JSON.parse(body))
end
```

Phoenix has PubSub, and it works across the nodes of a cluster:

```elixir
# Phoenix PubSub - natively distributed
Phoenix.PubSub.subscribe(MyApp.PubSub, "events")
Phoenix.PubSub.broadcast(MyApp.PubSub, "events", {:new_event, data})

# In a GenServer or LiveView
def handle_info({:new_event, data}, state) do
  # Process the event
  {:noreply, state}
end
```

Be careful, it's not the same thing. PubSub doesn't keep anything. If nobody's listening, the message is gone. When you can't lose a message, keep a real queue, and put Broadway in front of it. But when it's just "hey, this has changed", PubSub is enough.

### Sidekiq

```ruby
# Rails + Sidekiq
class HardWorker
  include Sidekiq::Worker

  def perform(user_id)
    # Long-running task
  end
end

HardWorker.perform_async(user_id)
```

In Elixir, if you just want to do something on the side, start a process:

```elixir
# Elixir - no external dependency
Task.start(fn ->
  # Long-running task in a separate process
  process_user(user_id)
end)

# Or with supervision for resilience
Task.Supervisor.start_child(MyApp.TaskSupervisor, fn ->
  process_user(user_id)
end)
```

But if you deploy in the middle of it, the job is lost. When it has to survive that, or be retried, there's Oban. It keeps the jobs in your PostgreSQL:

```elixir
# Oban - database-backed persistent jobs
defmodule MyApp.Workers.EmailWorker do
  use Oban.Worker

  @impl Oban.Worker
  def perform(%Oban.Job{args: %{"user_id" => user_id}}) do
    send_email(user_id)
    :ok
  end
end

%{user_id: 123}
|> MyApp.Workers.EmailWorker.new()
|> Oban.insert()
```

## What it could have been

```
┌─────────────────────────────────────────────────────────────┐
│                      Load Balancer                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                    Phoenix Application                      │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Web       │  │  Channels   │  │  LiveView   │         │
│  │  (API)      │  │  (WebSocket)│  │  (Real-time)│         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │    ETS      │  │  PubSub     │  │ GenServers  │         │
│  │  (Cache)    │  │  (Events)   │  │  (Workers)  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│                                                             │
│  ┌─────────────┐  ┌─────────────┐                          │
│  │   Oban      │  │ Supervisors │                          │
│  │  (Jobs)     │  │ (Recovery)  │                          │
│  └─────────────┘  └─────────────┘                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                     ┌───────────────┐
                     │  PostgreSQL   │
                     └───────────────┘
```

Let's count:

| | Our stack | With Elixir |
|---|---|---|
| Services to deploy | 21 | 1 |
| Where the data lives | PostgreSQL and Redis | PostgreSQL |
| Message brokers | RabbitMQ | none |
| Languages | Ruby and Go | Elixir |

I'm not saying that microservices are bad. If you have ten teams that don't want to wait for each other, go for it. But we were a small team, and we paid the price of a big one.

## What if it crashes?

That's the question everybody asks when you say "one single app". If everything is in the same place, one bug takes everything down, right?

Well, no. Processes don't share anything:

```elixir
# A process that crashes
spawn(fn ->
  raise "Boom!"  # This process dies
end)

# Others continue as if nothing happened
spawn(fn ->
  :timer.sleep(1000)
  IO.puts("I'm still here")
end)
```

And with a supervisor, the one that died comes back:

```elixir
defmodule MyApp.Application do
  use Application

  def start(_type, _args) do
    children = [
      {MyApp.Cache, []},
      {MyApp.WorkerPool, []},
      MyAppWeb.Endpoint
    ]

    # If a child crashes, it gets restarted
    opts = [strategy: :one_for_one, name: MyApp.Supervisor]
    Supervisor.start_link(children, opts)
  end
end
```

And when one server isn't enough, you can connect several of them. They need the same cookie and a way to reach each other, and then you can send a message to a process on another machine as if it was here:

```elixir
# Node A
Node.connect(:"node_b@server2")

# Call a function on Node B
:rpc.call(:"node_b@server2", MyModule, :my_function, [args])

# Or send a message to a remote process
send({:my_process, :"node_b@server2"}, :hello)
```

## If I had to do it again

I'd start with one Phoenix app. LiveView for the dashboard, in place of our React app. GenServers and tasks where we had Go. ETS for the cache, PubSub for the events, Oban for the jobs. And PostgreSQL, because you always need PostgreSQL.

Maybe one day a part of it would need its own service. Fine, we'd take it out that day.

We used to say "Rails for the CRUD, Go for the performance". Looking back, that was a rule about the limits of our tools, and not about our product.

## Wrap up

I don't regret this job at all. That's where I learnt what a distributed system really costs.

But today, when someone wants to add a service, I don't ask in which language. I ask if we need it.

See you on the next one!
