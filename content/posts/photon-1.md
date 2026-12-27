+++
title = "Let’s build our own BEAM, part 1"
date = 2026-12-27
description = "Everything is a word, and 42 is 687"
+++

In [part 0](@/posts/photon-0.md) I told you I was going to write a virtual machine in C.

Well, I couldn't get the compiler to work.

```console
$ cc -std=c17 -Wall -Wextra -Wpedantic -Werror -g -O0 main.c -o photon
error: unknown option '-std=c17'
```

It's been a while since I last wrote C. Maybe the one on my Mac is a bit old.

```console
$ cc -std=c11 -Wall -Wextra -Wpedantic -Werror -g -O0 main.c -o photon
error: unknown option '-std=c11'
```

Oh come on.

```console
$ cc -std=c99 -Wall -Wextra -Wpedantic -Werror -g -O0 main.c -o photon
error: unknown option '-std=c99'
```

I was about to go back another ten years when I had a look at what I was running.

```console
$ type -a cc
cc is a shell function from /Users/maartz/.config/zsh/conf.d/ai.zsh
cc is /usr/bin/cc
```

`ai.zsh`.

I wrote a little function to start Claude Code, and I called it `cc`.

I've been arguing about the C standard with Claude Code.

Anyway, we'll use `clang`.

## How big is a word?

In the last article I needed 16 bytes for a number and its type. Four of those bytes were doing absolutely nothing.

I'd like to be able to write this:

```c
Term a = make_small(42);
```

And I'd like `a` to take one word. I keep reading about words in [The BEAM Book](https://blog.stenmans.org/theBeamBook/), so let's ask Erlang how big one is.

```erlang
1> erlang:system_info(wordsize).
8
```

That's in bytes. What do I have in C that takes 8 bytes?

Here's what my first program printed, once I found the compiler.

```text
size of a char: 1
size of a short: 2
size of an int: 4
size of a long: 8
size of a long long: 8
size of a double: 8
size of a void pointer: 8
size of a usigned int 64: 8
size of a unsigned int ptr: 8
```

Usigned. Well, at least I got the number right.

I also managed to use three different formats to print the result of `sizeof`, depending on what I was measuring.

```c
printf("size of an int: %lu\n", sizeof(int));
printf("size of a long: %ld\n", sizeof(long));
printf("size of a unsigned int ptr: %zu\n", sizeof(uintptr_t));
```

The important bit is that `sizeof(long)` doesn't give you a `long`. It gives you the size of a `long`. And the type of a size is `size_t`, whatever you put between the parentheses. So it's `%zu` for the lot.

<p class="interjection"><em>How come an int is only 4 bytes?</em></p>

I do quite a bit of Swift these days. On the very same Mac, `MemoryLayout<Int>.size` gives me 8. I even wondered for a minute if Swift was carrying something extra around with the number to find its methods.

No. I've just got a bigger integer.

On my Mac, C uses a convention called LP64. A `long` and a pointer are 64 bits wide, an `int` is 32. And the `long long` is just as long as the `long`.

I like C.

The two I was interested in were the last two. `uint64_t` gives me exactly 64 bits. `uintptr_t` gives me an unsigned integer I can put a `void *` in and get an equal pointer back. Both happen to take 8 bytes here.

And if you remember the end of part 0, I've got plans for those pointers.

```c
#include <stdint.h>

typedef uintptr_t Term;
```

There's our word.

## Show me the bits

Let's have a look at 42. I know I can print it in decimal, but we're going to spend quite some time looking at the right hand side of this number, so I wrote a little function.

```c
#include <inttypes.h>
#include <limits.h>
#include <stdio.h>

void print_bits(uintptr_t value) {
  int bits = sizeof(value) * CHAR_BIT;
  for (int i = bits - 1; i >= 0; i--) {
    printf("%" PRIuPTR, (value >> i) & 1);
    if (i > 0 && i % 8 == 0) {
      printf(" ");
    }
  }
  printf("\n");
}
```

I used `%zu` here at first too. Well, now I actually have a `uintptr_t`, so I've put its own format in there. `PRIuPTR` expands to a little piece of string and C sticks the two strings together.

```c
print_bits(42);
```

```text
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00101010
```

That's a lot of zeros to print six interesting bits. Let's keep the last byte for a minute.

```text
position    7 6 5 4 3 2 1 0
42          0 0 1 0 1 0 1 0
```

32 + 8 + 2. So far so good.

