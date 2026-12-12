Status: Draft v0.1 - Not Baselined

# System Description

Avionics Altitude Cutoff (AAC) is an avionics system with no real-world use designed to learn how to setup a pipeline that starts from a running instance of X-Plane, giving sensors data to a C program and giving commands back to X-Plane. 

Its action on a successful activation (meaning the system has triggered and is in the TRIGGERED state) is to cutoff the engine of a Cirrus SR22, via pulling the mixture control all the way out to idle cut-off, after the Indicated Barometric Altitude reads a configurable altitude value (default value is 10,000 Feet). The action of cutting off the engine at the indicated altitude represents a strong visual confirmation that the system triggered, but is inherently only useful in this learning and simulated environment.

The AAC (Avionics Altitude Cutoff) System is a C program running as a separate process alongside X-Plane that receives sensor data via UDP (20 Hz), processes them, and on a successful activation sends a command to set the mixture control to the cut-off value. 

The architecture of the program is split in:

* Core Code: MISRA compliant code that gets a plain struct with readings such as altitude, fuel flow, validity flag and a timestamp. 
* Glue Code: opens the socket, receives the bytes, timestamps, sends commands back to X-Plane.
* Parser: MISRA compliant code that parses the X-Plane's packet format and gives it to the Core.

The idea behind the split is that the Core knows the aircraft, the Parser knows the wire format, and the Glue knows the OS.

# System State

The AAC can be at any given time in one of five states:

* OFF: the system is inactive and does nothing. This is the state the system starts in.
* ARMED: the pilot has enabled it and has set an altitude threshold after which the AAC should go in the TRIGGERED state. The system is monitoring the altitude but hasn't acted yet. System is said to be "armed and monitoring".
* TRIGGERED: the threshold was reached, and the cut is commanded. In this state, the System monitors the engine readings in order to confirm the cut off or to alert the Pilot that the cutoff failed.
* CONFIRMED: the system has determined that engine has been cutoff.
* FAILED: the system determined it could not safely carry out its purpose (due to bad data, possible lost link with sensor readings or inability to confirm the cutoff), it does nothing more, alerts the pilot and stays in the FAILED state until the pilot manually shuts off the whole system.

# System State Transitions

The possible System State Transitions are nine:

OFF->ARMED
ARMED->OFF
ARMED->FAILED
ARMED->TRIGGERED
TRIGGERED->CONFIRMED
TRIGGERED->FAILED
TRIGGERED->OFF
CONFIRMED->OFF
FAILED->OFF

State Transitions are possible by two means:

* Pilot Action: the Pilot physically interacts with the System itself.
* System Action: the System determines that it is time to change state and performs the transition.

1. OFF->ARMED

One possible condition that can lead to this transition. 

1.1 Pilot Action: the Pilot configures and confirms the threshold for the Indicated Barometric Altitude at which the engine cutoff shall happen and activates the system.

2. ARMED->OFF

One possible condition that can lead to this transition.

2.1 Pilot Action: the Pilot physically interacts with the System and switches the System off.

3. ARMED->FAILED

Two possible conditions that can lead to this transition.

3.1 System Action: the System determines the Indicated Barometric Altitude sensor readings are invalid and not trustworthy. This can happen when data stays invalid (rate check against the aircraft, NaN reading, frozen altitude) and is checked via a leaky bucket. A bad reading adds +3, and a good reading subtracts only 1, down to a floor of 0. At a threshold of ≥ 12, the System is transitioned to the FAILED state.

3.2 System Action: the System stops receiving any Indicated Barometric Altitude sensor reading in over 2.5 seconds from the last reading's timestamp. The System assumes the link is lost and goes in the FAILED state.

4. ARMED->TRIGGERED

One possible condition that can lead to this transition.

4.1 System Action: the System determines the Indicated Barometric Altitude reading has reached the threshold the Pilot has configured and confirmed during the OFF->ARMED transition over a defined number of consecutive valid readings (5 samples). The System issues a command to move the mixture control all the way out to idle cut-off to switch off the engine.

5. TRIGGERED->CONFIRMED

One possible condition that can lead to this transition.

5.1 System Action: the System determines that the engine has been successfully cut off by reading the Fuel Flow indicator and making sure its value reads less than 1GPH.

6. TRIGGERED->FAILED

One possible condition that can lead to this transition.

6.1 System Action: if in a time window of 3 seconds from the switch to the TRIGGERED state the transition to TRIGGERED->CONFIRMED doesn't happen, the System determines that the engine cutoff procedure failed and the System switches to the FAILED state.

7. TRIGGERED->OFF

One possible condition that can lead to this transition.

7.1 Pilot Action: the Pilot physically interacts with the System and switches the System off.

8. CONFIRMED->OFF

One possible condition that can lead to this transition.

8.1 Pilot Action: the Pilot physically interacts with the System and switches the System off.

9. FAILED->OFF

One possible condition that can lead to this transition.

9.1 Pilot Action: the Pilot physically interacts with the System and switches the System off.