# The Engine

The engine is deterministic bookkeeping. Each simulated hour you commit three
numbers, the engine resolves them by fixed rules, and the same commitments
always produce the same day.

**This page states those rules completely. Anything not stated here is not in
the model.**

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

**Where the loss is booked is a convention, and it is load-bearing.** The engine
books the whole round trip against filling rather than splitting the square root
of efficiency across both legs. Either is defensible as long as the product is
right and the choice is stated. Booking it on one leg keeps the optimizer's
constraints linear, which is what allows an exact solver to certify optima.
Changing the convention would change every certified optimum and break replay
for every stored episode.

## Money

The hour's bill is grid energy at the hour's price, plus generator fuel at its
stated cost, plus SLA refunds for every megawatt-hour of customer load you shed,
minus any conservation credit you earned.

On scenarios where the grid answers back, the price you pay also moves with your
own deviation from nominal draw.

## Permit hours

The generator permit counts hours of use, not energy. Running 1 MW for an hour
consumes a full permit hour, the same as running the whole unit.

That is how real run-hour permits work, and it is what creates the timing
decision the scenario teaches. Spend permit hours where prices peak.

## Determinism

There are no dice anywhere in the runtime. Replaying a stored episode log
through the published scoring function reproduces the stored score exactly, and
anyone can run that replay from the log download on any settled episode.

Forecasts that mislead you are data compiled with a documented error model, not
randomness.

## What is modeled, and what is not

**Modeled:** hourly energy accounting on real public price and load series,
conservation appeals and curtailment orders with credits and measured delivery,
battery and generator limits, and a certified maximum score where one can be
proven.

**Not modeled:** power flow, voltage, frequency, ramp rates, battery
degradation, temperature, and the rest of the grid's machinery.

The posture is believable, not certified. Every pack names its source data and
the derivations applied, and the settlement says plainly where its numbers stop
seeing.

**That list is a commitment, not a disclaimer.** It is the checkable form of
"believable, not certified." Anything added to the engine has to extend the list
or falsify it, and a proposal that quietly makes the list wrong is a proposal to
be refused.

## Where the maximum comes from

Starred scenarios carry an optimum solved offline by exact optimization, then
replayed through this same engine to the penny before publication. Your gap to
that line is measured against the true best play, not against other players.

Where no optimum can be certified, the scenario says so and awards no stars.

## Why you cannot edit the engine here

This file is generated. One copy of the engine governs every scored episode
everywhere, and a second copy that drifted would let a pack pass its gate on
your machine and score differently at the venue. The failure would be silent,
which is the worst kind.

If the engine is wrong, the right contribution is a scenario that demonstrates
it, or an issue that argues it. See [Hydration](Hydration).
