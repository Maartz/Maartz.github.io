+++
title = "The seen and the unseen"
date = 2026-12-26
description = "One line in a pull request, and the 86 functions behind it"
+++

I've been sending a few pull requests to [Livebook](https://github.com/livebook-dev/livebook) lately. While digging in its history, I found this small commit from last March.

Some buttons were supposed to be hidden, but they showed up on the page anyway. Here's the fix:

```diff
- "inline-flex rounded-lg border whitespace-nowrap ..."
+ ":not(.hidden):inline-flex rounded-lg border whitespace-nowrap ..."
```

One line, and it makes sense. I would have approved it. Would you?

The next day, the same line was changed again.

`:not(.hidden):inline-flex` looks like Tailwind, but it's not. And when Tailwind doesn't know a class, it doesn't tell you, it just generates nothing. So the hidden buttons were hidden, great, but the other ones had lost their `inline-flex`.

It was fixed in less than a day and never made it to a release, so no harm done. And it could have been me.

What tickles me is something else. This line lives in `button_classes/4`, a private function which is called from one place. So how many functions depend on it today?

86, in 63 modules.

<figure>
<svg viewBox="-14 0 622 230" role="img" aria-label="One function in the diff. 1 function calls it directly, then 62, 11, 7, 3 and 2 more at each further step.">
<rect class="seen" x="0" y="87" width="18" height="18"/>
<text x="9" y="222">diff</text>
<rect class="unseen" x="64" y="87" width="18" height="18"/>
<text x="73" y="222">1</text>
<rect class="unseen" x="128" y="3" width="18" height="18"/>
<rect class="unseen" x="128" y="27" width="18" height="18"/>
<rect class="unseen" x="128" y="51" width="18" height="18"/>
<rect class="unseen" x="128" y="75" width="18" height="18"/>
<rect class="unseen" x="128" y="99" width="18" height="18"/>
<rect class="unseen" x="128" y="123" width="18" height="18"/>
<rect class="unseen" x="128" y="147" width="18" height="18"/>
<rect class="unseen" x="128" y="171" width="18" height="18"/>
<rect class="unseen" x="152" y="3" width="18" height="18"/>
<rect class="unseen" x="152" y="27" width="18" height="18"/>
<rect class="unseen" x="152" y="51" width="18" height="18"/>
<rect class="unseen" x="152" y="75" width="18" height="18"/>
<rect class="unseen" x="152" y="99" width="18" height="18"/>
<rect class="unseen" x="152" y="123" width="18" height="18"/>
<rect class="unseen" x="152" y="147" width="18" height="18"/>
<rect class="unseen" x="152" y="171" width="18" height="18"/>
<rect class="unseen" x="176" y="3" width="18" height="18"/>
<rect class="unseen" x="176" y="27" width="18" height="18"/>
<rect class="unseen" x="176" y="51" width="18" height="18"/>
<rect class="unseen" x="176" y="75" width="18" height="18"/>
<rect class="unseen" x="176" y="99" width="18" height="18"/>
<rect class="unseen" x="176" y="123" width="18" height="18"/>
<rect class="unseen" x="176" y="147" width="18" height="18"/>
<rect class="unseen" x="176" y="171" width="18" height="18"/>
<rect class="unseen" x="200" y="3" width="18" height="18"/>
<rect class="unseen" x="200" y="27" width="18" height="18"/>
<rect class="unseen" x="200" y="51" width="18" height="18"/>
<rect class="unseen" x="200" y="75" width="18" height="18"/>
<rect class="unseen" x="200" y="99" width="18" height="18"/>
<rect class="unseen" x="200" y="123" width="18" height="18"/>
<rect class="unseen" x="200" y="147" width="18" height="18"/>
<rect class="unseen" x="200" y="171" width="18" height="18"/>
<rect class="unseen" x="224" y="3" width="18" height="18"/>
<rect class="unseen" x="224" y="27" width="18" height="18"/>
<rect class="unseen" x="224" y="51" width="18" height="18"/>
<rect class="unseen" x="224" y="75" width="18" height="18"/>
<rect class="unseen" x="224" y="99" width="18" height="18"/>
<rect class="unseen" x="224" y="123" width="18" height="18"/>
<rect class="unseen" x="224" y="147" width="18" height="18"/>
<rect class="unseen" x="224" y="171" width="18" height="18"/>
<rect class="unseen" x="248" y="3" width="18" height="18"/>
<rect class="unseen" x="248" y="27" width="18" height="18"/>
<rect class="unseen" x="248" y="51" width="18" height="18"/>
<rect class="unseen" x="248" y="75" width="18" height="18"/>
<rect class="unseen" x="248" y="99" width="18" height="18"/>
<rect class="unseen" x="248" y="123" width="18" height="18"/>
<rect class="unseen" x="248" y="147" width="18" height="18"/>
<rect class="unseen" x="248" y="171" width="18" height="18"/>
<rect class="unseen" x="272" y="3" width="18" height="18"/>
<rect class="unseen" x="272" y="27" width="18" height="18"/>
<rect class="unseen" x="272" y="51" width="18" height="18"/>
<rect class="unseen" x="272" y="75" width="18" height="18"/>
<rect class="unseen" x="272" y="99" width="18" height="18"/>
<rect class="unseen" x="272" y="123" width="18" height="18"/>
<rect class="unseen" x="272" y="147" width="18" height="18"/>
<rect class="unseen" x="272" y="171" width="18" height="18"/>
<rect class="unseen" x="296" y="3" width="18" height="18"/>
<rect class="unseen" x="296" y="27" width="18" height="18"/>
<rect class="unseen" x="296" y="51" width="18" height="18"/>
<rect class="unseen" x="296" y="75" width="18" height="18"/>
<rect class="unseen" x="296" y="99" width="18" height="18"/>
<rect class="unseen" x="296" y="123" width="18" height="18"/>
<text x="221" y="222">62</text>
<rect class="unseen" x="360" y="3" width="18" height="18"/>
<rect class="unseen" x="360" y="27" width="18" height="18"/>
<rect class="unseen" x="360" y="51" width="18" height="18"/>
<rect class="unseen" x="360" y="75" width="18" height="18"/>
<rect class="unseen" x="360" y="99" width="18" height="18"/>
<rect class="unseen" x="360" y="123" width="18" height="18"/>
<rect class="unseen" x="360" y="147" width="18" height="18"/>
<rect class="unseen" x="360" y="171" width="18" height="18"/>
<rect class="unseen" x="384" y="3" width="18" height="18"/>
<rect class="unseen" x="384" y="27" width="18" height="18"/>
<rect class="unseen" x="384" y="51" width="18" height="18"/>
<text x="381" y="222">11</text>
<rect class="unseen" x="448" y="15" width="18" height="18"/>
<rect class="unseen" x="448" y="39" width="18" height="18"/>
<rect class="unseen" x="448" y="63" width="18" height="18"/>
<rect class="unseen" x="448" y="87" width="18" height="18"/>
<rect class="unseen" x="448" y="111" width="18" height="18"/>
<rect class="unseen" x="448" y="135" width="18" height="18"/>
<rect class="unseen" x="448" y="159" width="18" height="18"/>
<text x="457" y="222">7</text>
<rect class="unseen" x="512" y="63" width="18" height="18"/>
<rect class="unseen" x="512" y="87" width="18" height="18"/>
<rect class="unseen" x="512" y="111" width="18" height="18"/>
<text x="521" y="222">3</text>
<rect class="unseen" x="576" y="75" width="18" height="18"/>
<rect class="unseen" x="576" y="99" width="18" height="18"/>
<text x="585" y="222">2</text>
</svg>
<figcaption>Each square is a function in Livebook. Yellow is the one in the diff. Violet is everything that reaches it, one more call away in each group.</figcaption>
</figure>

