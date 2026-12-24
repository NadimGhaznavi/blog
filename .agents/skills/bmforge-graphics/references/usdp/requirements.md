# A use case gives the system a purpose

[Our Unified Process](../usdp.md)

“Move the Save button” sounds precise. “The driver went to the wrong
place because I couldn't change the collection” tells us why someone
cares. Neither settles whether a dispatcher can change the route after
the driver leaves.

## Actor

An actor is a role outside the system whose interaction matters to the
outcome. A person may dispatch today and drive tomorrow. An external
booking service can also be an actor. The choice of system boundary
matters. The driver participates in the delivery business. A scheduling
application only knows about departure through some interaction.

A **business model** explains how people and systems get the work done.
A **domain model** gives names and relationships to things in that world.
A route groups collections. Departure is an event in the life of a route.
When the architect and agent use “departure” differently, a sentence in
the project glossary can save an entire redesign.

## Use case

A use case brings together the ways an actor pursues a goal across that
boundary. In our fictional **UC-07 · Reschedule a collection**, a dispatcher
chooses a collection and proposes a time. The system accepts it and makes
the new time available to dispatcher and driver. An important alternative
is that the route has already started. The dispatcher deserves an
explanation and the driver must be able to rely on the agreed schedule.

## Scenario

One path makes the general rule concrete. The dispatcher reads 09:00.
The driver records departure. The dispatcher submits 10:00. Which time
should either of them see on reopening the collection?

There are two credible policies. A recorded departure could freeze the
schedule, or the driver could be asked to acknowledge a late change.
They serve different businesses. In this example the architect chose
the first in **D-04**. That choice creates a refusal path in UC-07.
The second would give the driver a new responsibility.

## Conditions

A **precondition** describes what the use case assumes on entry. Here
the collection exists. A **postcondition** describes the state after a
particular outcome. After refusal, the accepted time remains 09:00.
An **invariant** survives all relevant paths. Under D-04 the accepted
schedule of a departed route is fixed. Making “route stays open” a
precondition would hide the very event we need to understand.

## Supplementary requirement

Some constraints reach across goals. A requirement that all clients
work over a particular network constrains viewing and editing alike.
A deadline needs a meaningful start event, end event and operating
conditions before anyone can evaluate it. A specific interaction can
also have its own special requirement.

Several goals may **include** the same required behaviour. An **extension**
can describe additional behaviour at a named point in a complete base
use case. Often a sentence about an alternative is enough. The value of
separating behaviour lies in what becomes easier to understand or change.

[Analysis](analysis.md) explains why a rule about routes matters to a
request about one collection. [Testing](testing.md) turns the difference
between two plausible policies into something a person can observe.
