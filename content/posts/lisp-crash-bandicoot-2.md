+++
title = "The Lisp that ran Crash Bandicoot, part 2"
date = 2026-06-08
description = "A loop that says goodbye, a crate worth ten points, and 3.2 GB I didn't ask for"
+++

In [part 1](@/posts/lisp-crash-bandicoot-1.md), I wanted to change the height of a jump and stay next to my crate.

I've got Emacs. I've got Lisp.

I'm missing a PlayStation development kit.

Well, let's see how far we can go with a loop that says hello.

## Let's go

I ran the Common Lisp examples on my Mac, an M3 Ultra, with [SBCL](https://www.sbcl.org/) 2.6.9. On a Mac you can install it with `brew install sbcl`. Open a terminal and type:

```console
$ sbcl --noinform --no-userinit
*
```

That's it. The little star is the prompt.

If you've got SLIME or SLY in Emacs, you can send a function to the running Lisp straight from the buffer. For the next bit I'd actually like you to use the terminal. I want to show you what happens to that star.

```lisp
(defun message () "hello")

(defun play ()
  (loop for i from 1 to 6 do
    (format t "[tick ~d] ~a~%" i (message))
    (when (= i 4) (break "Change MESSAGE now"))))
```

Two little things if you're new to Lisp. `(message)` calls the function with no arguments, and `format` with `t` as the first argument prints to the standard output. The funny little things in the string are a decimal number, something to print and a new line.

Go on, play.

```text
* (play)
[tick 1] hello
[tick 2] hello
[tick 3] hello
[tick 4] hello

debugger invoked on a SIMPLE-CONDITION in thread ...
  Change MESSAGE now

restarts (invokable by number or by possibly-abbreviated name):
  0: [CONTINUE] Return from BREAK.
  1: [ABORT   ] Exit debugger, returning to top level.

(PLAY)
   source: (BREAK "Change MESSAGE now")
0]
```

We've written two functions and we're already in the debugger.

For once I did it on purpose.

See the `0]`? You can type Lisp there too. Leave `play` alone, and give `message` another definition.

```text
0] (defun message () "goodbye")
WARNING: redefining COMMON-LISP-USER::MESSAGE in DEFUN
MESSAGE
0]
```

Now choose `CONTINUE`. It's number 0 in my session. If your list is different, use the number next to `CONTINUE`.

```text
0] 0
[tick 5] goodbye
[tick 6] goodbye
NIL
*
```

It says goodbye. Great.

Have a look at the number on the left though.

It's 5.

If I'd stopped the loop, changed the function and started the loop again, it would say goodbye too. But it would be tick 1.

That's my crate.

I used `break` so you could take your time typing. In the first version there was a `sleep` in there. I don't think typing speed should be a requirement for this article.

## Did we change a running function?

I was going to say yes. Then I had a look at what we'd just done.

When `break` ran, `message` had already returned. The function that was still running was `play`.

We didn't change a single line of `play`.

What we'd really like to know is how the very same call to `(message)` can give us two different strings. Let's try to get hold of the old function before we lose it.

Remember our two jumps?

```lisp
(defun bounce (held)
  (declare (ignore held))
  12)

(defun land (held) (bounce held))

(defparameter *old* #'bounce)
```

`held` tells us if the player is still holding the button. I ignore it for now. `#'bounce` gives me the function, and I keep it in a variable.

```lisp
(land t)            ; 12
(funcall *old* t)   ; 12
(funcall 'bounce t) ; 12
```

<p class="interjection"><em>Why did you put a <code>#</code> in front of one and not the other?</em></p>

Let's change the jump first.

```lisp
(defun bounce (held)
  (if held 15 12))

(list (land t)
      (funcall *old* t)
      (funcall 'bounce t))
```

```text
(15 12 15)
```

Ah!

We've got two versions of `bounce`, and I can still call both of them.

`'bounce` gives me a symbol. Pass that symbol to `funcall` and it looks for its global function definition when I make the call. `*old*` already contains a function. There's nothing to look up.

If you want to have a look at the function attached to the symbol, try `(symbol-function 'bounce)`.

The first 15 is the interesting one. We compiled `land` when the answer was always 12. It still picked up the new definition on the next call. That's the bit of late binding we used in the loop.

<p class="interjection"><em>So there’s a search through all the function names every time I jump?</em></p>

That would be a rather expensive jump. All I need is a way for a call to get to the current definition. Imagine giving each name a little slot and letting the caller remember where the slot is. Change what's in the slot and the caller can stay exactly where it is.

That's a way to picture the result. A compiler can do rather more clever things with calls. For instance, if I ask it to inline `bounce` and it puts the actual calculation inside `land`, there may be no call left to redirect. I'd have to compile `land` again to pick up the change.

And if I'm already in the air with a velocity of 12, well, I can redefine `bounce` as many times as I like.

I've already got my 12.

## What about the score?

At the end of part 1, Gavin had the points coming in one after the other, a bit like a pinball machine.

Here's my contribution to the gaming industry.

```lisp
(loop for x in '(10 20 10 30) sum x)
;; 70
```

It could do with some sound.

Now let's say one of my crates came from a file, and I've got this:

```lisp
'(10 20 "ten" 30)
```

When we get to `"ten"`, we've already counted 30 points. Let's pretend we've also played the two sounds. I can fix the file and start again, but I'm going to hear the first two sounds twice.

I'd like to tell the program that `"ten"` means 10 and let it get on with it.

<p class="interjection"><em>Well, write an <code>if</code>.</em></p>

I will. But first I'd like to decide who gets to write it. The little function that checks a number? The person who wrote the level loader? Me, sitting in front of Emacs with the file open?

Let's give all three a go.

## How many points is "ten"?

I'll start by giving my problem a name.

```lisp
(define-condition bad-points (error)
  ((value :initarg :value :reader bad-value))
  (:report (lambda (c stream)
             (format stream "How many points is ~s?" (bad-value c)))))
```

A `bad-points` is a kind of error. I keep the offending value in it so we can have a look at it later. The last two lines tell Lisp how to print it.

Now the little function that checks the points.

```lisp
(defun points (x)
  (if (typep x '(integer 0 *))
      x
      (restart-case (error 'bad-points :value x)
        (skip-crate () :report "Count this one as zero." 0)
        (try-again (n) (points n)))))

(defun score (crates)
  (loop for crate in crates sum (points crate)))
```

An integer between zero and as much as you've got is fine. Otherwise I signal the error and offer two ways out. Take zero for this crate, or give me something else and I'll check that too.

These are called [restarts](https://www.lispworks.com/documentation/HyperSpec/Body/m_rst_ca.htm).

Let's try it.

```text
* (score '(10 20 "ten" 30))

debugger invoked on a BAD-POINTS in thread ...
  How many points is "ten"?

restarts (invokable by number or by possibly-abbreviated name):
  0: [SKIP-CRATE] Count this one as zero.
  1: [TRY-AGAIN ] TRY-AGAIN
  2: [ABORT     ] Exit debugger, returning to top level.

(POINTS "ten")
   source: (ERROR 'BAD-POINTS :VALUE X)
0]
```

Have a look at the menu. I wrote two of the entries in it!

This time our restart takes an argument. Type this at the debugger prompt:

```text
0] (invoke-restart 'try-again 10)

70
*
```

I love this.

I didn't have to predict that somebody was going to write a number in English. When I wrote `points`, all I had to know was that somebody might be able to give me a better value.

Try the same call again and choose `SKIP-CRATE`. You get 60. We skipped one crate and still got the last 30 points.

## I'm not doing that 10,000 times

Neither am I.

```lisp
(defun fix-score (crates)
  (handler-bind
      ((bad-points
         (lambda (c)
           (when (equal (bad-value c) "ten")
             (invoke-restart 'try-again 10)))))
    (score crates)))

(fix-score '(10 20 "ten" 30))
;; 70
```

There's our `if`, well, a `when`.

Look at the order in which the functions call each other. `fix-score` calls `score`, `score` calls `points`, and `points` signals the condition.

Now the handler I wrote all the way up in `fix-score` runs. And it can still see the restart I put all the way down in `points`.

Let's get it wrong for a minute. Here's a very similar looking bit of code.

```lisp
(handler-case (score '(10 20 "ten" 30))
  (bad-points () (find-restart 'skip-crate)))
```

```text
NIL
```

Where's my restart?

With `handler-case`, by the time I'm in the clause for `bad-points`, I've already left the call to `score`. The little menu I put in `points` only existed while we were in that bit of code. It's gone, and so is the loop with its 30 points.

With [`handler-bind`](https://www.lispworks.com/documentation/HyperSpec/Body/m_hand_1.htm), I get to look around *before* that happens. When I invoke `try-again`, control transfers to the clause in `restart-case`. We do leave the code that signalled the error. We just don't have to go all the way back out of `score`.

What if the file says `"twelve"`?

My handler comes back without doing anything. Some other handler further out might know, or I'll get my prompt again. Returning 12 from the handler wouldn't fix it either. I have to actually pick a restart.

This is where I'd normally tell you how Andy Gavin fixed a running game in the debugger.

I have no idea if he did anything like this. We've been running Common Lisp on my Mac. The fact that the compiler for a game is written in Lisp doesn't give the game a Common Lisp debugger.

Remember the cat on the cube, though? With Trial, the game itself is written in Common Lisp.

So it gets the menu.

I still want that menu in a few CSV importers I've written.

## I've got one more bug

In part 1 we wrote a macro that added a call at the end of a loop. Let's do something considerably less ambitious.

Double the points.

```lisp
(defmacro twice (form)
  `(+ ,form ,form))

(twice 10)
;; 20
```

Works on my machine. Ship it.

```lisp
(defparameter *hits* 0)

(list (twice (incf *hits*)) *hits*)
```

```text
(3 2)
```

I've hit one crate, the game tells me I've hit two, and twice a number is odd.

That's quite a lot of bugs for two lines of Lisp.

```lisp
(macroexpand-1 '(twice (incf *hits*)))
```

The first value is:

```lisp
(+ (INCF *HITS*) (INCF *HITS*))
```

The first `incf` gives us 1, the second one gives us 2. Et voila, 3.

A function would have received the 1. My macro received the little list `(incf *hits*)`, and I very kindly put it in the program twice.

Let's give the result a name.

```lisp
(defmacro twice (form)
  (let ((v (gensym)))
    `(let ((,v ,form)) (+ ,v ,v))))

(setf *hits* 0)
(list (twice (incf *hits*)) *hits*)
;; (2 1)
```

There are two `let`s in there. The first runs when we expand the macro. `gensym` makes a fresh symbol for our variable. The second `let` is part of the program we give back. It runs when I hit the crate.

<p class="interjection"><em>Would you really write a macro for this?</em></p>

No.

```lisp
(defun double-points (x) (+ x x))
```

But now you know why I like `macroexpand-1`. And there's a nice little trap here if you're changing a running game. Redefine `twice` and the next expansion will use the new version. The old addition is still sitting in every function you compiled with the previous one.

Remember the first 15 we got with `land`? This time there's no `twice` left to call.

## So, is Lisp slow?

I was going to do the usual thing, write a little function in Lisp, write the same one in C, run them both and start a fight on the Internet.

I managed to get quite a difference with two copies of the same Lisp function.

Take two arrays of doubles, multiply the first number of one by the first number of the other, do the same for the second pair and so on. Add it all up. That's a dot product.

```text
[2 2 2]
[3 3 3]

2 × 3 + 2 × 3 + 2 × 3 = 18
```

Here's the entire benchmark. You can put it in `dot.lisp` and run `sbcl --script dot.lisp`. Start with the small one if you're short on memory. The two big arrays alone take about 800 MB between them.

```lisp
(defun generic-dot (a b)
  (declare (optimize (speed 3) (safety 1)))
  (let ((sum 0d0))
    (dotimes (i (length a) sum)
      (incf sum (* (aref a i) (aref b i))))))

(defun typed-dot (a b)
  (declare (optimize (speed 3) (safety 1))
           (type (simple-array double-float (*)) a b))
  (let ((sum 0d0))
    (dotimes (i (length a) sum)
      (incf sum (* (aref a i) (aref b i))))))

(defun bench (n)
  (let ((a (make-array n :element-type 'double-float :initial-element 2d0))
        (b (make-array n :element-type 'double-float :initial-element 3d0)))
    (dolist (f (list #'generic-dot #'typed-dot))
      (assert (= (* 6 n) (time (funcall f a b)))))))

(bench 1000000)
(bench 50000000)
(disassemble #'typed-dot)
```

`0d0` is a double, `aref` reads an element of an array, and the last argument to `dotimes` in `(i (length a) sum)` is what I want back when we're done.

I make the arrays before I start the clock, give the very same two arrays to both functions and check the answer each time. With 50 million pairs I should get 300 million.

I also gave both functions the same `speed` and `safety` settings. I don't want to switch off the checks in the second one and then tell you how clever the type declaration is.

Here's one run on my Mac. I've kept two lines of each report for the big arrays.

```text
generic-dot
  0.512 seconds of real time
  3,199,991,360 bytes consed

typed-dot
  0.033 seconds of real time
  0 bytes consed
```

That's about 15 times faster on that run. I wouldn't read too much into the exact ratio. I ran them in a fixed order, on a machine doing other things, and I haven't even tried to get you a confidence interval.

But I'd really like to know where I spent 3.2 GB.

<p class="interjection"><em>Well, you’ve got two big arrays.</em></p>

Yes. I've still got both of them in the second version.

And they were there before I called `time`.

## 64 bytes

Let's divide by the number of trips round the loop.

```text
3,199,991,360 / 50,000,000 = 63.9998272
```

Close enough. What about the small run?

```text
63,963,136 / 1,000,000 = 63.963136
```

I was expecting a bit of noise. I wasn't expecting to be able to guess the second number from the first one quite so well.

`Bytes consed` is the amount of storage allocated during the measurement. If I allocate something, throw it away and use the same space again after a garbage collection, I've still allocated twice. I didn't have 3.2 GB of little numbers sitting around at the end of the function.

Have a look at the first `aref`. What can it give me?

In my test, a double. As far as `generic-dot` knows, I could give it an array of integers, a vector of arbitrary Lisp objects, or two arrays with entirely different element types.

The doubles in my specialised array are packed next to each other. When I take one out and pass it to some code that expects a general Lisp value, I may have to put it in a little object that says what it is. That's boxing.

Two reads, one multiplication and one addition. At 16 bytes for a boxed double on this build, four boxes per trip would account for the 64 bytes. That's a useful guess. Dividing two numbers doesn't tell me which instructions did the allocating.

Let's have a look at what went away.

## I asked for assembly

The last line of the script calls `disassemble` on the function we just timed. Here's a bit of what [SBCL](https://www.sbcl.org/manual/) gave me on ARM64. I've removed the addresses and the machine code on the left.

```text
L0: ADD TMP, R0, NL0, LSL #2
    LDR D1, [TMP, #1]
    LDR NL1, [R1, #-7]
    CMP NL1, NL0
    BLS L4
    ADD TMP, R1, NL0, LSL #2
    LDR D2, [TMP, #1]
    FMUL D1, D1, D2
    FADD D0, D1, D0
    ADD NL0, NL0, #2
L1: CMP NL0, NL2
    BLT L0
```

`LDR` gets our numbers into `D1` and `D2`. `FMUL` multiplies them and `FADD` puts the new sum in `D0`.

Remember the two registers in part 1? Look at `D1`. It starts off with a number from the first array and ends up with the product. We're done with the first number, so we can have its register.

There are still checks in there. I used the length of `a` for the loop. Who told the compiler that `b` was at least as long?

Nobody.

Follow `BLS L4` in the full listing and you end up at `INVALID-VECTOR-INDEX-ERROR`.

<p class="interjection"><em>Just a minute. Why does it add 2 to the index?</em></p>

I thought I'd skipped half the array.

Look at the `LSL #2` in the address calculation. Shift left by two places, so multiply by four. Each time round the loop the index in that register goes up by two. How far does that move us in memory?

```text
2 × 4 = 8 bytes
```

One double. We're good.

If you're curious about those low bits, I got a bit carried away and [started writing a virtual machine](@/posts/photon-0.md).

## Zero bytes?

I should have stopped reading at `BLT L0`.

A few lines further down, after the loop, I found this:

```text
LDP TMP, LR, [THREAD, #112]  ; mixed-tlab.{free-pointer, end-addr}
ADD R0, TMP, #16
CMP R0, LR
```

And a little further:

```text
STR D0, [R0, #-7]
```

That's our sum. What's it doing in memory?

The loop has finished. The caller would like a Lisp value back. I can keep a double in `D0` for 50 million additions and still have to put it in a box once when I return it.

The code above looks at the free space in a little allocation area for the thread and tries to take 16 bytes.

<p class="interjection"><em>Didn’t <code>time</code> say 0?</em></p>

It did. Let's make it a bit harder to miss.

Keep the function and change the way we call it. Three elements this time, but call the function a million times.

```lisp
(let ((a (make-array 3 :element-type 'double-float :initial-element 2d0)))
  (time (dotimes (i 1000000) (typed-dot a a))))
```

```text
15,990,784 bytes consed
```

There you are.

Just under 16 bytes a call on this build. A single tiny allocation can go unnoticed in the accounting that `time` reports. A million of them are a bit more difficult to hide.

There's a useful difference between a box every time I add two numbers and a box every time I return the answer. If I'd only looked at the first two timings I'd have told you we'd got rid of the lot.

Anyway, I'm quite happy with 33 milliseconds. Let's go back to my crate.

## And Clojure?

I use Clojure too, and there's a very easy way to spoil the whole experiment in Clojure.

Open a fresh REPL. I ran this with Clojure 1.12.2.

```clojure
(defonce state (atom {:score 0}))

(defn score! []
  (swap! state update :score + 10))

(def old score!)
(def live #'score!)

(score!)
(score!)
;; {:score 20}
```

Now each crate is worth 100.

```clojure
(defn score! []
  (swap! state update :score + 100))

(score!) ; {:score 120}
(old)    ; {:score 130}
(live)   ; {:score 230}
```

120, 130, 230.

The 120 is the one I wanted. I've changed the rules and kept my 20 points.

The 130 is a bit more fun. The old function can still see the current score. When I kept a reference to the function I didn't get a private copy of the world it lives in.

And the 230? `#'score!` gave me [the Var](https://clojure.org/reference/vars). When I call it, I get the function it holds now.

Go back up to the Common Lisp example.

I used `#'bounce` to keep the **old** function.

Here I used `#'score!` to get the **new** one.

I love Lisp.

## Where did my score go?

Try evaluating the whole Clojure file again, starting with the line that creates the atom. Well, maybe leave out the calls to `score!` unless you'd like a few more points.

There's a reason I wrote `defonce`. If I'd written this instead (don't run it yet):

```clojure
(def state (atom {:score 0}))
```

I'd have a perfectly good new atom with a score of zero. I can keep the JVM running all afternoon and still manage to send myself back to the title screen.

And `defonce` has a little surprise of its own. Say I change my mind and give the player three lives.

```clojure
(defonce state (atom {:score 0 :lives 3}))
```

Try it while you've still got your game running. Look at `@state`.

No lives.

Well, I did ask it to do it once.

```clojure
(swap! state assoc :lives 3)
```

There we go. The new definition takes care of the next game. That last line takes care of the one I'm playing.

I've done exactly the same thing with databases, only we call it a migration and there's usually a meeting.

## One last thing

If you want to have a little fun with the compiler on this side too, try this:

```clojure
(set! *warn-on-reflection* true)

(defn slow-length [s] (.length s))
(defn fast-length [^String s] (.length s))

(mapv #(% "crate") [slow-length fast-length])
;; [5 5]
```

The first definition gave me a reflection warning. Clojure couldn't work out which Java method to call from what I'd told it about `s`. Give it the hint `^String` and it can resolve the call when it compiles the function.

Same answer. A different way of getting there. I'll leave the stopwatch alone this time.

If you only try one thing from this article, go back to `play`. Start the loop, wait for the debugger and change `message`.

Then, before you continue, call `(message)` yourself.

You can try the new code, decide you don't like it, change it again and try it as many times as you want.

And when you're happy with it, choose `CONTINUE`.

It's still tick 5.

Until next time!