## What you see, and what you don't

In 1850, a French economist called Frédéric Bastiat wrote about this. Not about Tailwind, obviously. He was comparing a bad economist with a good one:

> The one takes account of the visible effect; the other takes account both of the effects which are seen, and also of those which it is necessary to foresee.

His best known example is a broken window. Everybody sees the work it gives to the glazier. Nobody sees what the owner would have bought with that money.

I think it fits code review really well. What you see is the pull request. What you don't see is who calls this code, and what goes through the test suite without a sound.

So let's find a way to see it.

## Who's calling?

First, we need someone who knows about all the calls. There's one already: the compiler. It has to resolve them anyway.

Elixir lets us listen to it with a tracer, which is just a module with a `trace/2` function. The compiler calls it each time something interesting happens.

```elixir
defmodule Calls do
  def trace({kind, _meta, module, name, arity}, env)
      when kind in [:remote_function, :imported_function],
      do: add(env, {module, name, arity})

  def trace({:local_function, _meta, name, arity}, env),
    do: add(env, {env.module, name, arity})

  def trace(_event, _env), do: :ok
end
```

There's one clause for the calls to other modules, one for the local calls, and the last one ignores the rest. `add/2` stores a tuple with the callee and the caller, so we end up with a list like this:

```elixir
[
  {{Shop.Button, :classes, 1}, {Shop.Button, :button, 1}},
  {{Shop.Button, :button, 1}, {Shop.Cart, :render, 0}},
  # ...
]
```

