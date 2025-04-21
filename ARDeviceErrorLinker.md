# Overview

It acts as an interface between the ARDeviceAPI and the ErrorSystem.

# Class Diagram

```mermaid
classDiagram
class ARDeviceErrorSystemLinker_t {
  +update()
  +clear()
  +register(...)
}
```
# Technical Implementation

`ErrorSystemLinker` gets the status of the errors through the `EventLogger`. It writes the status of the errors into a callback variable (this is a pointer to a `bool`).

To register the links, the `ARDeviceErrorSystemLinkerInitialiser` function is used.