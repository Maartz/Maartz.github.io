+++
title = "The Lisp that ran Crash Bandicoot, part 1"
date = 2026-06-08
description = "How a game studio wrote its own Lisp, twice"
+++

Did you know that Crash Bandicoot was written in Lisp?

Not all of it, but everything that moves: Crash, his enemies, the crates. In 1994, everyone in the industry did C or assembly, and a small studio called Naughty Dog came up with its own Lisp. Then they did it again for Jak and Daxter, only much bigger.

I love this story, because it's not really about games. It's about how long you wait between an idea and the moment you see it run. And you can get the same thing in your terminal today, but that's for [part 2](@/posts/lisp-crash-bandicoot-2.md).

## The gist

The first PlayStation has a processor running at a little over 33 MHz and 2 MB of memory. To get something smooth out of it, you write the logic in C and the critical loops in assembly.

And here's how you work. You edit the code, you build everything, you send it to the development station, you start the game from the title screen and you play until you reach the thing you wanted to test. It's not quite right? Start again.

The thing is, a platform game is all about feelings. How high should Crash bounce on a crate? How fast should the camera follow him? You can't find that on paper, you have to try with a controller in your hands. And each try costs you a few minutes.

So the one who can try ten times more often makes the better game.

## Andy Gavin

Andy Gavin founded Naughty Dog with his childhood friend Jason Rubin. They had been making games together since they were teenagers. But Gavin also went through the Artificial Intelligence Lab at MIT, and over there, Lisp was the native language.

So when he had to program hundreds of objects, each one with its states, its animations and its collisions, he didn't go for a pile of `switch` in C. He wrote a language for it.

It's called GOOL, for *Game Oriented Object Lisp*.

*Just a minute... why Lisp?*

In Lisp, everything is a list between parentheses. `(+ 1 2)` means "apply `+` to 1 and 2". It looks weird at first, but it means that code has the same shape as data. So a program can take some code, change it, and give it back. That's what a macro is, and that's how you add your own words to the language.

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

So far, we have a nice language and a good compiler. That's great, but it's not why I'm writing this.

The game runs on the development station. The compiler runs on your PC, inside Emacs. And the two are connected. You change a function, you press a key, and this function, only this one, is compiled and sent into the memory of the running game. The game doesn't stop. It doesn't even blink.

You want Crash to jump higher? You change the number, and he jumps higher. Now, while he's still running on the screen.

They called it the *listener*. Someone who worked there [compared it on Hacker News](https://news.ycombinator.com/item?id=13385687) to the devtools of your browser, but plugged into a game: you can inspect things, change variables, and even replace functions.

It looks something like this:

```lisp
g  > (lt)                      ; connect to the running game
[Listener] Connected.
gc > (jump-height)             ; what's the value?
12.0
gc > (set! (jump-height) 15.0) ; change it, the game goes on
15.0
gc > (ml "character.gc")       ; compile and reload a whole file
```

There's a name for this way of working: REPL-driven development. You don't write code for a program that will run later. You're inside the program, and it's already running.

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

I like it so much that I made my own, for the Game Boy. It's called [Potion](https://github.com/Maartz/atomboy/blob/master/docs/potion.md). You write your game in Elixir, and you get a real 32 KB cartridge. And yes, you can change the code while you play: save the file, and the ball stays where it was, the score too, and your change is there on the next frame.

In [part 2](@/posts/lisp-crash-bandicoot-2.md), we'll do it ourselves, with Common Lisp and Clojure. And we'll check if Lisp is as slow as people say.

Until next time!
