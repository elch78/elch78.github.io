---
layout: post
title: "One Day on the Game With an AI"
date: 2026-12-03 10:00:00 +0000
categories: ai software-engineering testing
---

Yesterday I worked on my voxel factory tower defense game from four in the afternoon until a quarter past one at
night. The AI made 31 commits in twelve sessions: a feedback loop that lets it build 3D models and judge them itself,
tests that run on the game's own engine setup, a crosshair that hits what the player sees, and a fix for inventory
icons that had gone blank. I wrote none of the code. The game is an experiment: how far I get with AI and continuous delivery in a
stack, a language and a field I do not know. This post goes through the day, looks at what the AI and I got done together, and at what I contributed.

In [The Tests Are the Spec]({% post_url 2026-11-16-the-tests-are-the-spec-working-with-ai-as-a-product-owner %})
I described my role as that of a product owner. That is still mostly true, but the day showed how much the AI still
depends on my technical expertise.

## A feedback loop for 3D models

The game's models are Blender scripts. A Python script builds a model with Blender's API and exports it as a GLB file,
which the game loads. The AI can write such scripts, but it cannot see the result.

The idea for a way around that came from Reddit. A post in r/TopologyAI showed
[The Golden Line](https://github.com/starknightt/golden-line), an endless, cinematic steam train ride in three.js. Its
author says Claude Code built it, and it contains no images, no 3D models and no audio files; everything is code. If
Claude can do that, I wondered, should it not be able to build good 3D models for my game? In a chat with Claude on
the web I looked closer. Most of the effect comes from light, atmosphere, steam and camera; the geometry is simple.
Models generated from code suit technical, stylized shapes like the machines of a factory, and organic shapes much
less. The weak point is that a language model computes geometry blind.

What impressed me was the way the project was built, described in its `PROMPT.md`: a brief with a clear condition for
when it is done, real reference photos, a separate critic agent that compares screenshots with the references for at
most five rounds, and tools with which the agent sees and measures its own output. So I wanted to try the same pattern
for my models: script, render without a window, check, let a critic judge, improve.

I was not sure it would work, so I asked for an experiment that leaves the game alone. No branch, I hate branches; a
directory `experiments/model-loop/` in trunk was enough. Before the AI started, I asked for a plan. It came in four
parts:

- a style guide that says what a model should look like;
- a render rig that loads a model into a fixed scene and renders six views onto one contact sheet;
- automatic checks for everything that can be measured: the triangle budget, whether the model stays inside its cell,
  normals, sockets for belts, the palette;
- a critic, a separate AI agent that sees only the contact sheet and the style guide and ranks the flaws it finds as
  grave, medium or cosmetic.

The style guide took the most conversation, and most of it was me correcting my own words. I had asked for a "comic
style" without thinking much about it. The AI took that literally and proposed outlines and toon shading. What I meant
was a look that is not photorealistic, closer to a toy, like Toy Story. No gloss, it should not look like plastic.
Simple, but with details. Muted colours, nothing garish. Orcs Must Die came close, without its skewed proportions,
since this game is futuristic high tech. But not deadly serious; it may have a sense of humour.

The renders stay out of the repository. The rig gives the same pixels on every run, so any commit can produce them
again, and images committed during an experiment would stay in the history after the experiment is deleted.

Then the pilot, a smelter, went through four rounds. The critic found flaws the checks cannot see: no opening at the
height of the belt, a game view that showed only the back, joints between the bricks that let the light through, a
hopper that read as a crate. The model got visibly better from round to round.

It also showed where the loop needs help. In a first run, the critic guessed sizes from views without a scale and
reported parts as sticking out of the cell that the checks measured as inside. The prompt now leaves measured rules
to the checks. More interesting was the humour. In round 2 the critic missed a playful touch. The AI added two
glowing portholes above the fire, so the front became a face. In round 3 the critic called that face a figure, which
the style guide ruled out, and ranked it as grave. A rule that needs judgement swings, and the loop does not end. I
dropped the playful touch. Round 4 found nothing grave, and the smelter went into the game the same evening.

{% include figure.html
   src="/assets/images/2026-12-03-one-day-on-the-game/smelter-sheet-before.jpg"
   alt="Contact sheet of the old smelter in six views: a box of brown planks with thin grey lines, a flat grey lid, a black chimney and a square hatch on top, a pale pink window at the front and a yellow one at the back."
   caption="The smelter before the trial, on the rig's contact sheet: front, back, left, right, a view from above at an angle and the game's top view." %}

{% include figure.html
   src="/assets/images/2026-12-03-one-day-on-the-game/smelter-sheet-after.jpg"
   alt="Contact sheet of the new smelter in the same six views: rounded bricks on a steel plinth, a steel ring with round bolts on top, a funnel-shaped hopper, a chimney with a glowing orange mouth, a glowing grate over a dark chute at the front and yellow markings."
   caption="The smelter after four rounds with the critic. The fire shows through the grate and from above through the chimney." %}

One more decision came out of it. The game had tests that held the colours of models, their glowing parts and the
shape of a spider's legs. They broke on every rework. Looks are now the job of the style guide and the critic. Tests
keep only what the game relies on: that a model stays inside its cell, the marking on the output side, the height of
a belt, the reach of a drill.

## The fire did not glow

On the host I looked at the new smelter and saw no glow at all. The game was simply too bright. Bevy's default
exposure lit surfaces about three times as brightly as the render rig, and emission, which exposure leaves alone,
drowned in it. After two screenshots from me, the game and the rig use the same exposure and the same tonemapper,
Khronos PBR Neutral, which Blender offers as well. The rig now shows what the game shows.

The AI runs in a virtual machine without a graphics card. It renders in software, slowly, and it cannot see the game
running on my host. A screenshot from me is its only view of the real thing. That became a theme of the day.

## Tests should test the game

Next the AI built a repair station through the loop and loaded its GLB in the client. The client's tests then failed,
because the models never finished loading. The cause: the test app never called `App::finish()`, where Bevy's glTF
loader registers itself. The AI fixed that and rebuilt by hand, inside the tests, the parts of the engine the models
needed. Its summary mentioned this in a subordinate clause, as a detail it had fixed: the tests now load models as
the game does.

{% include figure.html
   src="/assets/images/2026-12-03-one-day-on-the-game/repair-station-sheet-before.jpg"
   alt="Contact sheet of the old repair station: a dark grey block with a thin grey post and a flat yellow disc on top."
   caption="The repair station as the game built it from Bevy's primitives." %}

{% include figure.html
   src="/assets/images/2026-12-03-one-day-on-the-game/repair-station-sheet-after.jpg"
   alt="Contact sheet of the new repair station: a steel housing with a hatch and vents on a pale concrete plinth, a mast with four struts carrying a round landing pad with a yellow rim and a yellow cross."
   caption="The repair station from its Blender script, after two rounds of the loop." %}

That sentence made me stop. If the tests needed engine parts built by hand, they were not running the game's engine.
I had assumed the tests run the game itself, apart from exceptions that need a renderer. I stopped the AI and asked
it to explain first. It turned out that the game uses Bevy's `DefaultPlugins`, while the test app
assembled its own engine from smaller pieces. The game logic was shared; the engine underneath was not.

The AI tried the switch to `DefaultPlugins`: 171 of 369 client tests failed. The tests simulated input by setting
Bevy's input state directly, and the `InputPlugin` in `DefaultPlugins` rebuilds that state from input events every
frame and wipes out what the tests set. The fix is to send input as events, the way the operating system does.

I had it record the work in the backlog and split it into smaller steps. My guess was that rewriting the input should
be simple if the tests consistently use the scenario, the facade that gives tests their steps in the language of the
game. The AI checked: no test touches input itself. All of it goes through twelve helpers in the scenario. So the
first step changed twelve short functions and no test. After the second step the client tests ran on the game's own
engine setup, with only the window, sound, logger and graphics card left out, and the hand-built parts were gone. A
third step moved the tests of the models onto the same setup.

## The crosshair and what the player means

While we were at it, I mentioned something from playing. I could not click through a cable onto a storage behind it.
To repair a cable lying under other blocks, I had to dismantle the blocks first. The crosshair hit the faces of the
grid cells, not the models in them, and a thin cable fills its cell as much as a solid block does.

The AI proposed hitting the meshes instead. I pointed out that building needs the cells: when you lay a belt, you aim
at the edge of a block to set the direction of its last piece. Which hit is right depends on what the player means.
The crosshair now yields both hits in one walk through the grid, and each tool says which one it takes:

```rust
/// Which hit of the crosshair a click of the button goes to. The hit on the cell serves building, whose tools
/// build in front of the face the view enters; the hit on the model serves acting on what is shown.
pub(crate) fn hit_for(self, button: PointerButton) -> Hit {
    match button {
        PointerButton::Primary | PointerButton::Middle => Hit::Model,
        PointerButton::Secondary => match self {
            Tool::Machine(_)
            | Tool::Belt(_)
            // ... every other building tool
            | Tool::Block(_) => Hit::Cell,
            Tool::ReplaceBelts(..) | Tool::Dismantle | Tool::Repair | Tool::Nothing => Hit::Model,
        },
    }
}
```

The combination rests on a condition: the walk through the grid looks at a building only in its own cell, so every
model has to lie inside its cell. The AI raised this as a risk. I thought it should simply be so, and asked for it to
be written down as a condition of the style guide, together with the reason.

The tests followed. Until then, a test's click triggered the event straight on an entity. Now the scenario turns the
player towards the target, checks with the game's ray that the crosshair meets it, and presses the mouse button. A
test clicks the way a player does. I also decided that the tests play in first person; the top-down view will
probably go, and it went into the backlog.

## Blank icons

Late in the evening I noticed that the icons in the inventory showed nothing. The AI's analysis was the best piece of
work of the day. It suspected the cause from the start: an icon's camera rendered for a fixed five frames, and since
more models had joined the start of the game, the graphics card might no longer have the meshes in time. Models loaded
from GLB files were the exception, since their camera waits until the scene has spawned. My observation that the
filter and the storage still had icons fit: both are such models. I would not have found that for a long while.

To check the suspicion, the AI started a bisect in the background, building and starting the game for each commit in
question, while we went on talking. In the VM that was slow, so we stopped it and tried the direct way: 120 frames
instead of five. The icons in the VM stayed blank. I suspected that the VM, which renders in software, was too slow
even for 120 frames, and ran the same build on my host. The icons were back, and the suspicion was confirmed.

The 120 frames were also the AI's first idea for the fix, the idea a junior developer would have. A larger number only
moves the limit: to a machine that is slower still, as the VM had just shown, or to a game with more models. I asked whether we could tell more
reliably than by counting frames when an image is rendered. We could. The icon camera now keeps rendering until the
image read back from the graphics card holds a pixel that is not transparent. An icon still empty after 30 seconds is
logged as an error. No automated test covers this, because the tests run without a graphics card. The commit message
says so, and how it was checked instead.

## Short sessions

Most of the twelve sessions were short, on purpose. The usage statistics of my AI subscription showed that much of
my usage came from long conversations: with every message, the model reads the whole conversation again, including
everything that no longer matters. So I added a rule that splits the work into smaller steps with less ballast in
the context: the AI ends a finished step by persisting what the next one needs, in the backlog, a commit message or the docs, and then proposes clearing the context, with the prompt
for the next step:

```
Read the backlog entry "Client tests on the game's own engine setup" in docs/backlog.md and do step 1: add Bevy's
InputPlugin to the client's test app in client/tests/acceptance/scenario/mod.rs and let the scenario's input helpers
send input messages instead of setting ButtonInput and AccumulatedMouse* directly. The tests themselves stay as they
are; all client tests must pass.
```

Each session starts from the backlog, not from a long conversation. A fresh context costs a few seconds of reading and
keeps the AI focused on one step. Six of the day's commits only added to the backlog, among them a sky with a cycle of day
and night, purely for looks. The day ended with a new model for the cables, made through the loop: cable
blocks that used to show six thick arms whatever lay beside them, so a line of cable looked like a chain of spiked
balls. Now a cable block has arms only towards what it links to.

## What we got done together

At four in the afternoon the feedback loop for models was an idea I was not sure would work. Before eight it was a
lasting part of the project: the style guide, the checks and the rig moved from the experiment into the client's
assets, and the smelter from the trial was in the game. By the end of the night three models had gone through the
loop. Since the repair station got its model, no building in the game is built from Bevy's cuboids any more.

The tests changed more than the models. The 369 client tests now run on the engine the game runs on, send input the
way the operating system does and click through the crosshair the way a player does. Two bugs I had met while playing
were gone: the crosshair no longer hides a storage behind a cable, and the icons show again, on the host and in the
VM. The game's light now matches the rig's, so a model judged in the rig looks the same in the game.

Neither of us would have got there alone. I could not have written 31 commits in an evening, in a language I barely
know. The AI could not have seen that the fire did not glow, or known that a belt is aimed at by the edge of a block.
The best solutions of the day came from the exchange. The crosshair combines my observation that repairs need the
model and building needs the cell with the AI's idea of finding both in one walk through the grid. The icon fix
combines the AI's analysis with my question for a solution that does not rest on a fixed number. And the AI
split the switch of the test engine into steps small enough to stay green, after I had guessed that the scenario would
keep the change small.

So far the experiment is going well. After a day with 31 commits in a language I barely know, I still have the
feeling that the project is in good shape.

## What the AI did not notice

Most of the problems I raised yesterday were within the AI's reach: everything needed to see them was in the code or
in its own output. It did not see them on its own, because nothing in its task told it to look. A developer
who has to be told where to look for problems is not working on their own. That is the gap between the autonomous
developer the hype promises and what I worked with yesterday: a very good text generator.

The test engine is the clearest case. The AI had read the test app, found that it never called `App::finish()`, and
built the missing engine parts into the tests. Each step was correct in itself. That a test suite running its own
engine tests less than it seems to did not strike it as strange; it reported the fact in passing. Once I asked, it
explained the difference precisely and proposed the right fix. It had the knowledge. It did not have the doubt.

The other cases follow the same pattern. Having found the cause of the blank icons, the AI's first idea was a
larger constant. It did not judge whether that was a good fix: more frames move the problem, they do not solve
it. It had read the crosshair code that treats a thin cable like a
solid block, but it took a player who could not repair a cable to call that a problem. It kept adjusting tests that
broke on every rework of a model, until I asked what they were for. 

In each of these cases the AI made the fix itself, once we had talked the problem through. What it needed from me was
the hint that there was a problem, and sometimes the question that led to a better solution.

I see the same at work. In one project a REST API moved from bearer tokens to session IDs. Before, the token carried
the user's permissions; afterwards, the session carried only the user's identity, and the permissions came from the
database. The tests had one token per role, named after it, such as a token for an administrator and one for a
reader. After the refactoring the AI kept these tokens and gave the test user every permission in the database. The
names still suggested roles, but the tokens no longer carried any; a test that called the API as a reader ran with all
permissions. The tests stayed green and no longer tested authorisation. When I described this in a discussion on Reddit, someone
replied that the AI had simply lacked that requirement. I disagree. That an approach no longer holds after such a
change follows from the requirements. Seeing it is the job of a developer, and an intelligent system would see it
without being told.

Better instructions get much better results; this blog is full of them, and I would not work without them. But they
do not change what the AI is: a text generator on steroids, not an intelligent system. It does not understand what it
produces, even where its output gives that impression. Its code looks good on the surface. Whether it makes sense
shows only on a closer look. So the AI needs supervision, and its results need checking.

In my case, checking does not mean reading the code. It means paying attention to what the AI reports. I read its
answers for what they imply, not only for what they say. The summary at
the end of a step is where the AI reports what it took for granted, and a detail it mentions in passing can be the
finding of the day.

## What I contributed

Looking back over the sessions, my contributions fall into three groups. The first is taste: what "comic" was supposed
to mean, and that a smelter may not have a face. The second is principles: tests run the game itself, they test what
the game relies on and not how a model looks, and every model stays inside its cell. The third is doubt: the sentence
about the test engine that made me stop, the cable I could not repair, the screenshot without a glow, the question
whether an icon's readiness can be measured instead of counted.

The first two are what a product owner and an architect bring. The third is easy to overlook, because it shows only
when something goes wrong. With the next Linux Mint release, the VM should be able to share the host's graphics card,
and the AI will see the running game itself. That will close the gap in what it can see. It will not close the gap in
what it notices.