To get the direct callers, a bit of pattern matching does the job:

```elixir
for {^target, caller} <- calls, do: caller
```

For `button_classes/4`, we get one function: `button/1`.

So it's done, right?

Not really. Who calls `button/1`? And who calls the functions that call `button/1`? We need to go up until there's nobody left, and recursion is made for that.

```elixir
defmodule Callers do
  def all(calls, function), do: up(calls, [function], [])

  # Nothing left to explore.
  defp up(_calls, [], seen), do: seen

  # Take one function, find its callers, and explore those next.
  defp up(calls, [function | rest], seen) do
    new = for {^function, caller} <- calls, caller not in seen, do: caller
    up(calls, rest ++ new, seen ++ new)
  end
end
```

We take a function, we look for its callers, and we put them at the end of the list of functions to explore. `seen` holds the ones we already know, so we don't go around in circles. I was a bit rusty on this one, it took me a few tries.

On Livebook, it gives us 1 function, then 62, then 11, 7, 3 and 2. That's the picture above.

And that's why the first step is misleading. A private function with one caller, what could go wrong? But one step further, there are 62 of them.

The whole code is in this [Livebook notebook](seen_unseen.livemd), with a smaller example to play with. It draws the graph too. You can [run it in your own Livebook](https://livebook.dev/run?url=https%3A%2F%2Fmaartz.github.io%2Fposts%2Fthe-seen-and-the-unseen%2Fseen_unseen.livemd).

## Do I need a tracer for that?

No, you don't. I like to write this kind of thing to understand how it works, but there are tools that do it. Let's ask them the same question.

| Tool | Who depends on `button_classes/4`? |
|---|---|
| The diff | 1 line |
| The tracer above | 86 functions in 63 modules |
| `mix xref callers` | 93 files |
| Reach 2.8.4 | function not found |
| Reach, with my open pull request | 3 functions, low risk |

`mix xref callers` comes with Elixir, so you already have it. The catch is that it works with modules, not functions. These 93 files use something in `CoreComponents`. Maybe a button, maybe not.

[Reach](https://github.com/elixir-vibe/reach) works with functions, so it's closer to what we want. But it doesn't follow `<.button>` in a HEEx template yet, and in a Phoenix app that's where most of the calls are. I've got a pull request open there, and it doesn't solve that part either. It would be a nice next one.

Without templates, it's a different story. For `Livebook.Storage.fetch_key/3`, my tracer finds 31 callers in four steps. Reach, with the pull request, finds 29 of them and gives the file and the line for each. My tracer doesn't.

## But

There are things that none of them can see. If you use `apply/3`, if the module is in a variable, or if you send a message to a process, there's no call to write down. So a `GenServer` hides a good part of its callers.

It also works the other way around. 86 functions depend on this one, but it doesn't mean that 86 functions are broken.

And to be fair, none of these tools would have found the bug. It's CSS, they have no idea.

So why bother? Because I wouldn't have done the same review. One line in a private function, I read it, it looks good, next. One line with 86 functions behind it, I start the app and I go look at a button.

## Is it always like this?

I was curious, so I took the last 200 commits of Livebook. 86 of them change a function in `lib/` (yes, 86 again, it's a coincidence). For each one, I took the most called function and counted its callers in today's code:

- half of them have 3 callers or fewer
- one in ten has 39 or more
- 5 of them have more than 50

So most of the time, a small diff is just a small diff. But once in a while it's not, and you can't tell by reading it.

## Wrap up

Next time you get a small pull request to review, ask who's calling before you approve it. If it's 3 functions, go read them. If it's 86, run the app.

Until next time!

---

*I counted all of this on Livebook's `main` branch (`551d97d6`, December 22, 2026) with Elixir 1.19.5.*
