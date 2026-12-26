+++
title = "Searching for wine with Elixir and Bumblebee"
date = 2025-12-24
description = "When you know what you want to drink, but not what it’s called"
+++

I'm French, so at some point I had to write something about wine.

Let's say you want something fresh for tonight, with a bit of lemon. You type "crisp citrus mineral" in a search bar. With a classic search, you only get the wines with these exact words in their description. And if someone wrote "zesty, with notes of lime" instead, you miss it.

What we want is to search by meaning. So "rich toasty brioche" should find an old champagne, and "cheap party wine" should find a prosecco which won't ruin you.

And we can do that in Elixir, without calling any API.

## The gist

Here's the search:

```elixir
defmodule Garcon.Search.Similarity do
  alias Garcon.Search.Index
  alias Garcon.ML.Embeddings

  def search(query_text, opts \\ []) do
    top_k = Keyword.get(opts, :top_k, 10)
    query_embedding = Embeddings.generate_query_embedding(query_text)
    Index.search(query_embedding, top_k)
  end
end
```

Yes, that's all. We turn the text into an embedding, and we ask the index for the ones that look like it.

*Just a minute... What is an embedding?*

It's a list of numbers, 384 of them here, that a model gives you for a text. The numbers don't mean anything for us. But two texts that say the same thing get two lists that are close to each other, even if they don't share a single word.

So searching by meaning becomes "find the closest lists". That's just math, and computers are good at that.

## The ingredients

For the data, there's a dataset on Kaggle called Wine Reviews, with around 130,000 wines. Each one has a title, a grape variety, a score, a price, and a description written by someone who tasted it. The description is the one we want.

And for the code:

- [Bumblebee](https://hexdocs.pm/bumblebee/) runs the model. It's called e5, and it comes from Hugging Face.
- [Nx](https://hexdocs.pm/nx/) does the math. If you've done some Python, think of NumPy.
- EMLX makes Nx use the GPU of a Mac with Apple Silicon. For production, there's EXLA.
- Explorer reads the CSV.
- An Agent keeps the wines in memory, and DETS keeps the embeddings on the disk.
- Phoenix LiveView, for the search bar.

## How does it work?

There are two parts. The first one is slow, but we only do it once: we take each description, we ask the model for its embedding, and we save it.

The second one runs each time you type something. We get the embedding of your text, and we compare it with all the others.

```
┌─────────────────────────────────────────────────────────────────┐
│                        PREPARATION (once)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CSV ──► Explorer DataFrame ──► Agent (memory)                  │
│                                                                 │
│  For each wine:                                                 │
│    description ──► e5 Model ──► embedding [384 floats]          │
│                                      │                          │
│                                      ▼                          │
│                               DETS (disk)                       │
│                                      │                          │
│                                      ▼                          │
│                          Normalized Nx matrix                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                        SEARCH (real-time)                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  "crisp citrus" ──► e5 Model ──► query embedding [384]          │
│                                          │                      │
│                                          ▼                      │
│                          Nx.dot(matrix, query)                  │
│                                          │                      │
│                                          ▼                      │
│                          Similarity scores                      │
│                                          │                      │
│                                          ▼                      │
│                          Top 10 wines + scores                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

*All of them? Really?*

Yes, all 130,000. We put them in a big matrix, and one `Nx.dot` compares your text with every wine in one go. It's called brute force, and it's a good way to start, because there's nothing to tune and it's easy to understand. It won't scale forever, but that's a problem for later.

## Let's start

We create a Phoenix app. The wines are in memory, so we don't need Ecto:

```bash
mix phx.new garcon --no-ecto --no-mailer
cd garcon
```

Then we add what we need to `mix.exs`:

```elixir
defp deps do
  [
    # ... existing deps ...

    # ML stack
    {:nx, "~> 0.9"},
    {:exla, "~> 0.9"},
    {:bumblebee, "~> 0.6"},
    {:explorer, "~> 0.9"},

    # Apple Silicon GPU (optional, dev only)
    {:emlx, github: "elixir-nx/emlx", only: :dev}
  ]
end
```

```bash
mix deps.get
```

The first time you run it, Bumblebee downloads the model, around 120 MB. On a Mac it goes in `~/Library/Caches/bumblebee`, on Linux in `~/.cache/bumblebee`. After that, it's all on your machine.

You need Elixir 1.15 or more. And if you don't have a Mac with Apple Silicon, remove the `emlx` line, EXLA works everywhere.

## Wrap up

That's the big picture: a model that turns text into numbers, a matrix, and a multiplication. There's a lot to say about each of them, starting with how the embeddings are made, and what to do when brute force isn't enough anymore. I'd like to keep that for other posts.

In the meantime, cheers! 🍷
