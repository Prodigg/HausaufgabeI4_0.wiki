# prupose

The Actor moving timeout is a watchdog that will detect, when the Actor is movment is takeing to long.

# class diagram

In the Diagram bellow is documentet how the Actor Moving Timeout works.
The diagram schows classes from PLC libaries, these aren't documented here because these documentations are avalable on the beckhoff infosys. Parameters are also not showed here in full extent for readabillity. 


```mermaid
classDiagram
    GenericErrorWatchdog_t "1" --* "1" TON
    GenericErrorWatchdog_t "1" --* "1" TcAlarm
    ActorMovingTimeoutEx_t "1" --* "1" GenericErrorWatchdog_t 
    ActorMovingTimeoutManager_t "1" --* "1..*" ActorMovingTimeoutEx_t
    ActorMovingTimeoutManager_t "1" --* "1" TcMessage
    ErrorManager_t "1" --* "1" ActorMovingTimeoutManager_t

    class ErrorManager_t{

    }
    class ActorMovingTimeoutManager_t{
        clear() bool
        confirmAll() bool
        register() bool
        resetAll() bool
        update() bool
    }
    class GenericErrorWatchdog_t{
      +confirm()
      +register()
      +restet()
      +update()
    }
    note for TcAlarm "From Tc3_EventLogger"
    class TcAlarm{
       
    }
    note for TcMessage "From Tc3_EventLogger"
    class TcMessage{
   
    }
    note for TON "From Tc2_Standard"
    class TON{
        
    }
   
    class ActorMovingTimeoutEx_t{
         <<struct>> 
        ActorMovingTimeout : ActorMovingTimeout_t
        sensorPtr1 : POINTER TO BOOL
        sensorPtr2 : POINTER TO BOOL
        sensorPtr3 : POINTER TO BOOL
    }
```

The ActorMovingTimeoutManager is for managing the error objects. From there the ActorMovingTimeoutManager is managed by the ErrorManager.