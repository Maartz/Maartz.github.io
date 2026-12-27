+++
title = "The Lisp that ran Crash Bandicoot, part 1"
date = 2026-06-08
description = "A crate, two Lisps, and a rather expensive way to change a number"
+++

How high should Crash bounce when he jumps on a crate?

I have absolutely no idea.

Give me a controller though, and I can tell you if it feels right.

<p class="interjection"><em>Well, change the number and try again.</em></p>

Fair enough. Where's the crate?

## Somewhere in the middle of the level

Let's say I've got the game running on my PlayStation development kit, and I'm standing right next to the crate.

I change the number, build the game, send it to the kit and there I am.

On the title screen.

So I play the level again, get to the crate, jump on it and... a bit too high.

I'd quite like to stay next to my crate.

I made up this little story to explain why I like the way Naughty Dog worked. Then I went back to Andy Gavin's blog to see what he had to say about the crates.

Turns out I was a bit early.

For a good part of the development of Crash Bandicoot, there wasn't a single one.

## What do you put in an empty level?

In 1994, Andy Gavin and Jason Rubin were driving from Boston to Los Angeles. They'd been making games together for years and they had [three days to discuss the next one](https://all-things-andy-gavin.com/2011/02/02/making-crash-bandicoot-part-1/).

Take a platform game. Put the camera behind the character. Now you can run into the screen.

I quite like the idea until I have to land on something.

In a side scroller I can see the gap between my feet and the platform, and how far I have to go to reach it. Put the platform behind my character and all of a sudden the little guy I'm supposed to help is in the way.

And once you've sorted that out, you've got to draw the whole thing.

