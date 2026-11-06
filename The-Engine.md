# The Engine

The engine is deterministic bookkeeping. Each simulated hour you commit three
numbers: curtailment, battery flow, and generator output. Some scenarios also
ask for a decision during the day, such as whether to accept an appeal, and [The
Design Interview](The-Design-Interview) lists each kind. The engine resolves
every number and every decision by fixed rules, and the same choices always
produce the same day.

**Anything not stated here is not in the model.**

## One turn, in order

Curtailment resolves first, then battery discharge, then the generator, and the
grid supplies whatever load remains. Nothing exports: discharge and generation
are capped at the load still unserved, and every cap is reported the moment it
is applied.

## The battery pays its toll on the way in

Round-trip efficiency is charged entirely against filling. Fill at 50 MW for an
hour on a ninety percent battery and the grid bills you for 50 MWh while 45 MWh
reach the tank. Draining returns exactly what the tank holds: drain 45 MWh and
45 MWh serve your load.

Two consequences follow.

Filling near the top is limited by headroom. A battery that can hold 24 more MWh
will accept only about 27 MWh of grid draw at eighty-eight percent efficiency,
and the engine trims your number and tells you so.

A fill that feels like it should top the tank often will not. From half full, a
400 MWh battery at eighty-eight percent takes 176 MWh from two hours of 100 MW
charging and sits at 376. The last 24 MWh cost a third hour at about 27 MW.

**Where the loss is booked is a convention.** The engine
books the whole round trip against filling rather than splitting the square root
of efficiency across both legs. Either is defensible as long as the product is
right and the choice is stated. Booking it on one leg keeps the optimizer's
constraints linear, which is what allows an exact solver to certify optima.
Changing the convention would change every certified optimum and break replay
for every stored episode.

## Money

The hour's bill starts with grid energy at the hour's price. Generator fuel adds
its stated cost or that hour's price in a fuel series, and an hour on a second
fuel adds that fuel's own price. The bill adds the premium of the fuel supply you
chose and a service level agreement (SLA) refund on each megawatt-hour of shed
customer load. The bill then subtracts the credit of each accepted conservation
or absorption appeal.

A commitment settles on its own clock. A demand-response enrollment pays you its
capacity price on the turn of enrollment. It charges the nonperformance price for
relief short of the enrollment under a curtailment order in its window. You pay
the imbalance price for gas outside a nomination's tolerance in each hour of the
nomination's window.

On scenarios where the grid answers back, the price you pay also moves with your
own deviation from nominal draw.

## Permit hours

The generator permit counts hours of use, not energy. Running 1 MW for an hour
consumes a full permit hour, the same as running the whole unit.

Real run-hour permits work this way. Spend permit hours where prices peak.

An emergency order in force suspends the count, and an hour run under it spends
no permit hour.

## A second fuel

Some generators burn fuel oil or another second fuel as well as pipeline gas.
The plant burns one fuel each hour. Every episode starts on gas, and the plant
keeps the last fuel you chose until you choose the other.

An hour on the second fuel takes no gas. The fuel supply's limit and a
nomination's cap do not bind that hour, and the nomination settles it at zero
gas. A scenario can tag a stock with that fuel, such as an oil tank or the water
injected when firing oil. The plant draws down a tagged stock only in hours on
that fuel. Each hour of output spends a permit hour on either fuel.

## Determinism

There are no dice anywhere in the runtime. Replaying a stored episode log
through the published scoring function reproduces the stored score exactly, and
anyone can run that replay from the log download on any settled episode.

Forecasts that mislead you are data compiled with a documented error model, not
randomness.

## What is modeled, and what is not

**Modeled:**

- hourly energy accounting on public price and load series, within the limits of
  the battery and the generator;
- the generator's permit hours, fuel price series, fuel supply options, second
  fuel, and stocks;
- the grid's import limit and its forecasts;
- observation outages, announced or silent;
- six event types (conservation appeals, absorption appeals, curtailment orders,
  notices, flow orders, and emergency orders), with their credits and measured
  delivery;
- two commitments, which are nominations and demand response.

[The Design Interview](The-Design-Interview) gives each mechanic's field and
rule.

A scenario's provenance states whether each series is public data, real or
synthetic, or a set of numbers written by hand.

**Not modeled:** power flow, voltage, frequency, ramp rates, battery
degradation, temperature, and the rest of the grid's machinery.

The posture is believable, not certified. Every pack names its source data and
the derivations applied, and the settlement says plainly where its numbers stop
seeing.

Anything added to the engine extends that list or falsifies it.

## Where the maximum comes from

Starred scenarios carry an optimum solved offline by exact optimization, then
replayed through this same engine to the penny before publication. Your gap to
that line is measured against the true best play, not against other players.

Where no optimum can be certified, the scenario says so and awards no stars.

## Why you cannot edit the engine here

This file is generated. One copy of the engine governs every scored episode
everywhere, and a second copy that drifted would let a pack pass its gate on
your machine and score differently at the venue, silently.

If the engine is wrong, send a scenario that demonstrates it, or an issue. See [Hydration](Hydration).
