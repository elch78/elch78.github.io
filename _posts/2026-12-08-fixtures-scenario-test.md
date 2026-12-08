---
layout: post
title: "Fixtures, Scenario, Test: Who Says What in an Acceptance Test"
date: 2026-12-08 10:00:00 +0000
categories: testing software-engineering
---

My acceptance tests consist of three parts: fixtures that create data, a scenario that offers the steps, and the test
that states the expectation. I have written about each of them in earlier posts: about
[builders and object mothers]({% post_url 2026-02-05-clean-tests-with-builder-and-mother-object-patterns %}), about
the [scenario DSL]({% post_url 2026-11-14-seed-your-system-with-the-test-dsl-not-with-dumps %}) and about
[tests as the specification]({% post_url 2026-11-16-the-tests-are-the-spec-working-with-ai-as-a-product-owner %}).
This post puts them together. Each part answers one question, and each kind of change touches one of them.

## One test, three parts

The example comes from my hobby project, a voxel factory tower defense game in Rust. The player hangs a lamp on the
side of a stone block by right-clicking that side:

```rust
#[test]
fn right_clicking_the_side_of_a_block_hangs_a_lamp_on_it() {
    // Given
    let mut client = ClientScenario::given_new_world();
    client.given_inventory(BuildingItem::Lamp, 1);
    let beside = client.surface_cell(3, 4);
    let pillar = client.given_at(client.surface_cell(4, 4), a_stone_block());
    client.given_player_in(client.surface_cell(1, 4));
    client.select_lamp_tool();

    // When
    client.right_click_face(pillar, Direction::West);
    client.run_ticks(1);

    // Then
    assert_eq!(client.shown_lamp_at(beside), Some(Direction::East));
    assert_eq!(
        client.shown_model_on(beside).as_deref(),
        Some(WALL_LAMP_MODEL)
    );
}
```

<!-- TODO figure: the same test with three colours. Fixture parts (a_stone_block()) in one, scenario steps in a
     second, the expectation (assert_eq!) in a third. Arrows from each mark to what it hides: random fields of the
     block; app setup, input messages and the crosshair ray; what the client renders. -->

The fixture answers the question which data matter. `given_new_world()` builds the world from `a_world()`, a fixture
that draws its parameters and recipes at random; the test needs none of them, so it names none.

`a_stone_block()` is an object mother too, but not a typical one. Object mothers usually return a builder, and the test
sets only the field it is about, as in `a_smelter().near(station)` further below. Everything the test leaves open, such
as where exactly the smelter stands and which way it faces, the fixture or the scenario fills in. The
[post on builders and object mothers]({% post_url 2026-02-05-clean-tests-with-builder-and-mother-object-patterns %})
shows that case in detail.

The builder is no dogma, though. A stone block has nothing to set, so `a_stone_block()` returns the block itself. If
stone blocks get properties one day, that is a refactoring of the fixture and the scenario. The test stays as it is,
because `a_stone_block()` names what it needs, a block of stone, and not how to build one.

The scenario answers the question how to say it in the language of the game. `given_player_in`, `select_lamp_tool`,
`right_click_face`: each step is something a player does. How the step does it stays inside the scenario.

The test answers the question what is expected. It names the capability, its body reads as Given, When, Then, and the
assertion checks the concrete outcome: a wall lamp, facing east, in the cell beside the pillar.

## Language and facade are one interface

The scenario has two roles. It is the language the tests are written in, and it is a facade that hides the technical
details of the system. Both are the same thing seen from two sides: the interface of the facade is the language.

The two roles still pull against each other. A step that exists for technical convenience makes the facade thicker
and dilutes the language. A step for a single special case makes the scenario grow with every test. So a step goes into
the scenario if it is a step of the domain that other tests could use, even if only one test uses it so far. Checks,
and preconditions that make sense for one test only, stay visible in that test.

## Steps are functions

The steps form a small set of functions that can be combined freely. Each step does one thing. A new test is usually a
new combination of existing steps, not a new step. That is why the scenario grows more slowly than the number of tests,
and why the next feature finds most of what it needs already there.

The steps pass results to each other. In another test of the game, `build` returns the station it built, and the next
line uses it, in the fixture as well as in the scenario:

