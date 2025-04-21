# Overview

This class controls the status lamps (-75P1, -75P2, -75P3). It acts as an interface for controlling the `SignalStatusLampComponent_t`.

# Class Diagram

```mermaid
classDiagram
class StatusSignalLamp_t{
  +setStatus(...)
  +update()
}
class SingnalStatusLampComponent_t{
  +setStatus(...)
  +update()
}
StatusSignalLamp_t "1" --* "3" SingnalStatusLampComponent_t
``` 

# Implementation

The `StatusSignalLamp_t` is used for coordinating a defined status that is displayed to the user.
The `SignalStatusLampComponent_t` provides functionality, such as blinking, to the individual lamps.

This model of abstraction (`StatusSignalLamp_t`) has the advantage that the program never displays confusing information to the user under any circumstances.


