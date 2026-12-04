---
layout: post
title: "Playing the Game and Asking Questions"
date: 2026-12-04 10:00:00 +0000
categories: ai software-engineering
---

Since [the last post]({% post_url 2026-12-03-one-day-on-the-game-with-an-ai %}) the game got 32 more commits in a day
and a half: one hand-over rule for all buildings, belts that no longer stand on edge in the middle of a flat line, a
sky with day and night, a debug window and a handful of smaller things. The AI wrote 31 of them. I wrote one - I changed
a number in the config. The game is still an experiment: how far I get with AI and continuous delivery in a stack,
a language and a field I do not know.

On 2 December I mostly looked at what the AI built. This time I played. I have a running game again, and nearly
every piece of work in these two days started with something I saw while playing, or with a question about it.

## A question about a filter

A filter in the game takes items from belts and sends each item to one of its outputs by rules the player sets. While
playing I noticed that a belt climbing into a filter from below stalled. So I asked: can a filter not be fed from
below?

The AI explained the rule. A filter took items only from the cell behind it, so that it never took anything from one
of its own outputs. Below was not an output, so it offered to allow that one side as well. I asked whether the rule
made sense at all. The worst case would be a filter putting an item back on the belt it came from, and a loop like
that is the player's mistake. The AI agreed, and the filter now takes items from every side.

That raised the next question: could such a loop become endless within one tick of the simulation? The AI checked
every place where something repeats within a tick and found that every building hands over at most one item per
tick. It also tried two storages whose outputs face each other; they swap one item per tick each way. No endless
loop.

The answer named a constant, `HAND_OVER_TIME`, and four places in the code where a hand-over happened, one for each
kind of building. I had seen that constant before, and to me a hand-over always happens in the tick it can happen.
The AI found its history: a commit on 26 November had reduced it from ten ticks to one instead of removing it. Since
then it had a second job that was written down nowhere. It made the loop end, because a building that had just
handed over waited until the next tick.

The questions that followed were mine; the precise answers were the AI's. Is offering an item the same as handing it
over? No: an offer that is refused costs nothing, a hand-over uses up the building's action for the tick. Would the
filter get simpler with room for one item inside? Yes, then it is an ordinary building, and the special recursion for
filters behind filters goes away. The AI pointed out that such a filter blocks when no output takes its item. I did
not mind; the filter is no merger, and it has an overflow option for that.

The result is one hand-over in `building.rs` for drills, machines, storages and filters. Each kind only says what it
offers and removes what it handed over. `HAND_OVER_TIME` is gone. As a side effect, a tick with items flowing on the
belt benchmark dropped from 1.5 to 0.9 milliseconds, because room made at a cell now wakes only the buildings that
offer something to it.

## Belts on edge

In the evening I laid a belt line with the route tool, which searches a path with A* and builds it in one go. It
looked odd: single pieces of the line stood on edge.

{% include figure.html
   src="/assets/images/2026-12-04-two-days-of-playing/belts-before.jpg"
   alt="Belts on brown voxel ground. Several belt pieces stand upright like boards next to flat pieces of the same line, with coal lying beside them; a cable with yellow joints runs past."
   caption="The screenshot I sent: pieces of a belt line stand on edge, some of them across the direction of the line." %}

The AI rebuilt a slope in a test, found that the route changed sides at every step of a diagonal slope, and made
such changes more expensive in the search. The test went from red to green, but the fix was in the wrong place. In
the first iteration I had decided that the client, which only draws the game, sets the orientation of belts. A change
to the search in the simulation could not fix what the client drew. The belts that looked twisted had no blocks around
them except the belt that fed them. I suspected the display, and so did the AI once I said it: a vertical belt without
a wall beside it fell back to facing north. The AI removed its change to the search and made vertical belts bend with
the belt that feeds them.

A little later I had the feeling that my decision from the first iteration was wrong. The client decided on which side
a belt lies by looking at the terrain and the neighbouring belts, and had to decide again whenever something changed. The AI proposed to drop the orientation altogether: flat belts always flat, vertical belts as a
shaft that looks the same from every side. I wanted the opposite: if there is logic, it belongs in the search that
builds the belt, and the client decides nothing.

Then we looked for the rule. The AI proposed that horizontal belts always lie flat. I objected that underground a
player builds belts on walls and under the ceiling. The AI reformulated: a belt keeps the side of the belt that feeds
it. I tried to say it more generally. At every cell two directions can change, the direction the belt runs and its
normal, the side it lies on, and an A* can minimise both. The AI made that precise. A flat 90-degree turn keeps the
normal; going over an edge turns heading and normal together. Both cost nothing. Only a normal that deviates from
that costs, because that is the piece on edge in a flat line. It added a second cost for a side with no block behind
it, so that a line stays flat over a short gap and a line under the ceiling stays there.