```rust
let station = scenario.build(a_repair_station());
let smelter = scenario.build(a_smelter().near(station));
// ...
scenario.given_material_for(smelter, station);
```

There is one exception to "one step, one task". When a complex sequence occurs often, a single step that sums it up
makes the tests easier to write and to read. `given_material_for` is such a step:

```rust
/// Loads the station with exactly the supplies a full repair of the building costs.
pub fn given_material_for(&mut self, building: impl OnCell, station: RepairStationId) {
    let cost = self.repair_cost_of(building);
    self.given_inventory(Item::RepairSupplies, cost);
    self.load(station, Item::RepairSupplies, cost);
}
```

Two conditions keep the exception from turning into a loophole. A composite step calls only the primitive steps and
has no path of its own into the system; a technical change then still touches only the primitives. And it hides only
what does not matter to the expectation. A test that depends on a detail inside, such as how many supplies the station
holds, writes out the primitive steps. This is the same rule as for fixtures: what matters is visible.

For primitive steps, one user is enough; for composite steps it is not. A primitive step can be combined in ways
nobody has written yet, a composite step only repeats one sequence. The tool that builds the test map in the game has a
`given_production_line` that strings drill, belts, smelter, workbench and tower together. It is a function in the
tool, not a step of the scenario, until the sequence occurs elsewhere.

## A bug becomes a test

The steps pay off a second time when something goes wrong. When I find a bug, I do not start the debugger. I write a
test that reproduces it from existing steps: the situation in the Given, what the player did in the When, the expected
outcome in the Then. Because the steps already exist, this takes a few minutes. The test fails, and the
[debug logs]({% post_url 2025-10-09-debug-logs-supercharge-development-efficiency %}) of that run show which path the
code took. The test says that something is wrong; the log says where. Together they often point to the cause within
minutes.

A debugging session is gone once it ends, and every attempt starts by recreating the situation by hand. The test runs
again in a second, as often as needed, and after the fix it stays as a regression test.

## Every change has one place

A test relies on meaning, not on code. `a_stone_block()`, `given_player_in` and
`right_click_face` are names that give the code behind them a meaning, and that meaning is all the test refers to.
What the code does to fulfil it belongs to the fixture or the scenario. As long as the meaning stays, the code behind
a name can change without the test noticing.

The separation pays off when something changes. Each kind of change touches one of the parts:

| Change                                       | Touches               |
|----------------------------------------------|-----------------------|
| A new mandatory field on a building          | the object mother     |
| How the tests send input to the game         | the scenario          |
| A rebalanced value, such as a repair cost    | nothing               |
| What the game should do                      | the test              |

The rebalanced value touches nothing because the tests never run on the shipped configuration. A fixture draws every
value at random, and a test that needs one asks the scenario for it, as `given_material_for` asks for the repair cost.

I have seen the second row several times; refactorings that stay inside the scenario are one of its benefits. On 2 December 2026 the game
changed how its client tests send input. Until then the scenario's input helpers set the state of keys and mouse
buttons directly. Now they send keyboard and mouse messages through Bevy's input plugin, as the operating system does.
The commit changed 129 lines of the scenario and none of the 372 tests that use it. A test that right-clicks the face
of a block still says `right_click_face`; how the click reaches the game is not its business.

The next day the click helpers changed again. They used to trigger pointer events straight on an entity. Now they turn
the player towards the target, check with the game's own ray that the crosshair meets it, and press the mouse button,
as a player does. This time nine test files changed, by a line or two each. The tests that hang a lamp on a block or
lay a belt up a wall gained one step, `given_player_in`, because the player now has to stand where they can see the
wall. The scenario did not leak a technical detail into those tests. The refactoring made a precondition real that the
old click had skipped, and the tests now state it.

## The rules for the scenario

Taken together, a step of the scenario follows four rules:

1. It reads as a step of the domain.
2. It does one thing and can be combined with other steps, so other tests could use it.
3. It sums up several steps only if the sequence occurs often, for the reader's sake.
4. A composite step is built from primitive steps only.

None of this depends on Rust. I use the same three parts and the same rules in Java projects, and the scenario has
absorbed refactorings there in the same way.
