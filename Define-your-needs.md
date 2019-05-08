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
### Example 1: 3 partners, share subset of parameters

##### Setting
Context:
* The mission is the operation of a science satellite

Members:
* Agency A is operating the satellite
* Agency B has provided the instrument and is interested by the telemetry and alert of the payload
* Agency C has provded the platform and is interested by the platform telemetry and its alert

Assumptions and constrains:
* Agency B and C are not operating the satellite but monitor only.
* The packets and parameters provided by the satellite (and available from Agency A) are known and shared through an XTCE document, offline.
* Agency C is not allowed to access data from the payload.

#### Possible implementation

For Agencies B and C to request or subscribe to parameters, the MO Aggregation can be used. From all operations, only X and Y are usefull here.

Agency A will implement the provider part, and Agencies B and C the consumer part.

Since Agencies B and C are not allowed to see all parameters, an authentication should be defined. The Login Service is a good candidate to implement this. 

Since we only have 3 Agencies with one service only, there is no use of a Directory Service nor of a Configuration Service.

#### Related operational scenario

Agency A <> Agency B
1. B: Login to A, get an authid from A
2. <DEFINE USED SERVICE>