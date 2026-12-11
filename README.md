# Avionics-Altitude-Cutoff

As a starting point for Avionics & Flight Software, this is an Altitude Cutoff system that runs alongside X-Plane 12, gets sensor data from the aircraft and cuts off the engine when a configurable threshold altitude (ft) is reached and fails passive with annunciation on invalid data.

Its only purpose is learning to set up a pipeline X-Plane -> Sensors -> C -> commands back to X-Plane.

It’s built with a first look and approach at Reliable Software in general as well, with hard requirements written before any line of code, MISRA-Style C code, Verification (unit tests traced to each requirement, bad values, sensor failure), and Architecture Split so the core logic can be tested without X-Plane.
