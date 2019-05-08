MO is not a all or nothing approach. Before trying to implement all our books, you should know your needs and focus on that.

## What is definitely needed?

Nothing is never definitely needed.

We think that it's worth having a MAL stack and at least one encoding and transport binding. Doing this will allow you to evolve, and change transports without having to rebuild everything. 

However it is also viable to see the MO services as a defined sequence of formated messages: instead of implementing a service having a REQ/REP operation, you can send a given formated message (the request) and expect to receive another given formated message afterwards (the response). 

Both approachs are valid and working. We believe one is more efficient than the other.

## Know your needs

Like for any other part of a mission, the first step is to analyze your mission and to derive needs. For example:
* How many partners will you collaborate with?
* What data are you planning to exchange?
* Are you going to share some operation management with your partners?

When the full analysis is done, you can pick the relevant bits from our standards.

## Examples
### Example 1: 3 partners, share subset of parameters and packets only

##### Setting
Context:
* The mission is the operation of a science satellite

Members:
* Agency A is operating the satellite
* Agency B has provided the instrument and is interested by the telemetry of the payload
* Agency C has provded the platform and is interested by the platform telemetry

Constrains:
* Agency B and C are not operating the satellite but monitor only.
* Agency C is not allowed to access data from the payload.

#### Implementation