Say I want the bit at position 3. I move the whole thing three places to the right.

```text
00101010 >> 3    00000101
```

I've got 5.

<p class="interjection"><em>I only asked for one bit.</em></p>

Well, let's keep the last one.

```text
  00000101
& 00000001
  --------
  00000001
```

That's the whole loop. At the first turn I move the number 63 places to the right. At the last one I don't move it at all.

And if you're wondering why I've got an `int` for `i` when the thing I used to compute the size was unsigned, try counting down to zero with an unsigned integer. Then ask it when it intends to be less than zero.

## I thought it would be faster

My first version had this in the loop:

```c
(value >> i) % 2
```

I changed it to `& 1`. Surely a bitwise AND is faster than a division.

Let's take the `printf` out of the way and give the compiler two functions.

```c
uintptr_t rem2(uintptr_t x) { return x % 2; }
uintptr_t low(uintptr_t x)  { return x & 1; }
```

Here's what I got with `clang -O3 -S`, on ARM64. I've left out the directives.

```asm
_rem2:
    and x0, x0, #0x1
    ret
_low:
    and x0, x0, #0x1
    ret
```

Well, I've saved us a grand total of zero instructions.

I'll keep the AND. It's a bit easier to see which bit I'm after. And mind the `u` in `uintptr_t`. In C, `-3 % 2` gives you `-1`. I'm quite happy to leave negative numbers alone for a few more minutes.

## How do you get from 42 to 43?

Without adding 1.

I only need to change the last bit. I've even got a line of C that deals with that very bit. Let's use it.

```text
  00101010
& 00000001
  --------
  00000000
```

Huho.

I've just written a function that reads a bit, and for some reason I expected the very same operation to put a 1 in there.

Let's try the other two.

| Expression | Start with 42 | Start with 43 |
|---|---:|---:|
| `x & 1` | 0 | 1 |
| `x \| 1` | 43 | 43 |
| `x ^ 1` | 43 | 42 |

I quite like the last one. Run it twice and you're back where you started.

Now I want to do the same thing with any of the 64 bits. Let's move the 1 instead of moving the number.

```c
uintptr_t mask = 1 << position;
```

<p class="interjection"><em>How big was an int again?</em></p>

Ah.

The 1 on the right is an `int`. I can give the variable on the left as much room as I want, the shift is going to happen first. By the time I put the result in my nice big integer it's a bit late to ask for bit 63.

I went looking for `UINTPTR_C(1)`. There's a `UINT64_C`, so there should be one of those too.

There isn't one in C17.

```c
uintptr_t mask = (uintptr_t)1 << position;
```

Now I've got a 64-bit 1. What happens if I ask for bit 64?

## I had 1,188 passing tests

I wrote `set_bit`, `clear_bit` and `toggle_bit`. Each one checked that the position was in range and returned the value untouched if it wasn't.

Then I took out the bit that made the mask, put it in a function and left the checks where they were.

Six numbers, positions 0 to 65 inclusive, three operations. All 1,188 checks passed.

There was one call missing from the test suite. Here's what happened when I tried `bit_mask(64)` on its own with Clang's undefined behaviour sanitizer turned on.

```text
1188 OK
main.c:66:33: runtime error: shift exponent 64 is too large for 64-bit type 'uintptr_t' (aka 'unsigned long')
```

The only function in the whole thing that could do an invalid shift was the one function that didn't check.

So I moved the check.

```c
static uintptr_t bit_mask(unsigned int position) {
  if (position >= sizeof(uintptr_t) * CHAR_BIT) {
    return 0;
  }

  uintptr_t mask = (uintptr_t)1 << position;
  return mask;
}

uintptr_t set_bit(uintptr_t value, unsigned int position) {
  return value | bit_mask(position);
}

uintptr_t clear_bit(uintptr_t value, unsigned int position) {
  return value & ~bit_mask(position);
}

uintptr_t toggle_bit(uintptr_t value, unsigned int position) {
  return value ^ bit_mask(position);
}
```

The nice bit is the zero.

OR with zero, nothing happens. XOR with zero, same thing. And the one that clears the bit? It turns the zero into a whole row of ones, then does an AND. So it leaves the number alone too.

One check instead of three. Let's set a bit in 42.

```c
printf("%zu", set_bit(42, 3));
```

```text
42
```

There are 64 bits in there. Three of them are set.

Of course I picked one of the three.

## Where did my function go?

