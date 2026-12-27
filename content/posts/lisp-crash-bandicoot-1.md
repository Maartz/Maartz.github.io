+++
title = "The Lisp that ran Crash Bandicoot, part 1"
date = 2026-06-08
description = "How a game studio wrote its own Lisp, twice"
+++

How high should Crash bounce when he jumps on a crate?

I have absolutely no idea.

Give me a controller though, and I can tell you if it feels right.

*Well, change the number and try again.*

Fair enough. Where's the crate?

## Somewhere in the middle of the level

Let's say I've got the game running on my PlayStation development kit, and I'm standing right next to the crate.

I change the number, build the game, send it to the kit and there I am.

On the title screen.

So I play the level again, get to the crate, jump on it and... a bit too high.

I'd quite like to stay next to my crate.

That's how I ended up reading about a Lisp that Naughty Dog wrote for Crash Bandicoot. And then another one they wrote for Jak and Daxter.

## Andy Gavin

Andy Gavin founded Naughty Dog with his childhood friend Jason Rubin. They had been making games together since they were teenagers. But Gavin also went through the Artificial Intelligence Lab at MIT, and over there, Lisp was the native language.

So when he had to program hundreds of objects, each one with its states, its animations and its collisions, he didn't go for a pile of `switch` in C. He wrote a language for it.

It's called GOOL, for *Game Oriented Object Lisp*.

*Just a minute... why Lisp?*

Here's an addition in Lisp, `(+ 1 2)`. It's a list. The first thing in it is the name of the function, and the other two are its arguments.

Now, if I give you this list, can you replace the `+` with a `*`?

Of course you can. You've just changed the program. And if you write a bit of Lisp to do that for you before the expression is evaluated, you're well on your way to writing a macro.

## GOOL

