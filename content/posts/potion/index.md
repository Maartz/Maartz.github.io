+++
title = "Let’s write a Game Boy game in Elixir"
date = 2026-12-26
description = "A square that walks, a compiler made of macros, and a game that never stops"
+++

In [the article about Crash Bandicoot](@/posts/lisp-crash-bandicoot-1.md), I told you about Andy Gavin and the Lisp he wrote at Naughty Dog.

I wanted to try something he could do. Change the code of a game while I was playing it, and carry on from where I was.

So I wrote a bit of Elixir for the Game Boy.

<p class="interjection"><em>Just a minute... Elixir, on a Game Boy?</em></p>

Well, here's how much Elixir you'll find on my 32 KB cartridge.

None.

The little language I made is called Potion. You write the game in Elixir, and by the time the Game Boy gets it, it's all Game Boy instructions.

## It started with a chip

At first, I didn't want to make games. I wanted to run a Game Boy emulator on an ESP32, with AtomVM, like I did [with my sensors](@/posts/iot-monitoring-elixir-atomvm-esp32/index.md).

So I wrote the emulator in Elixir. The processor of the Game Boy has 501 instructions, and writing them one by one is long and really boring. So I've put them in a table, and macros write the code for me.

It worked. On an ESP32-C6, it was running at 12% of the speed of a real Game Boy. Huho.

<p class="interjection"><em>So what do we do now?</em></p>

Well, if a table can give me Elixir code, it can give me something else. So I kept the table, and I made it write assembly for the chip. No more BEAM on it, and this time it's fast enough to play.

And then you start to think. If I can write assembly for an ESP32 from Elixir, I can do it for the Game Boy too. Put the right header in front of it, and you've got a cartridge. That's where I met Andy Gavin again, because it's what he did with his Lisp.

To be honest, I'm not a low-level guy, and an AI helped me a lot on this project. But the day the same core was running in my terminal, on a chip and in a desktop app, that was pretty cool.

## Let's go

Let's start small. A square, and you can move it.

```elixir
defmodule Hero do
  use Potion

  defactor :hero do
    variables x: 80, y: 72

    every_frame do
      if pressed?(:right), do: x = x + 1
      if pressed?(:left), do: x = x - 1
      if pressed?(:up), do: y = y - 1
      if pressed?(:down), do: y = y + 1
      sprite(0, x: x, y: y, tile: 0)
    end
  end
end
```

If you've read the other article, it should look familiar. In GOOL, everything that moves is an object with its own code, and this code runs at each frame. Here it's the same, it's called an actor.

`Hero.rom()` gives us the 32,768 bytes of the cartridge. We write them in a file, we open it in an emulator, et voila:

![A square moving on a Game Boy screen](hero.gif)

It won't win any award, but it walks!

## It looks like Elixir

But it's not really Elixir. Look at this line:

```elixir
x = x + 1
```

In Elixir, `x` is a name that we bind to a new value. In Potion, `x` is a place in the memory of the console, at the address `0xC100`. This line reads the byte that's there, adds 1, and puts it back.

And a byte stops at 255. So 255 + 1 makes 0, and nobody will tell you. If your hero leaves the screen on one side and comes back on the other, now you know why.

Potion could hide that, but the Game Boy works like this. If the language tells you something else, you'll find out at the worst moment.

## So how does it work?

With macros. When you give some code to a macro, it doesn't get the result, it gets the code itself, as a tree. We can see it with `quote`:

```elixir
iex> quote do: x = x + 1
{:=, [],
 [
   {:x, [], Elixir},
   {:+, [context: Elixir, imports: [{1, Kernel}, {2, Kernel}]],
    [{:x, [], Elixir}, 1]}
 ]}
```

A tuple with `:=`, then `x`, then another tuple with `:+`. And what do we do in Elixir when we have a tuple? We pattern match on it!

Here's a tiny version of the compiler, just for this line:

```elixir
defmodule Tiny do
  def compile({:=, _, [{name, _, _}, {:+, _, [{name, _, _}, number]}]}, cells) do
    address = Map.fetch!(cells, name)

    [
      {:ld, :a, {:mem, address}},
      {:add, :a, number},
      {:ld, {:mem, address}, :a}
    ]
  end
end
```

We say "if it looks like `name = name + number`, here are the three instructions for it". Load the byte, add, store the byte.

```elixir
iex> Tiny.compile(quote(do: x = x + 1), %{x: 0xC100})
[{:ld, :a, {:mem, 49408}}, {:add, :a, 1}, {:ld, {:mem, 49408}, :a}]
```