I put `static` in front of `bit_mask` because I'd like to keep it to myself. Here it means the name has internal linkage. If you write another `bit_mask` in your own C file we can link the two files together and nobody has to change the name.

On the Mac you can have a look at the symbols in your executable with `nm`. This is the version that prints the bits of 42 and then the rather disappointing result above. I still had `%zu` in `print_bits` at this point.

```console
$ clang -O0 main.c -o photon
$ nm photon | grep bit
00000001000005b0 t _bit_mask
00000001000005fc T _clear_bit
00000001000004b8 T _print_bits
0000000100000578 T _set_bit
0000000100000634 T _toggle_bit
```

Little `t` for my local function. Big `T` for the others. They're all in the section that contains the instructions, `__TEXT,__text` in my Mach-O executable.

Let's ask the compiler to spend a bit more time on it.

```console
$ clang -O3 main.c -o photon
$ nm photon | grep bit
0000000100000584 T _clear_bit
00000001000004f4 T _print_bits
000000010000056c T _set_bit
00000001000005a0 T _toggle_bit
```

Where's `bit_mask`?

```console
$ otool -tvV photon
```

There's quite a bit of output. Here's the whole of `set_bit`.

```asm
_set_bit:
000000010000056c    mov     w8, #0x1
0000000100000570    lsl     x8, x8, x1
0000000100000574    cmp     w1, #0x3f
0000000100000578    csel    x8, xzr, x8, hi
000000010000057c    orr     x0, x8, x0
0000000100000580    ret
```

There it is. The first four instructions.

The number comes in through `x0`. The position is an unsigned int, so we use the bottom 32 bits of the next register, `w1`. The `w` and the `x` with the same number are two ways of looking at the same register.

Put 1 in register 8, shift it to the left, compare the position with 63 and...

Hang on.

I went to all that trouble to check the position *before* the shift.

Clang has just done the shift first.

## Let's ask for bit 64 again

On this processor the variable shift on a 64-bit register only uses the bottom six bits of the shift count. And 64 is `1000000` in binary.

What's left if you only keep the last six?

Zero.

So for position 64, right after the `lsl`, I've got a 1 in `x8`. If I OR that with 42, I'm finally going to get my 43, at the worst possible time.

Look at the next two instructions.

```asm
cmp     w1, #0x3f
csel    x8, xzr, x8, hi
```

`csel` is conditional select. If the position is higher than 63, take the value from `xzr`, a register that always reads as zero. Otherwise keep `x8`.

We've made the wrong mask and thrown it away before anybody used it. No jump, no call to `bit_mask`, and my 42 is safe.

Please don't take the check out of the C function. The rules for a shift in C and the rules for this particular instruction on my Mac are two different things. Clang has to give me the right result for the C I wrote. It doesn't owe me the same order of instructions.

There's one more thing. Now that we know where `set_bit` is, let's find the call to it in `main`.

```asm
00000001000004c8    mov     w8, #0x2a
00000001000004cc    str     x8, [sp]
00000001000004d0    adrp    x0, 0
00000001000004d4    add     x0, x0, #0x5d0
00000001000004d8    bl      0x1000005b8  ; symbol stub for: _printf
```

`0x2a` is 42.

Clang worked out the answer while it was compiling the file. It kept a perfectly good copy of `set_bit` in the executable and the one place I asked it to use it, it didn't.

At this point I had a look at what I'd written so far.

I hadn't written a single thing to do with Erlang.

## Let's open erl_term.h again

