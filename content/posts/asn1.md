+++
title = "How did 2024 fit in a byte?"
date = 2026-12-29
description = "I got a whole year into a byte. Then I needed two bytes to send a zero."
+++

I wanted to contribute to Erlang/OTP.

So I went through the open issues on GitHub and found [this one](https://github.com/erlang/otp/issues/11882). A bug in the ASN.1 compiler.

It had a small example, a stack trace and even the line number where the compiler crashed.

There was one small problem.

I had absolutely no idea what ASN.1 was.

## What's ASN.1?

ASN.1 stands for Abstract Syntax Notation One.

That didn't help me much either.

If you've ever used Protocol Buffers to get, say, a Ruby application to talk to an Elixir one, the first bit will look familiar.

You write down what the two applications are going to send each other, give the file to a compiler and get some code to encode and decode your data.

Let's send a year.

Create a file called `Numbers.asn1`.

```text
Numbers DEFINITIONS ::= BEGIN

Year ::= INTEGER (2000..2025)

END
```

Open an Erlang shell in the same directory. I'm using OTP 29.0.3. I've asked the shell to print the numbers in binaries. Otherwise, when it can, it shows me the corresponding characters.

```erlang
1> shell:strings(false).
true
2> asn1ct:compile("Numbers.asn1", [uper]).
ok
3> 'Numbers':encode('Year', 2024).
{ok,<<192>>}
```

Wait.

192?

```erlang
4> 'Numbers':decode('Year', <<192>>).
{ok,2024}
```

Well, apparently.

Had I left the shell alone, it would have printed `<<"À">>`. I'm not sure that would have helped.

Let's keep that byte for later.

```erlang
5> {ok, <<Byte>>} = 'Numbers':encode('Year', 2024).
{ok,<<192>>}
6> Byte.
192
```

Last time I checked, the biggest unsigned integer I could fit in a byte was 255.

So where did the rest of my year go?

## Who cares about 2000?

My first thought was that there was some clever maths involved. Maybe it had found a divisor and was storing an exponent somewhere?

Let's try another year.

```erlang
7> 'Numbers':encode('Year', 2001).
{ok,<<8>>}
8> 'Numbers':encode('Year', 2000).
{ok,<<0>>}
```

Ah.

Have another look at our definition.

```text
Year ::= INTEGER (2000..2025)
```

If you already know the first possible year is 2000, why would I bother sending you 2000?

I can just tell you how far I am from it.

```erlang
9> 2024 - 2000.
24
```

<p class="interjection"><em>Well, 24 isn't 192 either.</em></p>

Fair enough.

When we compiled our file, Erlang wrote a few files next to it. One of them is called `Numbers.erl`. Open it and look for `enc_Year`.

I took the liberty of indenting it a bit.

```erlang
enc_Year(Val) ->
    Val@sub = Val - 2000,
    if
        0 =< Val@sub, Val@sub < 26 ->
            <<Val@sub:5>>;
        true ->
            exit({error,{asn1,{illegal_integer,Val}}})
    end.
```

There's our subtraction.

And look at the `5`.

We have 26 years to choose from. Four bits give us 16 possibilities, five give us 32. Let's see what we get if we call that function ourselves.

```erlang
10> 'Numbers':enc_Year(2024).
<<24:5>>
```

There it is!

`uper` stands for Unaligned Packed Encoding Rules. It's one of [several ways](https://www.erlang.org/doc/apps/asn1/asn1ct.html) to encode the same ASN.1 data. Here we can use exactly five bits for a year. Once we've finished encoding the whole message, we fill the rest of the last byte with zeroes.

```text
         year   padding
2000     00000  000         0
2001     00001  000         8
2024     11000  000       192
2025     11001  000       200
```

Remember the [four bytes we lost writing a virtual machine](@/posts/photon-0.md)?

Padding.

Again.

## What else fits in 192?

Let's add two lines just before `END`.

```text
D ::= INTEGER (0..9) (1 | 2)
Pair ::= SEQUENCE { a D, b D }
```

I know, that's a rather convoluted way of saying that a number can be either 1 or 2. Bear with me.

Recompile the file. I'll use `maps` so we can give Erlang a map for our pair.

```erlang
11> asn1ct:compile("Numbers.asn1", [uper, maps]).
ok
12> 'Numbers':encode('Pair', #{a => 2, b => 2}).
{ok,<<192>>}
```

Oh come on.

We still have `Byte` from earlier. Let's use it.

```erlang
13> 'Numbers':decode('Year', <<Byte>>).
{ok,2024}
14> 'Numbers':decode('Pair', <<Byte>>).
{ok,#{a => 2,b => 2}}
```

Same subtraction as before. The smallest possible value is 1. Subtract 1 from 2 and you get 1, which fits quite nicely in a single bit.

We have two of them.

```text
Year    11000 000
Pair    1 1 000000
```

For the year, the third bit is part of the number. For the pair, we've already finished reading the message.

The more the compiler knows, the less we have to send.

Now imagine the compiler forgot about the second constraint on `D`. It would have to leave room for ten possible values. Four bits each. Our two twos would take up the whole byte.

And the funny thing is, if all I did was check the size of the result, I'd never notice.

## Wasn't I supposed to fix a bug?

Here's why I wrote `D` like that. Take the `(1 | 2)` part, give the set of values a name and refer to it.

Save this one as `Bug.asn1`.

```text
Bug DEFINITIONS ::= BEGIN
VI INTEGER (0..9) ::= {1 | 2}
D ::= VI
END
```

That's one of the examples [gomaja reported](https://github.com/erlang/otp/issues/11882), with a shorter module name.

```erlang
15> asn1ct:compile("Bug.asn1", [uper]).
Internal error: error:{badrecord,
                       {valuedef,false,2,'VI',
                        ...
```

I'll spare you the rest of the stack trace. The first entry takes us to [line 2580 of asn1ct_check.erl](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/src/asn1ct_check.erl#L2566-L2582).

```erlang
case RefTypeDef#typedef.checked of
```

The compiler is trying to read the `checked` field of a `typedef` record. We've got a `valuedef`.

I opened [asn1_records.hrl](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/src/asn1_records.hrl#L43-L45).

```erlang
-record(typedef,{checked=false,pos,name,typespec}).
-record(valuedef,{checked=false,pos,name,type,value,module}).
```

They both have a `checked` field. It's even in the same place.

But an Erlang record is a tuple with the name of the record as its first element. Erlang checks that we've got the right record before giving us the field.

Which is quite handy, because two lines later we'd be asking for `typespec`.

## A little database

I had a stupid question at this point. Could I use a type before defining it?

```text
myAge Age ::= 35
Age ::= INTEGER (0..150)
```

Yes. I tried it both ways.

Before checking the types, the compiler [puts all the definitions in ETS](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/src/asn1ct_check.erl#L5635-L5653), Erlang's in-memory tables. So by the time it gets to `myAge`, it can look up `Age` wherever I put it in the file.

That's also how it found `VI`. It found exactly what the parser had put there.

Following `checkv/2` led me to [the code that turns a value set into a type definition](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/src/asn1ct_check.erl#L335-L346).

```erlang
CheckedVSDef = #typedef{checked=true,pos=Pos,
                        name=Name,typespec=VSet},
asn1_db:dbput(S#state.mname, Name, CheckedVSDef),
{valueset,Name}
```

I spent a bit of time staring at that last line. Why go through all this trouble to build a `typedef` and then return `{valueset,Name}`?

Well, look at the line just above it. The record is already in the database. The tuple tells the caller which name to take off the list of ordinary values.

So why on earth was I still getting a `valuedef`?

Have a look at [the order in which the compiler does things](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/src/asn1ct_check.erl#L97-L105).

```erlang
Terror = checkt(S, Types),
%% ...
Verror = checkv(S, Values ++ ObjectSets),
```

We're checking `D` on the first line.

The code I'd just found runs on the second one.

We never get there.

## How many ways can you write 5 to 10?

I needed a test.

There's a file in the OTP test suite called [ConstraintEquivalence.asn1](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/test/asn1_SUITE_data/ConstraintEquivalence.asn1#L31-L58). Here's a small part of it.

```text
RangeX00 ::= INTEGER (5..10)
RangeX01 ::= INTEGER (4<..<11)
RangeX02 ::= INTEGER (5..<11)
RangeX03 ::= INTEGER (4<..10)
RangeX04 ::= INTEGER (5|6|7|8|9|10)
```

It goes on for quite a while.

<p class="interjection"><em>What's the X for?</em></p>

I'm glad you asked. This is probably my favourite line in the whole thing.

```erlang
{Name,_} = lists:splitwith(fun(C) -> C =/= $X end, Name1),
```

[The test](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/test/asn1_SUITE.erl#L600-L625) asks the compiler to dump its internal representation into a file with the `.abs` extension. It reads the file, takes everything before the first X in each type name and groups the constraints by that name.

All five types above end up under `Range`. If there's more than one distinct set of constraints in the group, the test fails.

I could write a regression test by coming up with yet another way of saying 5 to 10.

```text
RangeValues INTEGER (0..20) ::= {5..10}
RangeX33 ::= RangeValues
```

There you go.

```text
Internal error: error:{badrecord,
                       {valuedef,false,60,'RangeValues',
```

I've rarely been so pleased to see a compiler crash.

## I forgot to compile the compiler

What if, when we look up a type and find a value set, we ask the existing `check_value/2` function to check it right there and then?

I added [a clause to the case expression](https://github.com/Maartz/otp/commit/2babe82b9eb0aa74714b3eb25bdaf0fe507c8e13) that handles the result of the lookup. Here it is with a little more room.

```erlang
{TmpRefMod, #valuedef{value={valueset,_},
                      pos=VSPos, name=Name}=TmpVDef} ->
    {valueset, VSet} = check_value(S, TmpVDef),
    {TmpRefMod, #typedef{checked=true, pos=VSPos,
                         name=Name, typespec=VSet}, false};
```

I saved the file, went back to my shell and compiled the ASN.1 file again.

Same crash.

Same line number.

Hang on. I'd just added three lines above it.

```erlang
code:which(asn1ct_check).
```

The path ended in `lib/asn1-5.5/ebin/asn1ct_check.beam`. The copy that came with Erlang.

I could have spent all evening editing the other one.

If you want to try this, start an Erlang shell at the root of [the checkout with the first change](https://github.com/Maartz/otp/tree/2babe82b9eb0aa74714b3eb25bdaf0fe507c8e13). I used an empty directory for the generated files.

```erlang
Out = "/tmp/asn1-year".
ok = file:make_dir(Out).
File = "lib/asn1/test/asn1_SUITE_data/"
       "ConstraintEquivalence.asn1".
Run = fun() ->
    asn1ct:compile(File, [abs, {outdir, Out}])
end.
```

Call `Run()` and we get our `badrecord` again.

Now, in the same shell, compile and load the part of the compiler we just changed.

```erlang
6> c:c("lib/asn1/src/asn1ct_check.erl", [{outdir, Out}]).
{ok,asn1ct_check}
7> Run().
ok
```

I've left out the compiler warnings. Have another look at when we defined `Run`.

It was already there when the compiler crashed. I kept the same function, the same input file and the same VM. In between the two calls I replaced a piece of the compiler it was calling.

I quite like Erlang.

## Where did that extra byte come from?

There was another example in the issue. Here's a small variation on it, in a file called `Octets.asn1`.

```text
Octets DEFINITIONS ::= BEGIN
Values OCTET STRING (SIZE(1)) ::= {'00'H | '01'H}
A ::= OCTET STRING (SIZE(1)) ('00'H | '01'H)
B ::= Values
END
```

An octet is a byte. We want exactly one of them and it can contain either zero or one.

Save it in the directory where you started the shell, so Erlang can find the generated module. Let's send a zero.

```erlang
8> asn1ct:compile("Octets.asn1", [uper]).
ok
9> 'Octets':encode('A', <<0>>).
{ok,<<0>>}
10> 'Octets':encode('B', <<0>>).
{ok,<<1,0>>}
```

I managed to get 2024 into a byte and now I need two of them to send a zero.

What's the 1 doing there?

It's telling you how many bytes to read.

<p class="interjection"><em>But we already told it how many bytes to read.</em></p>

Yes. Twice, actually.

I added both spellings to the test, called them `OctetsX0` and `OctetsX1` and had a look at the constraints. Here's what I got, shortened a bit.

```text
OctetsX0    SizeConstraint {1,1}
            SingleValue    00 or 01

OctetsX1    SingleValue    00 or 01
```

Where did `SIZE(1)` go?

Back to [the function I was so pleased I could reuse](https://github.com/erlang/otp/blob/4f76819c42f56fdd02c90b61ea98a4254272a4c6/lib/asn1/src/asn1ct_check.erl#L1712-L1716).

```erlang
NewType = Type#type{constraint=[Constr]},
```

`Type` already had a list of constraints. We'd just replaced the whole list with a brand new one containing the two allowed values.

And now I knew why my first test passed.

Take all the integers between 0 and 20. Keep only the ones between 5 and 10.

Now forget I ever said anything about 0 and 20.

What do you have left?

Exactly the same six integers.

I could throw away the first constraint and my test would happily tell me I'd got the right answer.

So I [kept the existing constraints](https://github.com/Maartz/otp/commit/978d0f3ba208107ca263d3d0c07311227999dc6b).

```erlang
NewType = Type#type{constraint=Type#type.constraint ++ [Constr]},
```

If you're following along, change that line in `lib/asn1/src/asn1ct_check.erl` and save it. We can do the rest from the shell we've had open all this time.

```erlang
11> c:c("lib/asn1/src/asn1ct_check.erl", [{outdir, Out}]).
{ok,asn1ct_check}
12> asn1ct:compile("Octets.asn1", [uper]).
ok
13> 'Octets':encode('B', <<0>>).
{ok,<<0>>}
```

One byte. *(the dust 🎶)*

## One last thing

I opened [a pull request](https://github.com/erlang/otp/pull/12550).

While checking what would happen if the definitions lived in two different modules, I managed to crash the compiler again. I started removing things from the example and eventually got rid of the entire second module.

Here's all that's left.

```text
Local DEFINITIONS ::= BEGIN
Base ::= INTEGER (0..20)
Derived Base ::= {5..10}
D ::= Derived
END
```

Look familiar?

This time I gave `INTEGER (0..20)` a name too.

```text
Internal error: error:function_clause
```

Different error this time. I got the same one on OTP 27, 28 and 29, so at least I hadn't introduced it.

I started the evening looking for an open issue in Erlang/OTP.

[I've added one](https://github.com/erlang/otp/issues/12551).