Here's [Sony's spec sheet for the PlayStation](https://www.appelsiini.net/keitai-l/ps/PS1_press_release.pdf#page=2). The processor runs at 33.8688 MHz and you've got 2 MB of main memory.

I had to do the division.

```text
33,868,800 / 30 = 1,128,960
```

If I'd like to draw 30 frames a second, I've got a bit over a million CPU cycles between two frames. Try 60 and I've got 564,480.

<p class="interjection"><em>How many enemies is that?</em></p>

Well, I can't tell you. I haven't told you how much work it takes to draw an enemy. Or how much of the frame I've already spent on the scenery. And the CPU has a bit of help with the graphics, so counting its cycles won't tell me how many polygons I can put on screen either.

What I can tell you is what happened to the people who actually made the game.

By January 1996 they had some very nice scenery, a very nice looking bandicoot and, in places, very little for him to do. They'd already spent a good deal of their polygon budget. Adding a lot more creatures was going to be a bit difficult.

So one Saturday, on the way to work, they came up with the crate.

A box. Six faces. You can draw quite a few of those.

Rubin made the models, the textures and an explosion. Gavin wrote the code. [About six hours later](https://all-things-andy-gavin.com/2011/02/06/making-crash-bandicoot-part-5/) they had crates you could bounce on, crates that blew up, switches, crates you couldn't see yet, and they could stack the things on top of each other.

Six hours.

I've spent more time choosing a name for a project.

## Take the bottom one away

Let's put a perfectly ordinary crate on top of another one.

I break the bottom one.

<p class="interjection"><em>Well, the other one falls.</em></p>

Yes. Who told it?

We could go through all the crates on each frame and check what's underneath. We could also remember which one is sitting on which, and tell the one on top when we break the bottom one.

Let's try the second one. Now put three crates on top of each other and break the one in the middle.

The one on top falls. The one at the bottom is still there. When the top one lands, we'd better remember who its new neighbour is. Otherwise, when I break the last one at the bottom, I've got a flying crate.

And I'd quite like to know what happens if the one in the middle is a TNT crate.

I have no idea how Gavin implemented that particular bit. But I love what they've done here. We've barely changed what it costs to draw a box and I've already got enough questions to keep me busy for the afternoon.

Luckily, by the time they came up with the crates, Gavin had written a language for this kind of thing.

## Andy Gavin

I'd like to introduce you to [the guy who wrote quite a bit of the C code for Crash](https://www.gamedeveloper.com/author/andy-gavin).

He also worked on computer vision at the Artificial Intelligence Lab at MIT, and wrote quite a bit of Lisp.

I mention the C because when I first read that Crash was written in Lisp, I went looking for the bit of Lisp that drew the polygons.

Wrong end of the game.

In 1996 Gavin wrote [a very good article about GOOL](https://all-things-andy-gavin.com/2011/03/12/making-crash-bandicoot-gool-part-9/), for *Game Oriented Object Lisp*. He published it again on his blog in 2011. If you only open one link in this article, make it this one.

He makes a distinction that I find quite useful. How many vertices do you have to transform to draw a creature? Now how many times do you have to decide whether the guy who owns all these vertices would like to turn around?

You can spend a lot of time optimising the first one and see the difference on screen.

For the second one, I'd like to be able to change my mind a lot.

## Let's turn around

There's an example in Gavin's article that's a lot more interesting than the usual Fibonacci in Lisp.

An object has to turn around, grow a bit, move towards another object and play an animation. When it bumps into something, it changes state.

This is my version of the problem. Let's leave the animation alone for a minute and write a bit of C. I'll use degrees, whole percentages and a single axis to keep it small.

```c
typedef struct {
    int angle, scale, x;
} Thing;

int approach(int from, int to, int step) {
    if (from < to) return to - from < step ? to : from + step;
    return from - to < step ? to : from - step;
}

void tick(Thing *t, int target) {
    t->angle = approach(t->angle, 180, 10);
    t->scale = approach(t->scale, 150, 10);
    t->x     = approach(t->x, target, 1);
}
```

Start at 0 degrees, 100% and position 0. Put the other guy at 12 and ask him to stay there for a bit.

| Frame | Angle | Scale | Position |
|---:|---:|---:|---:|
| 0 | 0° | 100% | 0 |
| 5 | 50° | 150% | 5 |
| 12 | 120° | 150% | 12 |
| 18 | 180° | 150% | 12 |

It works. I haven't had to write a compiler yet.

Now let's say the animation has three frames. Play the first one twice, the second one once, then the third one until we hit something.

```c
void animate(void) {
    show(0);
    wait_frames(2);
    show(1);
    wait_frames(1);
    show(2);
    while (!colliding()) wait_frames(1);
    change_state(COLLIDED);
}
```

<p class="interjection"><em>What’s in <code>wait_frames</code>?</em></p>

Ah.

If I sit here waiting, who's going to call `tick`?

And if I return to the game loop, next time it calls `animate` I'll be back at `show(0)`.

Well, let's put one more number in the object.

```c
void animate_one_frame(Actor *a) {
    switch (a->pc) {
    case 0: show(0); a->pc = 1; break;
    case 1:          a->pc = 2; break;
    case 2: show(1); a->pc = 3; break;
    case 3: show(2); a->pc = 4; break;
    case 4:
        if (colliding()) change_state(COLLIDED);
        break;
    }
}
```

This is a sketch. I'm assuming `show` selects an image that stays there until I pick another one, and that we check for a collision starting on the tick after we select image 2.

Have a look at `case 1`. I've written a whole case to do absolutely nothing.

And I've managed to introduce a second set of numbers. Image 1 is in case 2, image 2 is in case 3. If I want to hold the first image for another frame, I'm going to regret the way I've numbered these things.

I'd probably put the durations in a table. That'll work nicely until someone wants to wait for the player to get close, play the last three frames backwards and then pick up where we left off.

I quite liked my first function. All I wanted was to be able to leave it for a while.

## Where was I?

`pc` is short for program counter. Each of my little guys has one, even though they're all running the same code.

If one of them is on the first image and another one is waiting for a collision, I need two numbers. I still only need one copy of the function.

Now have a look at the two kinds of blocks in Gavin's example.

- A `:trans` block gets run every frame. That's a nice place for the three little calculations in `tick`.
- A `:code` block remembers where it was. It runs until it gives the frame back, and it can carry on next time.

And you can have several blocks in a state. In his example there are three `:trans` blocks, one each for the rotation, the scale and the position, alongside the animation.

Go back to frame 5 in our table. The object has finished growing. It's still turning, still moving and the animation is doing whatever it was doing.

<p class="interjection"><em>So there’s a thread for each of these things? On a PlayStation?</em></p>

Gavin does call them threads. Try to forget about `pthread_create` for a minute. Look at how little I needed to remember to let my animation have a turn on each frame.

It gets a bit more interesting if I write this:

```lisp
(dotimes (i 3)
  (show i)
  (wait-one-frame))
```

That's my own little bit of Lisp. Now I need to remember `i` too. And if `wait-one-frame` is in a function I called from the loop, I'd quite like to remember how to get back to the loop.

GOOL gave an object its own little stack. A local could live there from one frame to the next. You could also send an event to an object, with arguments, and the object could change how it handled that event as it went along.

There's my crate again. I can tell it that the thing underneath it has gone away. A crate that's already falling might have very little to say about that.

I write Elixir, so naturally I read the word *event* and started seeing processes everywhere.

Then I got to the bit where the sender can get an answer back from the event handler. I'd better put my mailbox away for now.

## Was it compiled or interpreted?

Yes.

Read the introduction Gavin added in 2011 and he'll tell you most of GOOL was interpreted. Scroll down to the article he wrote in 1996 and he'll tell you he wrote a compiler.

I had to go back up and read that twice.

When I compile an Elixir module I get a `.beam` file. My Mac has absolutely no idea what to do with the instructions in it on its own. I still call it a compiler.

There are two questions here. What does the compiler produce? And who executes it?

Gavin ran his GOOL compiler inside Allegro Common Lisp, on a Silicon Graphics workstation running IRIX. He could use the lists, hash tables, macros and garbage collector of Common Lisp to build the thing. The PlayStation didn't have to run his copy of Allegro to make a crate fall.

And by Crash 2, some of the work, basic expressions for instance, went straight to machine code.

There was another bit I nearly skipped. GOOL code could be relocated and linked as the game ran.

<p class="interjection"><em>Why bother?</em></p>

Because I've got 2 MB and the chap who lives at the other end of the island is going to have to wait his turn.

Say I load a bit of code at one address, throw it away and load it again somewhere else. Any absolute address in there that pointed into the old copy is now a very good way of finding out what I loaded in its place.

Relocation lets the loader fix up references for the address it actually got. Linking lets it connect a reference to a name with the thing that provides it. You can arrange for the code for a creature to be around when the creature is around.

I'd gone looking for a nice way to write a loop and here we are talking about a linker.

## What's left for the compiler to do?

In the 1996 article Gavin counts 56 primitives and 420 macros.

420.

Let's write one. Here's some perfectly ordinary Common Lisp I might write for a little crate simulator.

```lisp
(defmacro for-frames ((index count) &body body)
  `(dotimes (,index ,count)
     ,@body
     (give-back-frame)))
```

What have I bought myself with that?

```lisp
(macroexpand-1
  '(for-frames (i 3)
     (show i)))
```

The first value, tidied up a bit, is:

```lisp
(DOTIMES (I 3)
  (SHOW I)
  (GIVE-BACK-FRAME))
```

It's quite nice. I can even change the macro to put a bit of profiling around each step of the animation.

Now try to run it.

I've still got to write `give-back-frame`.

And there's a fairly large bit of work hiding in that little function. Somewhere I've got to save the state of the computation and arrange to come back. I can do it by hand, like we did with the `switch`. I can transform the whole loop. I can get some help from a runtime that already knows how to suspend something.

Simply being able to write a macro hasn't made my stack come back.

Which brings us to the other Lisp.

## GOAL

For Jak and Daxter on the PlayStation 2, Gavin started again. In the team's postmortem, GOAL stands for *Game Object Assembly Lisp*. This time the compiler generated native code and the team wrote roughly half a million lines of runtime code in GOAL.

I could happily spend the rest of the article on [Stephen White's postmortem from 2002](https://www.gamedeveloper.com/design/postmortem-naughty-dog-s-i-jak-and-daxter-the-precursor-legacy-i-).

He gives an example of a creature playing an animation. It's almost exactly the little loop above. The interesting line is the one where it gives up the processor. GOAL knows which locals have to survive that point. The next time the creature gets to run, the counter is still there.

That's cooperative multitasking. I decide where to give somebody else a turn. Forget to do it in a loop that never finishes and, well, the others are going to have a long wait.

On the BEAM I'm quite happy to write a recursive function without deciding when the process next to mine gets to run. The scheduler has opinions about that too.

There's another thing I like in White's article. They could drop down to assembly in the middle of a function and still have the compiler help with the registers.

<p class="interjection"><em>Help with what?</em></p>

Let's say I've got two registers left and I'd like to do this:

```text
left  = x * x
right = y * y
sum   = left + right
```

Three names. Two registers. Are we going to have to put something in memory?

Suppose `x` and `y` are already in the two registers and we're done with them after the multiplications. Here's one way of doing it, in my own very portable assembly language.

```text
mul r0, r0, r0
mul r1, r1, r1
add r0, r0, r1
```

After the first line, `r0` is `left`. After the last one it's `sum`. If I need `left` again just after the addition, I've got a bug.

The compiler can work out which values have to be alive at the same time. Give each value a dot, draw a line between two dots if they need different registers, then try to colour the dots with as few colours as possible. Each colour is a register. That's the colouring White is talking about.

I can see the appeal of writing the few instructions I care about and letting somebody else remember that I still need `left` four lines down.

I also like the fact that the guy who wrote the postmortem put the same language in the list of things that went right and the list of things that went wrong.

We'll get to that.

## The listener

Remember the crate?

I wanted to change a number and try the jump again. I could put the number in a file, check if the file changed and read it again. I could even put a slider on the screen.

Now I want the height of the bounce to depend on how long I've held the button down.

I'm going to need a rather clever slider.

With GOAL you could sit at a prompt, ask the running game for a value, change it, or compile some code and send it over while the game was running.

That last one is what got me.

Let's say this is the function the game calls when my feet hit the crate. I'll use Common Lisp here so we can actually try it in [part 2](@/posts/lisp-crash-bandicoot-2.md).

```lisp
(defun bounce (held)
  (declare (ignore held))
  12)
```

I'm standing next to the crate. I jump a few times. Now I send this one over.

```lisp
(defun bounce (held)
  (if held 15 12))
```

Same level. Same spot. Same controller. If I let go, I can still try the old jump. If I hold the button, I get the new one.

I'd probably spend the next ten minutes alternating between the two like an idiot.

There's a name for the way I work in Emacs when I do that with Lisp. REPL-driven development. For years I thought of a REPL as the little prompt I open when I've forgotten which argument goes first in `Enum.reduce`.

Here the thing on the other end of the prompt is the game I've spent the last two years writing.

<p class="interjection"><em>What if I’m already in the air?</em></p>

That's a very good question.

If we've already called `bounce` and put 12 in the player's vertical velocity, replacing the function won't change the 12. It's sitting in the player now. We can either change that too, or wait until the next bounce.

And if I've still got a function on the stack, where do I go when I come back from it? What if I've added a field to the player and the game has a few hundred objects laid out the old way?

I'd love to tell you how Naughty Dog handled every one of these cases. I couldn't find that in the postmortem.

I did manage to give myself the last problem [with a square on a Game Boy](@/posts/potion/index.md). Add a variable in the wrong place and what used to be the horizontal position of my square is now somebody else's number.

## Fifteen minutes

In the good half of the postmortem, White calls the section *GOAL rules!*

In the other half, *GOAL sucks!*

One programmer had written the compiler. If you found a bug in it, you knew exactly who to ask.

So did everybody else.

It took over a year to develop, and the rest of the team was trying to write a game with it in the meantime. They'd also given up a lot of the tools and libraries they could have used with C++.

Then there was the memory.

As they compiled and replaced code, old code and other bits of the compiler became garbage. Eventually a collection would kick in and sometimes the compiler would stop responding for as long as 15 minutes.

<p class="interjection"><em>The PlayStation would freeze for 15 minutes?</em></p>

The PC.

I've spent the first half of this article worrying about memory on the console. Of course the machine I forgot about is the one running the compiler.

But the bit that bothered me most was a few paragraphs further down, in the section on the artists.

If you were a programmer, you could sit at your desk and change the behaviour of a creature while it was running. If you were an artist trying to find a problem with the collision geometry, one of your main tools showed you a little patch of it around Jak, in colour.

Want to look a bit further down the level?

Move Jak.

I had to go back to the beginning of my article when I read that.

## Can I still try it?

Yes! Have a look at [OpenGOAL](https://www.opengoal.dev/docs/intro/).

The people behind it have been taking the PS2 games apart, turning the machine code back into readable GOAL and building a compiler to run that code on a PC. You'll need your own copy of the game.

And they've built a listener too.

Here's a little detail from [their REPL documentation](https://www.opengoal.dev/docs/developing/repl/) that I really like. With the target running, you connect to it from the compiler with:

```lisp
(lt)
```

Then you can use `(ml "filename")` to make and load a file. Have a look at what the command does. There's a step called `:color`.

There's the register allocator again.

These are commands from the modern OpenGOAL project. I wouldn't go looking for that exact prompt on a development kit from 2001.

## And for a new game?

OpenGOAL is for games that are more than twenty years old.

What if I want to start one today, in Lisp?

Well, there's [Trial](https://codeberg.org/shirakumo/trial), a game engine written in Common Lisp. And it blows my mind.

<p class="interjection"><em>Ok, but has anyone finished a game with it?</em></p>

Yes. [Kandria](https://store.steampowered.com/app/1261430/Kandria/) is an action RPG, it's been on Steam since January 2023, and [its code is open](https://codeberg.org/shirakumo/kandria).

[The guide](https://codeberg.org/shirakumo/trial/src/branch/master/docs/start.mess) is less ambitious. It starts with a cube, and you move it around.

```lisp
(define-handler (my-cube tick) (tt dt)
  (setf (orientation my-cube) (qfrom-angle +vy+ tt))
  (let ((movement (directional 'move))
        (speed 10.0))
    (incf (vx (location my-cube)) (* dt speed (- (vx movement))))
    (incf (vz (location my-cube)) (* dt speed (vy movement)))))
```

There's a lot going on in there, but look at the `10.0`. That's the speed.

Too slow? Put 20 instead, evaluate it from your editor while the game is running, and the cube goes faster.

<p class="interjection"><em>And where is it?</em></p>

Right where it was.

`define-handler` is a macro, and it writes a normal Common Lisp method. You've replaced the method, so at the next tick, the game calls the new one. And nobody touched the cube.

If you change what's in the scene though, you have to call `(maybe-reload-scene)`. It builds a new scene, and your cube goes back to the start.

You can't have everything.

The guide also puts a picture of a cat on the cube. If you do it while the game is running, you get an error, because the picture isn't loaded yet.

<p class="interjection"><em>So I restart the game?</em></p>

Here's what the guide says:

> No worries, though, just evaluate `(maybe-reload-scene)` while the debugger is up, and then continue the debugger.

Continue.

The game is stuck on an error, you fix it, and you tell it to go on.

And that's in the tutorial.

They also say that it's not the right place to learn Lisp. And for now, only Windows and Linux are directly supported.

I'm on a Mac.

Huho.

## One last thing

I went back to [the Saturday with the crates](https://all-things-andy-gavin.com/2011/02/06/making-crash-bandicoot-part-5/).

Gavin kept working on what happened *after* you broke one. He wanted the feeling of a pinball machine adding up the points. You could smash a whole bunch of crates and still hear the rewards coming in five or ten seconds later.

I'd probably have written something like this:

```lisp
(incf score points)
```

There you go. All your points. In one go.

I think I would have made a very boring game.

In [part 2](@/posts/lisp-crash-bandicoot-2.md) we'll keep the score, change the function that adds the points and see what happens to a call we've already started.

Until next time!
