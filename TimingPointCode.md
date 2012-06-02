TimingPointCode
======

Timingpointcodes are a unique identifier for a single bus stop (sign). Most bus stops have two or more timingpointcodes, one one each side of the road. There are also timing points which are not a bus stop, for example bridge operators and virtual points.
A timingpoint is a string with 10 characters composed out of numbers, make sure to not mix this up as there are timingpointcodes starting with zero's.

Get a list of available TimingPointCodes
-----------------
* `GET /tpc/` will return all all the timingpoints processed within the uptime of the API. Timingpointcodes in this list are request-able via the requests below. The value of the timingpoint key indicates the amount of passes stored.

```json

```

