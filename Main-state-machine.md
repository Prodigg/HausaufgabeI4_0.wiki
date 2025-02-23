# Outline of the state machine
 
The Main state machine is controlling the mashine in automatic mode.
This diagram bellow shows how the state machine works. 

```mermaid
stateDiagram-v2
    

    [*] --> RotateTable(M2)
    state if_state <<choice>>
    note right of if_state : This checks if a workpice is on the rotary table
    RotateTable(M2)  --> if_state: B13 true
    if_state --> RotateTable(M2): B12 false
    if_state --> GripperDown(Y8): B12 true

    GripperDown(Y8) --> GripperClose(Y9): wait 1s
    GripperClose(Y9) --> GripperUp(Y8): wait 1s
    GripperUp(Y8) --> GripperLeft(Y10): wait 1s
    GripperLeft(Y10) --> GripperDownLeft(Y8): B16 true
    GripperDownLeft(Y8) --> GripperOpen(Y9): wait 1s
    GripperOpen(Y9) --> GripperUpLeft(Y8): wait 1s
    GripperUpLeft(Y8) --> GripperRight(Y10): wait 1s
    GripperRight(Y10) --> Y10Out: B17 true
    GripperRight(Y10) --> conveyorBeltStart(M1): B7 true
    Y10Out --> conveyorBeltStart(M1): wait 0.5s
    conveyorBeltStart(M1) --> Y1Back: B7 true

    state if_state2 <<choice>>
    Y1Back --> if_state2
    note right of if_state2: checks in witch containers the workpice goes
    
    if_state2 --> Y2Out: B8 false, B5 false
    Y2Out --> conveyorBeltStop: B5 true
    
    if_state2 --> Y3Out: B8 true, B5 false
    Y3Out --> conveyorBeltStop: B5 true

    if_state2 --> conveyorBeltStop: B5true and wait 10s

```

# implemntation

The statemachine follows loosly a behavual desing pattern called state. But instead of objects for imnplementing a state it implements it with a private method in the  mainStateMachine class. This implementation provides the pros of the desing pattern without being overkill in the implementation. Below is a diagram of the mainStateMachine: 

```mermaid
classDiagram
    class mainStateMachine{
      -mainStateMachineStatus_t stateMachineStatus
      -bool isSateMachineOn
      +update() bool
      +startStateMachine() bool
      +stopStateMachine() bool
      +getIsStateMachineOn() bool
      +getStateMachineStatus() string

      -convayorbeltStop() bool
      -convayorbeltStart() bool
      -GripperClose() bool
      -GripperDown() bool
      -GripperDownLeft() bool
      -GripperLeft() bool
      -GripperOpen() bool
      -GripperRight() bool
      -GripperUp() bool
      -GripperUpLeft())bool
      -RotateTable() bool
      -Y10Back() bool
      -Y10Out() bool
      -Y2Out() bool
      -Y3Out() bool
    }

```

All private functions that are private are implementation of a state. The caller diagram for the functions looks like this: 

```mermaid
flowchart LR
    u[update] --> convayorbeltStop
    u --> convayorbeltStart
    u --> GripperClose
    u --> GripperDown
    u --> GripperDownLeft
    u --> GripperDownLeft
    u --> GripperLeft
    u --> GripperOpen
    u --> GripperRight
    u --> GripperUp
    u --> GripperUpLeft
    u --> RotateTable
    u --> Y10Back
    u --> Y10Out
    u --> Y2Out
    u --> Y3Out
```