In [an article from 1996](https://all-things-andy-gavin.com/2011/03/12/making-crash-bandicoot-gool-part-9/), Gavin explains that the code of an object, which the industry "euphemistically calls AI", only runs a couple of times per frame. It decides what the enemy does, starts an animation, checks a collision, and that's it. It doesn't need to be the fastest code in the world. It needs to be easy to write and easy to change.

Here's what it could look like. It's not the real code, I made it up to give you the idea:

```lisp
(defobject crash
  (state standing
    (every-frame
      (when (button-pressed? :cross)
        (go-to jumping))))

  (state jumping
    (on-enter
      (play-animation 'jump)
      (push-up 12.0))
    (every-frame
      (when (touching-ground?)
        (go-to standing)))
    (on-collision enemy
      (if (falling?)
          (progn (squash enemy)
                 (bounce 8.0))
          (go-to hurt)))))
```

You can almost read it out loud. Now, the same thing in C:

```c
typedef enum { CRASH_STANDING, CRASH_JUMPING, CRASH_HURT } state_t;

typedef struct {
    state_t state;
    float   vy;
    /* ... dozens of other fields ... */
} crash_t;

void crash_update(crash_t *c, input_t *in) {
    switch (c->state) {
    case CRASH_STANDING:
        if (in->cross) { c->state = CRASH_JUMPING; c->vy = 12.0f; play_anim(JUMP); }
        break;
    case CRASH_JUMPING:
        if (touching_ground(c)) c->state = CRASH_STANDING;
        /* collisions are somewhere else, good luck */
        break;
    /* ... */
    }
}
```

It's not horrible. But if you want to add a state, you have to touch the enum, the `switch`, and the function that handles the collisions. And if `switch` is not enough for you, too bad, that's all you get. In Lisp, if there's a word missing, you write it.

According to Gavin, you could "prototype a new creature or object in as little as 10 minutes". Not bad.

## GOAL

Then came the PlayStation 2, and Gavin went all in. The new language is called GOAL, for *Game Oriented Assembly Lisp*.

GOOL was mostly interpreted. GOAL is fully compiled, straight to the machine code of the PS2. And they didn't use it for a corner of the game. In their [postmortem](https://www.gamedeveloper.com/design/postmortem-naughty-dog-s-i-jak-and-daxter-the-precursor-legacy-i-), they say that "practically all of the run-time code" is written in GOAL. That's half a million lines.

And what did he use to write the compiler? Lisp, of course. Allegro Common Lisp, to be precise. So they had a Lisp that builds a Lisp that builds a PS2 game.

## The listener

Remember the crate?

By the time Naughty Dog was working on Jak and Daxter, you could sit at your PC with Emacs open and the game running on the development kit. Change a function, press a key, and the compiler would send that function over to the game.

*And where am I when it's done?*

Right where you were.

They called it the *listener*. Someone who worked there [compared it on Hacker News](https://news.ycombinator.com/item?id=13385687) to the devtools of your browser, but plugged into a game: you can inspect things, change variables, and even replace functions.

Here's a made-up example. Let's play with the height of a jump:

```lisp
g  > (lt)                      ; connect to the running game
[Listener] Connected.
gc > (jump-height)             ; what's the value?
12.0
gc > (set! (jump-height) 15.0) ; change it, the game goes on
15.0
gc > (ml "character.gc")       ; compile and reload a whole file
```

I like the line with `12.0`. I can ask the game what number it's using, change it to 15, try a jump and put it back to 12 if I don't like it.

I haven't even saved a file yet.

## Macros, for real

The same person gives another example that I really like, from their work on the particles. To be fast, their parameters had to be in a very precise order in memory. You could ask everyone to remember that order... or you could write a macro.

```lisp
(defparticle spark
  (:lifetime 0.8)
  (:color    #xffaa00)
  (:speed    4.2))
```

You give the parameters in any order. The macro sorts them when the code is compiled, and fills in the missing ones. When the game runs, there's nothing left to check, it just reads the memory in a straight line.

They also make a good point: a lot of this doesn't come from Lisp itself. It comes from having your own compiler. If you own it, you can add whatever you want. Lisp just makes it much easier to get there.

## But

In the same postmortem, "GOAL rules!" is in the list of what went right. And "GOAL sucks!" is in the list of what went wrong.

First, one person wrote it, someone "who could easily be one of the top ten Lisp programmers in the world". He called his techniques "revolutionary". The others called them "code encryption", because he was the only one who could read them. So every bug and every new feature had to go through him.

Then, they were on their own. No libraries, no debugger, no profiler. And good luck hiring someone who knows a language that only exists in your office.

The magic had a price too. Each time you replaced a function, the old one stayed in the memory of the PC. After a while, the garbage collector had to clean all this up, and the compiler could freeze for 15 minutes. Time for a coffee.

My favorite one is about the crashes. Starting the game could take 10 to 20 minutes. When it crashed, Andy Gavin would look at the message, type "some magic incantation", and the game came back instantly. Everybody else had to reboot and wait.

In the end, they stopped using GOAL, and it wasn't because of the language. Sony had bought the studio and wanted its teams to share their code. [Nobody else there could have used it.](https://web.archive.org/web/20070720142546/http://lists.midnightryder.com/pipermail/sweng-gamedev-midnightryder.com/2005-August/003789.html)

## It's still alive

Since 2020, a project called [OpenGOAL](https://github.com/open-goal/jak-project) brings these games to the PC. They take the machine code of the PS2, turn it back into GOAL that you can read, and compile it again for our machines with their own compiler. There's no emulator involved. You just need your own copy of the game.

And they've rebuilt the listener. They didn't have to, the game would run without it. But they did, so you can clone the repository, start the game, and change it while you play. How cool is that?

## Wrap up

I do Elixir all day long, and that's probably why this story speaks to me. On the BEAM too, you can open a shell on a running system, look around, and replace a module without stopping anything. Different world, same idea.

I had a go at it too, [on a Game Boy](@/posts/potion/index.md). My game is a bit less ambitious. It's a square.

In [part 2](@/posts/lisp-crash-bandicoot-2.md), we'll do it ourselves, with Common Lisp and Clojure. And we'll check if Lisp is as slow as people say.

Until next time!
