+++
title = "The Lisp that ran Crash Bandicoot, part 2"
date = 2026-06-08
description = "Changing a program while it runs, in your terminal"
+++

In [part 1](@/posts/lisp-crash-bandicoot-1.md), I wanted to change the height of a jump and stay next to my crate.

I've got Emacs. I've got Lisp.

I'm missing a PlayStation development kit.

Well, let's see how far we can go with a loop that says hello.

I ran everything on my Mac, an M3 Ultra, with SBCL 2.6.9 and Clojure 1.11.1.

## Let's go

SBCL is a free Common Lisp with a very good compiler. On a Mac it's `brew install sbcl`, on Debian it's `apt install sbcl`. Then type `sbcl` and you get a prompt:

```text
$ sbcl
This is SBCL 2.6.9, an implementation of ANSI Common Lisp.
*
```

You can type your code here, but nobody really works like that. You connect your editor to the process, with SLIME or Sly in Emacs for instance. You put your cursor on a function, you press a key, and it's sent to the running Lisp. That's our listener.

First, a small thing. Here's a price with its tax:

```lisp
(defun vat (amount) (* amount 0.20))
(defun price-with-vat (amount) (+ amount (vat amount)))

(price-with-vat 100)   ; => 120.0

;; I only change vat
(defun vat (amount) (* amount 0.055))

(price-with-vat 100)   ; => 105.5
```

I didn't touch `price-with-vat`, but it uses the new `vat`. It's called late binding: the call goes through the name of the function, and not through a fixed address. So when you give a new definition to the name, everybody gets it.

It looks like nothing, but the rest of this article relies on it.

## While it's running

Let's start a loop in a thread, and change the function it calls.

```lisp
(defun message () "hello")

(defparameter *running* t)
(sb-thread:make-thread
  (lambda ()
    (loop for i from 1 while *running* do
      (format t "  [tick ~a] the loop says: ~a~%" i (message))
      (force-output)
      (sleep 0.3))))

(sleep 1.0)
(defun message () "GOODBYE (redefined while running)")
```

And here's what we get:

```text
  [tick 1] the loop says: hello
  [tick 2] the loop says: hello
  [tick 3] the loop says: hello
  [tick 4] the loop says: hello
  [tick 5] the loop says: GOODBYE (redefined while running)
  [tick 6] the loop says: GOODBYE (redefined while running)
```

It says goodbye. Great.

Have a look at the number on the left though.

It's 5.

If I'd stopped the loop, changed the function and started the loop again, it would say goodbye too. But it would be tick 1.

That's my crate.

## When it crashes

Remember Andy Gavin and his magic incantation? The game crashes, he types something, and it comes back.

Common Lisp has something in the same spirit, and it's my favorite part.

In most languages, when there's an error, an exception goes up until someone catches it. And on its way up, it destroys everything. If you'd like to go on from where it failed, it's too late.

In Common Lisp, the handler runs *before* the stack is destroyed. The place where it failed is still there, waiting for you to decide. And the code down there can offer you some ways to go on, called *restarts*.

Here's a list of numbers. Well, almost.

```lisp
(defun root (value)
  (restart-case
      (if (numberp value)
          (sqrt value)
          (error "not a number: ~s" value))
    (use-zero ()
      :report "Carry on with 0 instead."
      0)))

(defparameter *batch* (list 4 9 "oops" 16 25))

(handler-bind
    ((error (lambda (c)
              (format t "  ! caught (~a), invoking the restart~%" c)
              (invoke-restart 'use-zero))))
  (mapcar #'root *batch*))
```

`root` says "if it fails, I can use 0 instead". And the handler, at the top, says "ok, do that".

```text
  ! caught (not a number: "oops"), invoking the restart
(2.0 3.0 0 4.0 5.0)
```

*And what if there's no handler?*

Then SBCL asks you. Let's use a variable that doesn't exist:

```lisp
(defun circle-area (r) (* my-pi r r))
(circle-area 10)
```

```text
debugger invoked on a UNBOUND-VARIABLE in thread ...:
  The variable MY-PI is unbound.

restarts (invokable by number or by possibly-abbreviated name):
  0: [CONTINUE   ] Retry using MY-PI.
  1: [USE-VALUE  ] Use specified value.
  2: [STORE-VALUE] Set specified value and use it.
```

The program is not dead, it's waiting. You can give it a value, or go define `my-pi` in your editor, come back, choose `0`, and it goes on like nothing happened.

On the BEAM, we'd let it crash and a supervisor would restart it. Here, you fix it and it continues. I like both.

## Write your own keyword

