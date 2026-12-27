+++
title = "Let’s build our own BEAM, part 0"
date = 2026-12-27
description = "An integer, four missing bytes, and another excuse to write a virtual machine"
+++

In [the article about Potion](@/posts/potion/index.md), I told you that what I like about the Game Boy is that you can keep the whole machine in your head.

Well, there's another machine I've been using for years, and I can't say the same about it.

The BEAM.

I've been writing Elixir for quite some time now, and I've even managed to run Erlang [on a $3 chip](@/posts/iot-monitoring-elixir-atomvm-esp32/index.md).

But if you ask me what happens in memory when I write this:

```elixir
a = 42
```

Well, I've got a few things to learn.

## It started with a book

Some time ago, I started to read [The BEAM Book](https://blog.stenmans.org/theBeamBook/), by Erik Stenman. If you're curious about how Erlang works, have a look at it, it's really good.

I was particularly interested in how the BEAM represents the different types of data we have in Erlang.

So I opened the [source code of OTP](https://github.com/erlang/otp), and started to dig into it.

There's a file called [erl_term.h](https://github.com/erlang/otp/blob/master/erts/emulator/beam/erl_term.h), and there's a lot going on in this file.

Then I had a look at the JIT.

Huho.

To be honest, I didn't understand much of it. I understood a few things here and there, but putting everything together was another story.

And it's a bit frustrating, because I spend most of my days writing programs for this machine.

## What's in a number?

Let's take our 42 again.

```elixir
iex> is_integer(42)
true

iex> is_integer(:hello)
false
```

Easy.

But how does the BEAM know?

If you give me 64 bits, I can put a number in there. I can put an address too. And an address is a number.

So when I read these 64 bits, how do I know what I've got?

<p class="interjection"><em>Well, put the type somewhere next to it.</em></p>

Fair enough.

```c
#include <stdint.h>
#include <stdio.h>

typedef struct {
    int type;
    uint64_t value;
} Term;

int main(void) {
    printf("%zu\n", sizeof(Term));
}
```

An `int` takes 4 bytes on my Mac, a `uint64_t` takes 8, so we should get 12.

```console
$ cc main.c -o photon
$ ./photon
16
```

Wait, what?

Let's check. Replace the `printf` in `main` with these two:

```c
printf("%zu\n", sizeof(int));
printf("%zu\n", sizeof(uint64_t));
```

```console
$ cc main.c -o photon
$ ./photon
4
8
```

Last time I checked, 4 + 8 was 12.

We've just started to write a virtual machine and we've already lost 4 bytes.

That's a good start.

## Where are my 4 bytes?

There's a nice little macro in C called `offsetof`, it tells you where a field starts in a struct, in bytes.

Let's add `#include <stddef.h>` and have a look.

```c
printf("%zu\n", offsetof(Term, type));
printf("%zu\n", offsetof(Term, value));
```

```console
$ cc main.c -o photon
$ ./photon
0
8
```

Ah!

`type` starts at 0, takes 4 bytes, and `value` starts at 8.

What's between 4 and 8?

Nothing.

Well, padding. On my machine, the compiler wants our `uint64_t` to start at an address that's a multiple of 8. So it leaves 4 bytes between the two fields.

<p class="interjection"><em>What if we put the big one first?</em></p>

Good idea.

```c
typedef struct {
    uint64_t value;
    int type;
} Term;
```

```c
printf("%zu\n", offsetof(Term, value));
printf("%zu\n", offsetof(Term, type));
printf("%zu\n", sizeof(Term));
```

```console
$ cc main.c -o photon
$ ./photon
0
8
16
```

Oh come on.

This time the 4 bytes are at the end.

And there's a good reason for that. Imagine we have an array of these things.

```c
Term terms[100];
```

If a `Term` took 12 bytes, the first `value` would be nicely aligned, but the second one would start 12 bytes further. And 12 isn't a multiple of 8.

So we get 16 again.

Anyway, we've spent quite some time trying to store 42, and it still takes us 16 bytes.

The BEAM does it in 8 on a 64-bit machine, and it knows it's an integer too.

I'd like to know how.

## So let's write one

When I wanted to understand how the Game Boy works, I wrote [an emulator](https://github.com/Maartz/atomboy).

It worked quite well for me, so why not do the same thing with the BEAM?

I've decided to write a small virtual machine in C, and I've called it Photon.

Because what's in a beam of light? Photons!

<p class="interjection"><em>Another Erlang VM?</em></p>

Well, we've already got a very good one, and there's [AtomVM](https://www.atomvm.net/) too if you want a smaller one.

This one is for me to understand how the other ones work. And if you're curious, we can do it together.

## Why C?

If you've read my article about the ESP32, I had one rule.

No C.

Well, it didn't last long.

Most of what I want to have a look at in ERTS, the Erlang Runtime System, is written in C. And for once, I want to know where my data lives, how much memory it takes, and who's going to free it.

I suspect I'll miss the garbage collector quite soon.

## What's the plan?

We'll start with a number.

Then we'll add atoms, lists and tuples. At some point we'll need somewhere to put all of this, so we'll write a small heap.

And when it's full?

Well, we'll have to write a garbage collector.

I'd like to have a few instructions too, so we can actually run something. And what's an Erlang VM without processes? We'll need a scheduler, a mailbox, and a way to send messages between them.

And if we get there, I'd really like to have another look at the JIT, especially on ARM64.

But let's see how far we go. For now, we can't even store 42 in the space we want.

For each article, we'll write a bit of C, play with it, and have a look at how the people at Ericsson solved the same problem.

I expect we'll have to rewrite quite a few things along the way.

That's fine, we've got Git.

## One last thing

Remember our problem with the alignment? The compiler wants some of our data to live at addresses that are multiples of 8.

Let's have a look at a few of them.

```text
 8    00001000
16    00010000
24    00011000
32    00100000
40    00101000
48    00110000
```

Have a look at the last three bits of each number.

They're always zero.

Always.

Now, if I give you one of these addresses and you already know what the last three bits are, do I really need to give them to you?

I could put something else in there.

Like a type, maybe?

Until next time!
