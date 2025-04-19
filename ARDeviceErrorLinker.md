# Overview

It acts as a interface between the ARDeviceAPI and ErrorSystem. 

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

ErrorSystemLinker gets status of the errors thrugh the EventLogger. It writes the status of the errors into a callBack variable (this is a pointer to a bool). 

To register the links the `ARDeviceErrorSystemLinkerInitialiser` function is used. 