In part 1, I said that if there's a word missing in Lisp, you write it. Let's do this. In Ruby and Elixir we have `unless`. Common Lisp has it too, but let's pretend it doesn't:

```lisp
(defmacro unless-true (condition &body body)
  `(if (not ,condition)
       (progn ,@body)))
```

What does it do? We can ask:

```lisp
(macroexpand-1 '(unless-true (zerop x) (print 'non-zero)))
```

```text
(IF (NOT (ZEROP X))
    (PROGN (PRINT 'NON-ZERO)))
```

So `unless-true` doesn't exist when the program runs. It's been replaced by an `if` before the compilation. If you've already written a macro in Elixir with `quote` and `unquote`, you should feel at home.

## So, is it slow?

Let's take two big arrays, 50 million doubles each. We multiply them two by two and sum it all.

```lisp
(defun slow-dot (a b n)
  (declare (optimize (speed 3)))
  (let ((s 0d0))
    (dotimes (i n s) (incf s (* (aref a i) (aref b i))))))
```

I ask for speed, but I don't say what's in `a` and `b`. And SBCL is not happy about it:

```text
; note: unable to
;   avoid runtime dispatch on array element type
; because:
;   Upgraded element type of array is not known at compile time.
```

I love that. It's like a colleague looking over your shoulder: "I don't know what's in there, so I have to check each time".

Ok, let's tell it.

```lisp
(defun fast-dot (a b n)
  (declare (type (simple-array double-float (*)) a b)
           (type fixnum n)
           (optimize (speed 3) (safety 0)))
  (let ((s 0d0))
    (declare (type double-float s))
    (dotimes (i n s) (incf s (* (aref a i) (aref b i))))))
```

And now, `time`:

```text
;; slow-dot
  0.472 seconds of real time
  3,199,991,792 bytes consed

;; fast-dot
  0.032 seconds of real time
  0 bytes consed
```

About 15 times faster. I was quite happy with that until I saw the other number.

3,199,991,792 bytes.

*Well, you've got two big arrays.*

Yes, and I've still got both of them in the second version. It says 0.

Let's divide the first number by 50 million. That's almost exactly 64 bytes per iteration.

What do we do 50 million times? We read two doubles, multiply them and add the result to the sum. That's four numbers. At 16 bytes for a boxed double on this machine, four boxes would account for our 64 bytes.

That's a lot of work to throw away on the next iteration. With the types, SBCL can keep the intermediate results in registers.

We can check it with `disassemble`, which shows the machine code of any function. Here's the interesting part for the norm of a vector, `(sqrt (+ (* x x) (* y y)))`, with the types:

```text
FMUL D0, D0, D0
FMUL D1, D1, D1
FADD D0, D0, D1
FSQRT D0, D0
```

Two multiplications, one addition, one square root. It's hard to do less than that.

So no, Lisp isn't slow. It's dynamic by default, and when you need speed, you give the types. But only where you need it, you don't have to do it everywhere. And be careful with `(safety 0)`, it removes the checks. If you lied about the types, you're on your own.

## And Clojure?

Clojure is a Lisp too, but on the JVM. Everything we did at the beginning works the same way. It even has a nice twist, look at the data:

```clojure
(def state (atom {:score 0}))
(defn score! [] (swap! state update :score + 10))
(score!) (score!)     ; => {:score 20}

;; new rules
(defn score! [] (swap! state update :score + 100))
(score!)              ; => {:score 120}
```

120, not 100. I changed the code, but the state is still there.

Now replace the score with a web server. It has a cache, some connections to the database, and people using it. You find a bug in a handler. You fix it from your editor, and the next request gets the new code. The cache and the connections didn't move.

For the types, it's the same story. If Clojure doesn't know what `s` is, it has to look for the method at runtime:

```clojure
(set! *warn-on-reflection* true)

(defn slow-length [s] (.length s))
;; Reflection warning ... reference to field length can't be resolved.

(defn fast-length [^String s] (.length s))
```

For 20 million calls:

```text
slow-length  "Elapsed time: 22176.838292 msecs"
fast-length  "Elapsed time: 9.562958 msecs"
```

Yes, 22 seconds against 10 milliseconds. Don't expect that in real life, this loop does nothing else. But it's worth turning the warning on.

## Wrap up

What I like in all this is not really the parentheses. It's that you're never far from your program. You write a small piece, you run it, you look at what comes out, you fix it. And if it takes one second instead of two minutes, you try a lot more things.

I have some of that with `iex` every day, and I miss it when I work with something else.

So go install SBCL, start the loop, and change `message` while it's running. It's five minutes, and it's quite a feeling.

Until next time!
