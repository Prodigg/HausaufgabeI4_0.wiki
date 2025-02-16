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