Last time I opened [this file](https://github.com/erlang/otp/blob/OTP-26.2.5.21/erts/emulator/beam/erl_term.h) I ended up in the JIT.

This time I'm looking for a number.

How many bits does Erlang use to tell me what I've got in my hand?

Two.

| Last two bits | What we've got |
|---|---|
| `00` | A header |
| `01` | A pointer to a list cell |
| `10` | A pointer to a boxed object |
| `11` | An immediate |

This is the first thing the runtime can look at in a word. The header is a bit special, you'll meet it in the heap, at the beginning of a boxed object. You wouldn't normally get one back from an Erlang function.

Remember those addresses at the end of part 0? The ones that were all multiples of 8?

```text
0x1000    0001 0000 0000 0000
0x1008    0001 0000 0000 1000
0x1010    0001 0000 0001 0000
```

Let's borrow the last two bits of the middle one.

```text
0x1008 | 0x2    0x100a
```

I can tell it's a pointer to a boxed object by looking at the `10` at the end. Clear those two bits and I'm back at `0x1008`.

<p class="interjection"><em>Well, you’ve got three zeros there. Why stop at two?</em></p>

Two are enough for these four cases. And if you only need two, you can play the same trick on a machine where your words are 4 bytes and the addresses you get are multiples of 4.

I was quite tempted to take four bits. A nice round hexadecimal digit. Let's see what happens to our addresses if we try to put `1111` in there.

```text
0x1000 | 0xf    0x100f
0x1008 | 0xf    0x100f
```

I've lost a whole address. Clear the four bits and I'll get the first address back in both cases.

We could put every object on a multiple of 16. Try that with a million objects of 24 bytes each, one after the other. The next one has to start 32 bytes further down. That's about 8 MB of holes to get one more zero.

I'll have the two bits, thanks.

## Just a minute, where are the integers?

In the last row. An immediate has the value right there in the word. We don't have to go anywhere to fetch it.

And when the last two bits are `11`, we can have another look at the two just before them.

| Last four bits | Immediate |
|---|---|
| `0011` | Local pid |
| `0111` | Local port |
| `1011` | Have another look |
| `1111` | Small integer |

Have another look. I like that one. That's where we'll find atoms for instance. I'll leave it alone today.

So the answer to my question was two.

And for the one thing I'm trying to store, four.

Here's how I got on.

```c
Term make_small(uintptr_t value) {
  return (Term)((value & ~(uintptr_t)0xF) | 1);
}

bool is_small(Term term) { return (term & 0xF) == 1; }
uintptr_t get_small(Term term) { return term >> 4; }
```

Give it a number, print what came out of `make_small`, then ask `get_small` for the number back.

```text
0 -> 1 -> 0
1 -> 1 -> 0
42 -> 33 -> 2
```

I've finally managed to store 42 in 8 bytes.

Getting it back is going to be a bit more work.

## Where did my 40 go?

Let's do exactly what I asked the computer to do, in one byte.

```text
42                  0010 1010
clear the low bits  0010 0000
put a 1 in there    0010 0001
shift right by 4    0000 0010
```

I'd just spent all this time looking at addresses with zeros at the end. So I did the same thing with an integer.

Who told me 42 was aligned?

Those four bits at the end were worth 10. I threw them away, then I put the wrong tag in there too. And because I made the very same mistake in `is_small`, if I'd only tested `is_small(make_small(42))` I'd have got a very reassuring `true`.

Let's give the number a bit of room first.

```text
42             0000 0010 1010
42 << 4        0010 1010 0000
tag            0000 0000 1111
OR             0010 1010 1111
```

`0x2af`. That's 687.

If you open `erl_term.h` and look for `make_small`, you'll see a `+` where I'm about to put a `|`. Try adding 15 to a number that ends in four zero bits. There's no carry into the bit on the left. As long as I've made room first, I get the same answer.

Now take the very same word and ask two different questions.

What's the value of the C integer I've just printed? 687.

Which Erlang integer am I looking at? 42.

If I actually wanted to store the Erlang integer 687 I'd have to start again.

## How many of these can we have?

Every time I give a bit to the tag, I halve the number of different values I can put in what's left.

| Bits for the tag | Possible tags | Bits left for the value |
|---:|---:|---:|
| 1 | 2 | 63 |
| 2 | 4 | 62 |
| 3 | 8 | 61 |
| 4 | 16 | 60 |

I've got 2 to the power of 60 different values. If I start at zero, I have to stop at 2 to the power of 60 minus one.

That minus one gets me every time.

You can see it with four bits. There are 16 ways to fill them and the last one is 15. And how do we get 15 if we already know we want four bits?

```text
1 << 4       1 0000
minus 1        1111
```

There's our mask.

```c
#include <stdbool.h>

#define SMALL_TAG_BITS 4
#define SMALL_TAG_MASK (((uintptr_t)1 << SMALL_TAG_BITS) - 1)
#define SMALL_TAG ((uintptr_t)0xF)
```

<p class="interjection"><em>You’ve written 15 twice.</em></p>

Yes. The mask tells me where to look. The tag tells me what I'd like to find there. If I want to check for a local pid tomorrow, I can keep the mask and look for 3.

Here's what I got in the terminal when I finally put the bits in the right place. I printed the original number in binary, the result of `is_small`, the number I got back and the whole term in binary.

```text
00000000 00000000 00000000 00000000 00000000 00000000 00000000 00101010
1
42
00000000 00000000 00000000 00000000 00000000 00000000 00000010 10101111
```

I was quite happy with that.

<p class="interjection"><em>And how do you store −42?</em></p>

Ah yes.

## Can I have my minus sign back?

Let's keep 16 bits on the page. We've given four of them to the tag, so the number on the left has 12 bits to play with.

```text
 42    0000 0010 1010 | 1111
```

To get the opposite of a number in two's complement, flip the bits and add one. Let's leave the tag alone.

```text
 42           0000 0010 1010 | 1111
flip          1111 1101 0101 | 1111
add one       1111 1101 0110 | 1111
```

Now read the last line in groups of four.

```text
1111 1101 0110 1111    0xfd6f
```

Keep an eye on that `fd6f`. We'll see it again in a minute.

Notice where I added the 1. It's four places from the end. Add 1 to the whole word and the tag goes from `1111` to `0000`. I've just turned my little integer into something that looks like a header.

<p class="interjection"><em>Do we have to do all that every time somebody gives us a negative number?</em></p>

Well, when I write `-42` in C, somebody has already done a good part of the work for me.

Here's the code in Photon as it stands today.

```c
Term make_small(intptr_t value) {
  return ((uintptr_t)value << SMALL_TAG_BITS) | SMALL_TAG;
}

bool is_small(Term term) {
  return (term & SMALL_TAG_MASK) == SMALL_TAG;
}

intptr_t get_small(Term term) {
  return (intptr_t)term >> SMALL_TAG_BITS;
}
```

Three functions. I think I've spent more time on the two casts than on the rest of the file.

The argument to `make_small` is signed. Before I shift it, I convert it to an unsigned integer. In C17 a left shift of a negative signed value is undefined. And we've already had enough fun with undefined shifts today.

On our 64-bit machine, converting −42 to `uintptr_t` gives me 2 to the power of 64 minus 42. In hex it's a lot of Fs followed by `d6`.

```text
             ffffffffffffffd6
shift by 4   fffffffffffffd60
add the tag  fffffffffffffd6f
```

There's the `fd6f` from the little example.

Now let's go the other way. Here are the bits I get if I shift the unsigned term right by four, and the bits I get if I cast it to `intptr_t` first and then shift.

```text
0fffffffffffffd6
ffffffffffffffd6
```

Look all the way to the left.

A logical shift put four zeros in the space it just made. An arithmetic shift copied the sign bit into those four places. I need the second one.

And since we know how to ask Clang now:

```asm
_get_small:
    asr x0, x0, #4
    ret
```

`asr`. Arithmetic shift right.

Here's what the little program in my terminal says now. I passed `make_small(-42)` to both functions.

```console
$ ./photon
is_small(-42) : true
get_small(-42): -42
```

There's a bit of small print here. With C17, converting that large unsigned word to a signed type that can't represent its value is implementation-defined, and so is shifting a negative signed integer to the right. I'm relying on the behaviour of Clang on my Mac for both. If I move Photon to another machine, these are two things I'll want to check.

I also had `typedef intptr_t Term` for a while. It worked. Then I turned on `-Wconversion` and Clang pointed out that I was carefully making an unsigned word just to turn it back into a signed one on the way out of the function.

So `Term` is unsigned again. I'll decide what the bits mean when I've had a look at the tag.

## Let's try to break it

With 60 bits and two's complement I've got as many negative values as I've got values on the other side, if I count zero on the other side.

That's −2⁵⁹ to 2⁵⁹ − 1.

Here's a run with the input, the word in hex and what I got back. I've included one number too many at each end.

```text
-576460752303423489 -> 7fffffffffffffff -> 576460752303423487
-576460752303423488 -> 800000000000000f -> -576460752303423488
-42 -> fffffffffffffd6f -> -42
-1 -> ffffffffffffffff -> -1
0 -> 000000000000000f -> 0
1 -> 000000000000001f -> 1
42 -> 00000000000002af -> 42
576460752303423487 -> 7fffffffffffffff -> 576460752303423487
576460752303423488 -> 800000000000000f -> -576460752303423488
```

I quite like −1. There's absolutely no room left to put another 1 anywhere.

As for the last line, I've added one to a rather large positive number and ended up with a rather large negative one.

<p class="interjection"><em>Does <code>is_small</code> catch it?</em></p>

Have a look at the second line and the last one. Give me just the word in the middle and tell me which line it came from.

We've lost the information already. The place to check the range is before the shift. For the moment `make_small` expects you to give it a number that fits. Our little VM has absolutely no idea what to do with the other ones.

Erlang does.

## Let's ask Erlang

```text
$ erl
Erlang/OTP 26 [erts-14.2.5.15] [source] [64-bit] [smp:28:28] [ds:28:28:10] [async-threads:1] [jit]

Eshell V14.2.5.15 (press Ctrl+G to abort, type help(). for help)
```

```erlang
1> 1 bsl 100.
1267650600228229401496703205376
```

Well, that went a bit better.

I've grouped the next few calls together and renumbered the prompts so you can try them in one shell.

There's a little function in `erts_debug` that tells us how many words a term would take up on the heap if we laid it out without sharing any of its parts. It's a debugging tool. I wouldn't build my billing system around it.

```erlang
2> erts_debug:flat_size(42).
0
```

Zero.

I've spent the whole day trying to get this thing down to one word and they've got it down to zero.

Let's put it in a tuple.

```erlang
3> erts_debug:flat_size({42}).
2
4> erts_debug:flat_size({42, 43}).
3
```

Where did the 42 go when it was on its own?

It was already in the word I gave to the function. There's nothing to follow. That word might be sitting in a register, on a stack or, as it happens, inside a tuple.

For `{42}` I follow a tagged pointer to a header and one element. Two words. Now add 43. Same header size, one more element. There's no second trip to the heap to find the 43.

And if I could have a look at the word for the first element on this build, I'd expect to find `0x2af`. That's a prediction from the [encoding in OTP](https://github.com/erlang/otp/blob/OTP-26.2.5.21/erts/emulator/beam/erl_term.h). `flat_size` hasn't shown us the bits.

What it can show us is exactly where we run out of room.

```erlang
5> [erts_debug:flat_size(1 bsl N) || N <- [58, 59, 100, 200]].
[0,2,3,5]
```

58 fits. 59 doesn't.

<p class="interjection"><em>But we’ve got 60 bits!</em></p>

Yes. And `1 bsl 59` puts a 1 in the very bit we use for the sign. We just tried that in C. It's the last line of our little disaster above.

Before you run the next one, have a look at the range again. Which of the two ends gets the extra number?

```erlang
6> B = 1 bsl 59.
576460752303423488
7> [erts_debug:flat_size(X) || X <- [B-1, B, -B, -B-1]].
[0,2,0,2]
```

Look at the two in the middle. Same number, give or take a minus sign, and the minus sign saves us two words on the heap.

I think that's the first time since I opened `erl_term.h` that I could tell you what Erlang was going to do by looking at something I'd written in C.

## Why two?

We've gone straight from zero to two. Where's one?

Have a look at [big.h](https://github.com/erlang/otp/blob/OTP-26.2.5.21/erts/emulator/beam/big.h). This time I knew what I was looking for.

```c
typedef Uint ErtsDigit;
#define BIG_NEED_SIZE(x) ((x) + 1)
```

There's the extra one.

The word we had in our hand now points to a boxed integer. On the heap there's a header that tells us, among other things, the sign and how many digits follow. Then we get the magnitude, one machine word per digit on this build.

<p class="interjection"><em>How big is a digit?</em></p>

I usually have ten of them to choose from.

Here I've got 18,446,744,073,709,551,616.

Let's do the maths for the big one. `1 bsl 200` is a 1 followed by 200 zeros. That's 201 bits. Three lots of 64 give me 192. I'm going to need a fourth word for the last nine bits, and a fifth for the header.

5.

And for `1 bsl 59`, the magnitude fits quite comfortably inside a single digit. All 64 bits are available to it now. One digit and one header.

2.

## One last thing

Take the big number we started with and subtract it from itself.

```erlang
8> A = 1 bsl 100.
1267650600228229401496703205376
9> {A - A, erts_debug:flat_size(A - A)}.
{0,0}
```

I did wonder for a minute if I'd get a big zero.

It would have been quite annoying. I'd have a zero that lives in a word, another zero that lives somewhere on the heap, and every time I wanted to know if two integers were equal I'd have to remember that they could be the same number in two different outfits.

Here I get my little zero back. The result fits again.

Photon can do the zero. We're still missing the bit where we put a number on the heap, point to it and get it back.

We'll need an address for that.

And this time, before I go anywhere near the bottom four bits, I'm going to check if there's anything in them.

Until next time!
