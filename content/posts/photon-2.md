+++
title = "Let’s build our own BEAM, part 2"
date = 2027-01-01
description = "Can I steal a few bits from a pointer?"
+++

At the end of [part 1](@/posts/photon-1.md) I needed an address. So I thought I'd start by finding out where 42 lives.

```console
$ ./photon
42
```

Well, thank you very much.

```c
uintptr_t value = 42;
uintptr_t *val = &value;
printf("%lu\n", *val);
void print_bits(uintptr_t value);
```

<p class="interjection"><em>Where’s the rest of the output?</em></p>

That's the whole thing.

I had the address in `val`. I went all the way to that address to fetch the number I'd put there two lines earlier and printed it.

And then, just in case the compiler had forgotten about `print_bits` since the top of the file, I declared it again.

I quite like the fact that I can do that in the middle of a function. I'd have liked it even more if, just this once, Clang had told me to piss off.

Mind you, I'd started with this.

```c
*uintptr_t val = &value;
```

That one it didn't like.

The star goes with the name in the declaration. Later on, if I write `*val`, I get the number. If I leave the star alone, I've got the address.

Let's try again.

```c
printf("%p\n", (void *)val);
print_bits((uintptr_t)val);
```

```console
$ clang -std=c17 -Wall -Wextra -Wpedantic -Werror -g -O0 main.c -o photon
$ ./photon
0x16b7b1e60
00000000 00000000 00000000 00000001 01101011 01111011 00011110 01100000
```

There you are.

## I'll have five

I compiled it again.

```console
$ clang -std=c17 -Wall -Wextra -Wpedantic -Werror -g -O0 main.c -o photon
$ ./photon
0x16d2d9e60
00000000 00000000 00000000 00000001 01101101 00101101 10011110 01100000
```

Different address. Same five zeros at the end.

I counted the digits in the address too. Nine of them, four bits each, that's 36 bits. What happened to the rest of my pointer?

Try printing 42 and see how many zeros `printf` puts in front of the 4.

With the leading zeros put back in, the second address is `0x000000016d2d9e60`.

Ah yes.

Anyway, I'm interested in the zeros at the other end. In [part 0](@/posts/photon-0.md) we lost four bytes because the compiler wanted a number to start at a multiple of eight. Today I'd quite like it to be a pain in the arse about that.

```c
printf("Alignment: %zu\n", _Alignof(uintptr_t));
```

```text
Alignment: 8
```

That buys me three zeros. I got the other two for free on both runs.

<p class="interjection"><em>Can you get me an address with just the three zeros?</em></p>

Let's put 41 right in front of 42.

```c
_Alignas(16) Term pair[] = {41, 42};
```

A `Term` in Photon is still a `uintptr_t`. I've asked for the beginning of the array to be on a multiple of 16. I want to be absolutely sure the first address ends in a nice round zero in hex.

How about the second one?

```c
printf("%p\n", (void *)&pair[0]);
printf("%p\n", (void *)&pair[1]);
```

```text
0x16b5fe310
0x16b5fe318
```

Eight bytes further. That 8 at the end is `1000` in binary.

I was under the impression that once I got round to allocating memory on the heap I'd be able to do something clever with the alignment. Both of these numbers are on my stack and I've already got all the zeros I need.

Let's steal two.

## How to subtract one from 42 with a pointer