The search now runs over cell, heading and side. Length comes first, then twists and missing support, then turns.
The simulation stores the side of every belt, and the client draws it. I am quite happy with the result.

{% include figure.html
   src="/assets/images/2026-12-04-two-days-of-playing/belts-after.jpg"
   alt="A belt line climbing terraced brown voxel ground. The flat pieces lie on the ground, and each vertical piece stands against the step in line with the flat piece leading to it."
   caption="A route laid over several steps after the change: the flat pieces lie flat, the vertical ones run on with the line." %}

## What the AI noticed this time

In the last post I wrote that the AI does not see problems that nothing in its task tells it to look for. These two
days had a counterexample. In the review of its own diff, the AI noticed that the route preview searches the route in
every frame and that the new search space was 24 times larger. It measured: 41 milliseconds for an end that cannot be
reached, up to 18 milliseconds for an ordinary belt. That is more than a frame. It proposed to search again only when
the input of the route changes. I had it put into the backlog, and the next session built it.

The rules of the project ask for a review of every diff before a commit, so something in its task did tell it to
look. That is how it works: where the instructions name the place to look, the AI looks, and it looks well. The
belts show the other side. Its first fix was green, plausible and aimed at a cause it had built itself in a test.

## A sky that was black

I asked for clouds and a starry sky. The AI wrote a sky dome with a gradient, a sun, drifting clouds, a moon, turning
stars and a day of 20 minutes, with tests for the brightness of day and night. On my host the game was black. The two
new shaders were loaded as files, and the game runs without an asset folder; the models are embedded in the binary.
With the shaders embedded, the landscape was back, but the sky shader had a syntax error: bit operators next to a multiplication need
brackets in WGSL.

The tests run without a graphics card, so they compile no shaders. After the second error the AI checked the sky
shader offline with naga, the shader compiler that Bevy uses, before giving me the next build. The third build looked
great. The backlog now notes that the tests cannot catch this and that everything has to be embedded.

The whole feature started as one sentence from me: I would like a sky, with day and night. Fifteen minutes later it
was in the game.

## A throwaway migration

Because I have a running game again, I asked for migrations of the save game. The hand-over rule had already changed
the format from version 61 to 62. The AI built the migration afterwards, and tested it with a real save of version
61 that it produced with the old code. The test failed when the migration left out one step: buildings that hold
items have to offer them again after loading, or a full storage in front of an empty belt waits forever.

I loaded my save, it worked, and I asked for the migration to be removed again. With exactly one player, a migration
is needed exactly once. In continuous delivery terms it is like a database migration that has run in production:
afterwards it is only code that has to be maintained.

## Small things from playing

Most of the rest came from playing as well. Enemies spawned close to the base, so I asked. The AI explained: a ring
24 columns away, two tower types reach that far, and a big factory reaches beyond the ring. It offered to change
the value or to measure the distance from the edge of the factory. I changed one line in `parameters.toml` from 24 to
80 myself; that was my commit.

Saving with F5 now shows a notice for three seconds. Walking up or down a step no longer jerks the view: the eye lags
behind the body and catches up exponentially. I asked why this was not the code that already smooths the steps of
the enemies. The AI's answer convinced me: the enemies need a linear catch-up so that they arrive in time for their
next step, the eye needs an exponential one so that the landing ends softly, and the two change for different
reasons.

For testing I wanted debug commands: switch stages, a mode without costs, unlock research, fill the inventory, change
the speed of time. The AI split them into steps and listed open questions about each one. I cut them down to the
simplest variant: 100 of every item, the strength of the next wave with minus and plus, the speed of time with minus
and plus, research everything of the reached stage. The mode without costs became optional, since a full inventory
covers most of it. After the first two steps had keys, I asked for a window with buttons instead, so the debug
commands stay out of the key bindings. That took two commits that a better first question would have saved.

The research window and the recipe windows now show item icons, grouped like the inventory. On my screenshot the
icons were too small, and the AI noticed on the same screenshot that the font lacks the characters × and ∞ on the
order buttons. That one is open.

## Where the ideas came from

Looking at these two days, the bigger changes did not start as features. They started as questions: why can a filter
not be fed from below, does this rule make sense, is a hand-over not always in the same tick, does the client need to
decide this at all. Each question was cheap to ask, and each answer from the AI was precise enough to lead to the
next one. Twice the result was a simpler design than the one we had: one hand-over instead of four, one search that
places belts instead of a client that guesses.

The AI did more than answer. It found the history of a constant, measured a performance problem nobody had asked
about, and turned my rough rule for belts into one that an A* can compute. But the questions came from playing, and
playing is still my part. The next one is already running: an autosave every five minutes and on quitting.

While I was proofreading this post, the AI built two new models for the game.

So far it works the way I know continuous delivery to work: a constant, high pace, no regressions and fast feedback.
I also know that the AI needs support, and that shows again and again, as with the belts. I should probably take a
look at the code again.
