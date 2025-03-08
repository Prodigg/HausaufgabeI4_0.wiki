# prupose

The Actor moving timeout is a watchdog that will detect, when the Actor is movment is takeing to long.

# class diagram

In the Diagram bellow is documentet how the Actor Moving Timeout works.

```mermaid
classDiagram
    ActorMovingTimeout_t "1" --* "1" TON
    ActorMovingTimeout_t "1" --* "1" TcAlarm
    ActorMovingTimeoutEx_t "1" --* "1" ActorMovingTimeout_t 
    ActorMovingTimeoutManager_t "1" --* "1..*" ActorMovingTimeoutEx_t
    ActorMovingTimeoutManager_t "1" --* "1" TcMessage
    ErrorManager_t "1" --* "1" ActorMovingTimeoutManager_t

    class ErrorManager_t{

    }
    class ActorMovingTimeoutManager_t{
        
    }
    class ActorMovingTimeout_t{
      +confirm()
      +register()
      +restet()
      +update()
    }
    class TcAlarm{

    }
    class TcMessage{

    }
    class TON{
        +IN : BOOL
        +PT : TIME
        +Q : BOOL
        +ET : TIME
    }
   
    class ActorMovingTimeoutEx_t{
         <<struct>> 
        ActorMovingTimeout : ActorMovingTimeout_t
        sensorPtr1 : POINTER TO BOOL
        sensorPtr2 : POINTER TO BOOL
        sensorPtr3 : POINTER TO BOOL
    }

```

The ActorMovingTimeoutManager is for managing the objects. Form there the ActorMovingTimeoutManager is managed by the ErrorManager.