If you remember the table in [The BEAM Book](https://blog.stenmans.org/theBeamBook/#_the_primary_tag), a word that ends in `10` points to something boxed. We'll get to what's in the box in a minute. For now I'm going to use the address of my second number to see if I can get it back.

```c
#define PRIMARY_TAG_BITS 2
#define PRIMARY_TAG_MASK (((uintptr_t)1 << PRIMARY_TAG_BITS) - 1)

#define BOXED_TAG ((uintptr_t)0x2)

#define make_boxed(ptr) ((Term)(ptr) | BOXED_TAG)
#define boxed_val(x)    ((Term *)((x) & ~PRIMARY_TAG_MASK))
```

I was going to use XOR. It would have worked too. If the last two bits are `00` I can flip the one I want, and when I come back later, flip it again.

I find it a bit easier to read this way. Put the tag in. Take the tag out.

```c
Term t = make_boxed(&pair[1]);
printf("0x%" PRIxPTR "\n", t);
printf("%" PRIuPTR "\n", *boxed_val(t));
```

```text
0x16b5fe31a
42
```

The last digit went from 8 to A. If I were to use that as an address I'd be two bytes into my number. `boxed_val` clears the last two bits and gives me a pointer to the beginning of it again.

Now, I've already got a perfectly good mask left over from the last article. We used it in `is_small` to look at the last four bits. What happens if I clear all four here?

```c
Term *oops = (Term *)(t & ~SMALL_TAG_MASK);
printf("%" PRIuPTR "\n", *oops);
```

```text
41
```

<p class="interjection"><em>Hang on. Isn’t that the other one?</em></p>

It bloody is.

Look at the two addresses again. Clear the whole A and we're back at `0x16b5fe310`. That's a perfectly good address. There's even an integer there.

I'd rather have had a segfault.

This is why I put 41 in the first slot. Had I put 42 in both, I could have written a lovely little test to make sure I got my number back.

And it would have passed.

One other thing about this little experiment. I'm relying on the way pointers turn into integers and back on my Mac. Also, please don't go looking for a BEAM header at `&pair[1]`. All I've got there at the moment is 42.

## Which numbers go in the box?

In the last article I managed to get these two results out of Photon.

```text
-576460752303423488 -> 800000000000000f -> -576460752303423488
576460752303423488 -> 800000000000000f -> -576460752303423488
```

The first one's fine. I'd like to catch the second one while I can still tell them apart.

Here's the range of a signed integer once we've given four bits to the tag. I've still got `SMALL_TAG_BITS` set to 4, and `CHAR_BIT` comes from `limits.h`.

```c
#define SMALL_PAYLOAD_BITS (sizeof(Term) * CHAR_BIT - SMALL_TAG_BITS)
#define SMALL_MAX ((intptr_t)(((uintptr_t)1 << (SMALL_PAYLOAD_BITS - 1)) - 1))
#define SMALL_MIN (-((intptr_t)((uintptr_t)1 << (SMALL_PAYLOAD_BITS - 1))))
```

That's −2⁵⁹ to 2⁵⁹ − 1 on my machine.

```c
return value >= SMALL_MIN && value <= SMALL_MAX;
```

I was quite happy with that until I went back to [big.h](https://github.com/erlang/otp/blob/OTP-26.2.5.21/erts/emulator/beam/big.h#L76-L92).

There's a comment in there about Clang and GCC generating suboptimal code for the obvious way of doing a range check.

And just below the comment, as an example of the obvious way of doing a range check, there's my code.

Well, shit.

## I can do it in one comparison

Say I want all the numbers from −3 to 3. Add 3 to the lot and now I want the numbers from 0 to 6.

If I give you 4, you get 7. Too big.

If I give you −4, you get −1.

<p class="interjection"><em>Which is less than 6.</em></p>

Depends who you ask. Give −1 to a `uintptr_t` on this machine and you'll get 18,446,744,073,709,551,615.

A bit more than 6.

So I did this. I put the two versions in a little file called `range.c` to have a look at the assembly.

```c
int clever(intptr_t value) {
    return (uintptr_t)(value - SMALL_MIN) <= (uintptr_t)(SMALL_MAX - SMALL_MIN);
}

int less_clever(intptr_t value) {
    return value >= SMALL_MIN && value <= SMALL_MAX;
}
```

Let's ask if the biggest number I can pass to that function fits in a small.

```c
printf("%d\n", clever(INTPTR_MAX));
```

```console
$ clang -std=c17 -fsanitize=undefined range.c -o range
$ ./range
range.c:10:30: runtime error: signed integer overflow: 9223372036854775807 - -576460752303423488 cannot be represented in type 'intptr_t' (aka 'long')
0
SUMMARY: UndefinedBehaviorSanitizer: undefined-behavior range.c:10:30
```

Zero.

That's the right answer.

I do wish C would stop giving me the right answer when I fuck up.

Have a look at the first cast. What am I converting to an unsigned integer?

The result of the subtraction.

And what do I have to do to get the result of the subtraction?

Oh.

I'd spent quite some time making sure that a number just below the bottom of my interval would wrap round to a very large unsigned number. At the other end I'd added 2⁵⁹ to the largest signed integer I had, in a signed integer.

Let's move the closing parenthesis a bit to the left and do the subtraction in unsigned arithmetic.

```c
int clever(intptr_t value) {
    return ((uintptr_t)value - (uintptr_t)SMALL_MIN)
        <= (uintptr_t)(SMALL_MAX - SMALL_MIN);
}
```

The distance between the two ends fits quite comfortably in an `intptr_t`. It's 2⁶⁰ − 1.

Here's what I got with `clang -std=c17 -O3 -S range.c` on my Mac. Apple Clang 21, ARM64. I've taken the directives and comments out.

```asm
_clever:
    mov     x8, #576460752303423488
    add     x8, x0, x8
    lsr     x8, x8, #60
    cmp     x8, #0
    cset    w0, eq
    ret

_less_clever:
    mov     x8, #576460752303423488
    add     x8, x0, x8
    lsr     x8, x8, #60
    cmp     x8, #0
    cset    w0, eq
    ret
```

I checked. I haven't pasted the same function twice.

Add 2⁵⁹, throw away the bottom 60 bits and see if there's anything left. `cset` puts a 1 in `w0` if the comparison came out equal, otherwise a 0.

Same instructions. One comparison. No conditional jump.

<p class="interjection"><em>What does Clang do with their version?</em></p>

Good question. I hadn't actually tried their version.

There's a bit of machinery in the macro to deal with different sizes of integers. Here's what the 64-bit case boils down to for the signed argument I'm giving it.

```c
int otp(intptr_t x) {
    return (uint64_t)((x >> 59) + 1) < 2;
}
```

```asm
_otp:
    asr     x8, x0, #59
    add     x8, x8, #1
    cmp     x8, #2
    cset    w0, lo
    ret
```

Oh you bastards.

Where did the `mov` go?

They don't need my enormous constant. They shift first.

Remember `asr` from the last article? It's the one that copies the sign bit. Take any positive small integer and move it 59 places to the right. You get zero. Do the same thing with any negative small integer and you get −1.

Let's try the two numbers at each end of the range.

| `x` | `x >> 59` | Add 1 | Less than 2, unsigned? |
|---:|---:|---:|:---:|
| −2⁵⁹ − 1 | −2 | −1 | No |
| −2⁵⁹ | −1 | 0 | Yes |
| 2⁵⁹ − 1 | 0 | 1 | Yes |
| 2⁵⁹ | 1 | 2 | No |

There's my −1 going all the way round to the other end again.

I love this. I'd gone looking for a way to get rid of a comparison and they'd got rid of the number.

That's one instruction less in this little function on this compiler. I've got absolutely no idea how much time that would save me in Photon. So far the busiest bit of my virtual machine is `printf`.

I'll keep this one.

```c
static inline int fits_small(intptr_t value) {
    return value >= SMALL_MIN && value <= SMALL_MAX;
}
```

## Let's spend the 16 bytes

I've got a number that doesn't fit. I'll need somewhere to put it, and if you remember the end of part 1, Erlang reckons two words ought to do it.

```c
typedef uintptr_t PhotonDigit;

typedef struct {
    Term header;
    PhotonDigit digits[];
} PhotonBignum;
```

<p class="interjection"><em>How many digits did you put in there?</em></p>

```c
printf("%zu\n", sizeof(PhotonBignum));
printf("%zu\n", offsetof(PhotonBignum, digits));
printf("%zu\n", sizeof(PhotonDigit));
```

```text
8
8
8
```

None.

This is a *flexible array member*. I can leave the size of the last array out and decide how much room I want for it when I allocate the whole thing. There's no pointer to an array hiding in the struct either. The first digit starts eight bytes from the beginning of the object.

If you've got part 0 open, have a look at the first struct we wrote. The second field started at offset 8 too.

Back then I had to go looking for four bytes between the two fields. Now I've got a whole field starting at the end of the struct.

I missed C.

For the time being I get my numbers from an `intptr_t`. Even if I take the most negative one and ask for its magnitude, the answer fits in one *unsigned* word.

```c
PhotonBignum *big = malloc(sizeof *big + sizeof(PhotonDigit));
```

Eight bytes for the header, eight for the digit, one call to `malloc`. The 16 bytes I was so annoyed about spending on 42 are quite reasonable for 576460752303423488.

<p class="interjection"><em>How can you write <code>*big</code> when <code>malloc</code> hasn’t even run yet?</em></p>

I did have a good look at that line.

Here `sizeof` only needs the type of `*big`. It doesn't evaluate the expression. If I'd written `sizeof big`, I'd have asked for the size of a pointer instead.

And how big is a pointer on my Mac?

Eight bytes.

Of course.

One little detail before we fill it in. What I'm allocating here is a single object with the C allocator. In Erlang these two words can sit next to a whole lot of other things on a process heap. `erts_debug:flat_size/1` didn't tell us how many times anybody called `malloc`.

## I was expecting 1111

Here's how [OTP 26 lays out the header](https://github.com/erlang/otp/blob/OTP-26.2.5.21/erts/emulator/beam/erl_term.h#L126-L161). We'll do the same thing.

```c
#define HEADER_ARITY_SHIFT 6
#define HEADER_TAG_MASK    ((Term)0x3F)

#define POS_BIG_TAG ((Term)0x2 << PRIMARY_TAG_BITS)
#define NEG_BIG_TAG ((Term)0x3 << PRIMARY_TAG_BITS)

static inline Term make_big_header(size_t arity, bool negative) {
    Term tag = negative ? NEG_BIG_TAG : POS_BIG_TAG;
    return ((Term)arity << HEADER_ARITY_SHIFT) | tag;
}
```

The arity here is the number of digits that follow the header. I'll give it one and print the last byte for each sign.

```text
01001000
01001100
```

I went back to [the table in the book](https://blog.stenmans.org/theBeamBook/#_immediates).

`11` for an immediate. Another `11` for a small integer.

Where the hell is my `1111`?

<p class="interjection"><em>What was wrong with your number in the first place?</em></p>

It wasn't small.

Right.

Well, in that case I should see `10` for boxed.

I haven't got that either.

It took me a little while to realise I was looking at the contents of a box I hadn't finished making, trying to find the address of the box.

Let's read that first byte from the right.

| Arity, last two bits | Subtag | Primary tag |
|:---:|:---:|:---:|
| `01` | `0010` | `00` |
| `01` | `0011` | `00` |

Both words end in `00`. They're headers. Look two places further to the left and you'll see the only bit that changes when we change the sign.

As for the `10`, let's finish the bloody box.

## How big is minus the smallest number?

```c
static Term make_big(intptr_t value) {
    assert(!fits_small(value));

    PhotonBignum *big = malloc(sizeof *big + sizeof(PhotonDigit));

    if (big == NULL) {
        perror("malloc");
        exit(EXIT_FAILURE);
    }

    bool negative = value < 0;
    PhotonDigit magnitude = (PhotonDigit)value;

    if (negative) {
        magnitude = 0 - magnitude;
    }

    big->header = make_big_header(1, negative);
    big->digits[0] = magnitude;

    return make_boxed(big);
}
```

There's the `10`. Last line.

I've put `assert.h`, `stdbool.h` and `stdlib.h` at the top of the file. And yes, my strategy for running out of memory is to print an error and bring the entire virtual machine down. Please don't put your phone exchange on Photon just yet.

<p class="interjection"><em>Why didn’t you just write <code>-value</code>?</em></p>

Because I'd quite like to be able to do this.

```c
Term term = make_big(INTPTR_MIN);
```

The smallest number I can pass to that function is −9,223,372,036,854,775,808. If I write `-value`, I need somewhere to put 9,223,372,036,854,775,808.

The largest positive number I've got in that type is 9,223,372,036,854,775,807.

One short.

And I know a chap who'd happily put a cast around the whole expression and call it a day.

Let's do it with eight bits again. Give me −42. When I convert it to an unsigned byte I get 256 − 42, which is 214. Now take 214 away from zero in arithmetic modulo 256.

I'm back at 42.

And for −128? I get 128. Subtract it from zero, go round the clock and I get 128 again. There's room for it this time.

That's what those two lines do with 64 bits, with the subtraction happening in `PhotonDigit`. We keep the sign in the header and give the digit the whole word for the magnitude.

## Can I see the three words?

Yes. Let's start with the number we managed to turn negative in part 1.

```c
Term term = make_big(SMALL_MAX + 1);

assert(is_boxed(term));

PhotonBignum *big = (PhotonBignum *)boxed_val(term);

print_bits(term);
print_bits(big->header);
print_bits(big->digits[0]);

free(big);
```

I'm compiling with both sanitizers on now.

```console
$ clang -std=c17 -Wall -Wextra -Wpedantic -Werror \
    -fsanitize=address,undefined \
    -fno-omit-frame-pointer \
    -g -O0 main.c -o photon
$ ./photon
00000000 00000000 01100000 00100000 00000000 00000000 00001001 01110010
00000000 00000000 00000000 00000000 00000000 00000000 00000000 01001000
00001000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
```

There it is. See the `10` at the end of the first line?

Clear it and you can go and read the second line. Move along one word and you get the third.

Try finding the address of the digit in those three lines. I'll wait.

You have to work it out. There's no pointer to it anywhere. Add eight to the address of the header. Here's another run with the addresses on the left of the two words I allocated.

```text
term    0x602000000af2
header  0x602000000af0  0x0000000000000048
digit   0x602000000af8  0x0800000000000000
```

Look at the last byte of each address. F0, F8. Same eight bytes between neighbours as we had with 41 and 42.

The word I pass around ends in F2. The address I give back to `free` ends in F0. I'd rather we didn't give the allocator any more surprises today.

<p class="interjection"><em>Which two of those three words would Erlang count?</em></p>

Cover the first line with your hand.

Those are the two words. I already had somewhere to put the term before I called `make_big`. That's where 42 went last time, tag and all.

Now let's give it `INTPTR_MIN`. Here's what I got when I changed the argument and ran it again.

```console
$ ./photon
00000000 00000000 01100000 00100000 00000000 00000000 00001001 01110010
00000000 00000000 00000000 00000000 00000000 00000000 00000000 01001100
10000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
```

Look at that 1 on the far left.

All of part 1 I was trying to get that bit to tell me whether my number was negative. Now it's worth 9,223,372,036,854,775,808 and the minus sign has moved to the line above.

I wanted to see just the sign change. That was a rather stupid pair of numbers to pick for that. I'd changed the magnitude as well.

So I tried `-INTPTR_MAX` and `INTPTR_MAX`. Here are the two words on the heap for each run, in that order.

```text
00000000 00000000 00000000 00000000 00000000 00000000 00000000 01001100
01111111 11111111 11111111 11111111 11111111 11111111 11111111 11111111

00000000 00000000 00000000 00000000 00000000 00000000 00000000 01001000
01111111 11111111 11111111 11111111 11111111 11111111 11111111 11111111
```

Much better.

## One bit

```c
#define BIG_SIGN_BIT (POS_BIG_TAG ^ NEG_BIG_TAG)
#define BIG_TAG_MASK (HEADER_TAG_MASK & ~BIG_SIGN_BIT)
```

XOR the two tags and all the bits they have in common disappear. What's left is `0x04`.

<p class="interjection"><em>So if I want the opposite of a number I just flip that bit?</em></p>

That was my first thought too. Whether I've got one digit or fifteen million of them, I only have to touch one bit.

Now suppose I write this in Erlang.

```erlang
A = 1 bsl 59,
B = A,
C = -B.
```

If I let `A` and `B` point at the same object and go and change the sign in the header, I'm going to have a hell of a time explaining to `A` what happened.

Fine. I'll leave the original alone, allocate two words for `C` and flip the bit in the copy.

<p class="interjection"><em>How many words does minus 2⁵⁹ take on the heap?</em></p>

Oh for fuck's sake.

Zero.

It's `SMALL_MIN`. I've just allocated a perfectly good bignum for a number that fits in a small.

I'm going to leave arithmetic alone for today.

There's something I can do with that bit without getting into trouble though. Ignore it.

```c
#define is_boxed(x) (((x) & PRIMARY_TAG_MASK) == BOXED_TAG)

static inline int is_big(Term term) {
    return is_boxed(term) &&
           ((*boxed_val(term) & BIG_TAG_MASK) == POS_BIG_TAG);
}
```

The mask used to be `0x3f`. Take out the sign bit and it's `0x3b`.

| Header | AND with `0x3b` |
|---|---|
| `0x48` | `0x08` |
| `0x4c` | `0x08` |

One comparison for both kinds of bignum. And if you open [erl_term.h](https://github.com/erlang/otp/blob/OTP-26.2.5.21/erts/emulator/beam/erl_term.h#L400-L419) again, look for `_is_bignum_header`. They take the bit out of the mask with a subtraction. Same idea.

There's a little `&&` in there that I'm rather fond of. Try passing `is_big` the small integer 42.

The word is `0x2af`. It ends in `11`. The left hand side is false, so C leaves the right hand side alone.

Had I done it the other way round, I'd be trying to read a header at address `0x2ac`.

And I'd probably get that segfault I asked for earlier.

This assumes I've been given a valid Photon term to start with. I can make the integer 2 pass `is_boxed` quite easily. I wouldn't follow it anywhere.

Once I know what I'm looking at, I can ask the other two questions.

```c
static inline int is_negative_big(Term term) {
    assert(is_big(term));
    return (*boxed_val(term) & BIG_SIGN_BIT) != 0;
}

static inline size_t big_arity(Term term) {
    assert(is_big(term));
    return *boxed_val(term) >> HEADER_ARITY_SHIFT;
}
```

I went through a phase of putting `? 1 : 0` after all my comparisons. Turns out C had already gone to the trouble of doing that for me.

## I'd like an integer please

One thing was beginning to annoy me about all this.

If I'm the one who has to decide whether to call `make_small` or `make_big` every time I want a number, what's the point of writing a bloody virtual machine?

```c
static inline Term make_small(intptr_t value) {
    assert(fits_small(value));
    return ((Term)value << SMALL_TAG_BITS) | SMALL_TAG;
}

Term make_integer(intptr_t value) {
    if (fits_small(value)) {
        return make_small(value);
    }

    return make_big(value);
}
```

There. The check in `make_integer` stays even when I compile with `NDEBUG` and all my assertions disappear.

Let's run straight across both ends of the interval.

```c
int main(void) {
    intptr_t values[] = {
        SMALL_MIN - 1, SMALL_MIN, SMALL_MAX, SMALL_MAX + 1
    };

    for (size_t i = 0; i < sizeof values / sizeof values[0]; i++) {
        Term t = make_integer(values[i]);

        printf("%" PRIdPTR " -> ", values[i]);

        if (is_small(t)) {
            printf("small\n");
        } else if (is_big(t)) {
            printf("big (negative=%d, arity=%zu)\n",
                   is_negative_big(t), big_arity(t));

            free(boxed_val(t));
        }
    }

    return 0;
}
```

```console
$ ./photon
-576460752303423489 -> big (negative=1, arity=1)
-576460752303423488 -> small
576460752303423487 -> small
576460752303423488 -> big (negative=0, arity=1)
```

Let's ask Erlang the same question, in the same order this time.

```erlang
1> B = 1 bsl 59.
576460752303423488
2> [erts_debug:flat_size(X) || X <- [-B-1, -B, B-1, B]].
[2,0,0,2]
```

Two, zero, zero, two.

There's something quite satisfying about that last line. I had exactly the same four answers in the last article, and I couldn't have told you what to put in the first two words.

Now I can give you their address.

## One last thing

We can now represent every integer my machine can give me.

Which is great.

Anyway.

```erlang
1> 1 bsl 100.
1267650600228229401496703205376
```

Fuck.
