---
title: How did AI learn intuition?
theme: AI in operations
order: 0
summary: "My bet is that playing a video game can teach a model something useful about operating a robot it’s never seen."
started: 2026-12-16
updated: 2026-12-16
word_limit: 750
related: [frontline-and-physical-ai, ai-diffusion]
---
Something pretty wild happened in the [Skydive demo](https://finance.yahoo.com/video/openais-skydive-lets-run-computer-120000320.html).

Skydive was given a live camera feed, audio and access to a robot’s control panel. From what’s been reported, it had never trained on that particular machine. It figured out how to move the robot anyway.

Then it did something I found way more interesting.

The robot was moving slowly. Skydive went back to the control panel and turned the speed all the way up.

It almost looked impatient.

I keep coming back to a question. Before Skydive found the speed setting, did it already suspect there’d be one?

<figure>
<img src="/theses/general-intuition/josh.png" width="1250" height="1272" alt="Josh Gruenstein’s Skydive test with four camera views, arm controls and a slider set to 40 millimeters per click.">
<figcaption>In Josh Gruenstein’s separate cube test, the slider sets the distance per click. At 40 mm, the arm can cross 20 cm in five clicks. At 10 mm, it takes twenty.</figcaption>
</figure>

## You’ve probably done this before

Imagine you’re playing a city-building game for the first time. You lay out a few roads, zone a couple of blocks and wait for people to move in.

It’s taking forever. Where do you look?

I’d look for a little fast-forward button next to the clock. I couldn’t tell you which game taught me to do that. I’ve played enough of them that I’d be surprised if it wasn’t there.

That’s what I mean by intuition. You walk into a situation you’ve never been in and you already have a pretty good idea of what to try first.

Now take away the city and put a live feed of a robot on the screen. How much of that intuition do you get to keep?

Maybe Skydive saw a clearly labeled speed slider on its first pass through the controls. We don’t know whether it went looking for one, much less whether it learned that habit playing games.

But I’m increasingly bullish on the idea that you can learn something useful about operating a robot long before you ever touch one.

## What can a robot learn from the internet?

A few years ago, Google DeepMind asked a robot which object in front of it would help hammer a nail. One of its options was a rock.

Think about everything you’d have to teach a robot for it to get that right. How to pick up a rock is one part of it. Where does it learn that a rock would make a decent hammer?

DeepMind’s RT-2 had learned from images and text on the web alongside robot demonstrations. It chose the rock. And across a broader set of unfamiliar situations, it succeeded nearly twice as often as its predecessor.

<figure>
<img src="/theses/general-intuition/rt2.svg" width="600" height="190" alt="Unseen scenario success rates for RT-1 (32%) and RT-2 (62%).">
<figcaption>Google DeepMind’s <a href="https://deepmind.google/blog/rt-2-new-model-translates-vision-and-language-into-action/">RT-2</a> combined web and robot data. This comparison measures two different models. It doesn’t isolate the effect of web training.</figcaption>
</figure>

What I like about the rock example is that you could learn what makes a good hammer from a picture. I’m curious about the things you might learn better by playing.

In a game, you can change a setting, see what happens and undo it. Do that across enough games and maybe you get pretty good at figuring out which parts of a new environment you can control.

<figure>
<video id="clip" width="1024" height="576" controls playsinline muted preload="none" style="width:100%;height:auto;display:block" poster="https://mira-wm.com/media/hero-v2.jpg" src="https://mira-wm.com/media/hero-v2.mp4" aria-label="MIRA multiplayer Rocket League world model demonstration"></video>
<figcaption>MIRA learned from 10,000 hours of bots playing Rocket League. It predicts what happens next from four players’ inputs. Can that skill carry over to a robot? <a href="https://mira-wm.com/blog-post/">General Intuition and Kyutai, in collaboration with Epic Games</a> · <a href="https://mira-wm.com/media/hero-v2.mp4">Open video</a></figcaption>
</figure>

## How much of that carries over?

One reason to build specialized vision-language-action models like RT-2 is speed. A general language model can take too long to see what’s happening and react. If a glass starts slipping out of a gripper, every fraction of a second matters.

But think about what Skydive actually controlled. It clicked a setting. The robot’s own controller still had to move the motors.

That leaves room for a general model to make a decision that affects every trip the arm takes, even if it couldn’t catch a slipping glass. And that’s the part I’d want to test.

I’d start with two copies of the same model. Let one play games and have the other watch recordings of those same games. Give both the same amount of robot practice. Then sit them down in front of a control panel neither has seen.

The job is to fetch a full cup of coffee from the far end of a workbench. The arm can move pretty quickly on the way out. On the way back, every sudden stop costs you a little coffee.

Turning the speed up is a lot less impressive if you never turn it back down.

I’d measure how many attempts each model needs to bring back a full cup in the time allowed. Then I’d change the layout of the controls and try again on another machine.

If the advantage disappears when the buttons move, I’d be less convinced. But if the model that played keeps figuring out new machines faster, I’d start asking a very different question.

**If I had one more hour to train a robot, would I spend it in a robotics lab or a video game?**