The real one has a lot more clauses, but the idea is the same. After that, each tuple becomes a few bytes. For the whole line, with the `if pressed?(:right)`, it makes 16:

```text
FA A0 C0    read the buttons
CB 47       is it "right"?
CA .. ..    no? then skip the rest
FA 00 C1    read x
C6 01       add 1
EA 00 C1    write x
```

And here's the funny part. The `if` you see in the code is never the `if` of Elixir. Potion takes the tree before Elixir has a chance to look at it, so `if`, `=` and `+` mean what we want them to mean.

## When it says no

The Game Boy can't do much, so there's a lot of Elixir that makes no sense there. What happens if we try to divide by 2?

```elixir
x = x / 2
```

```text
`/` is refused on purpose: in Elixir it is the float division, and a byte has no halves.

    `x = x / 2`

What a byte does is `div(y, 2)` — the quotient — and `rem(y, 2)`, the rest.
```

It doesn't compile, and it tells you what to write instead. I like when a compiler does that. And it's always at compile time. Once you have the cartridge, there's no Potion anymore, so there's nobody left to complain.

## Change it while you play

Now, the best part.

```bash
ELIXIR_ERL_OPTIONS="-noinput" mix atomboy.live games/hero.exs
```

It starts the game in your terminal and watches the file. Hold right for a bit, let go, then replace `x + 1` with `x + 3` and save.

Did it work?

Hard to tell. The square hasn't moved.

Well, that's the part I was interested in.

Let's do it again with some numbers. We start at 80. Ten frames to the right and we're at 90. Now I save the file and hold right for another ten frames.

<p class="interjection"><em>80 + 10 × 3, so 110?</em></p>

120.

If I'd started the game again, you'd be right. But when I saved the file, the square was at 90. It got to keep the first ten pixels.

So where did I put them?

Let's have a look at the emulator. I wrote that in Elixir too, it's called [atomboy](https://github.com/Maartz/atomboy). Here's how it computes a frame:

```elixir
{pixels, state, ram} = Screen.frame(state, rom, ram, true)
```

Remember `0xC100`? That's where our 90 is, in `ram`.

And the 3 I just wrote? That's in `rom`.

So I give `Screen.frame` the new `rom` and the old `ram`. I don't even have to tell the emulator I've changed the game.

There's a listener too, like the one at Naughty Dog. While the game is running, press `:`, type `x = 20`, and the square jumps to the left. You didn't touch any file.

There's a limit though. If you add a variable, the others may move in memory, and the old values don't make sense anymore. In this case Potion keeps the old version running, and tells you:

```text
the cells moved — added :lives — restart to pick this up
```

## The opponent who couldn't lose

With a square that moves, you're not far from a Pong. So there's one, with a title screen, some music and an opponent.

![The title screen of Pong, and a game with a score of 0 to 1](pong.webp)

And this opponent had a problem: you couldn't beat it. It was moving at one pixel per frame, and the ball was never faster than that. So it was always there on time. It's not hard, it's impossible.

How slow should it be? You can play for hours to find out. Or you can ask the emulator. It's just a function that takes a state and gives the next one, so it can play 2,000 frames without a screen, and count the points:

| Speed of the opponent | If you aim well | If you don't touch anything |
|---|---|---|
| 96 | 1 - 0 | 1 - 5 |
| 80 | 4 - 0 | 0 - 5 |
| 64 | 5 - 0 | 2 - 5 |

At 96, it's still a wall. At 64, it gives you points when you're not even playing. So it's 80.

## But

Don't expect too much. There's no standard library and no process. You do one operation per line. A routine doesn't take arguments. And if your game doesn't fit in 32 KB, make a smaller game.

But I like that. You can keep the whole machine in your head, and I can't say that of many things I work with.

## Try it

You need Elixir 1.18 or more:

```bash
git clone https://github.com/Maartz/atomboy
cd atomboy
mix deps.get
ELIXIR_ERL_OPTIONS="-noinput" mix atomboy.live games/hero.exs
```

Then open `games/hero.exs`, and change something.

## Wrap up

I did all this for fun, and to practice. You learn a lot about a machine when you have to write its instructions.

But it also shows how powerful macros are in Elixir. They come from Clojure, which got them from Lisp. The code is just data, so a program can read it, change it, and turn it into something else. Even into a cartridge.

And you don't need a Game Boy for that. When you write `from u in User, where: u.age > 18`, Ecto does the same thing with SQL.

Anyway, a tuple is already some Lisp, right?

Until next time!
