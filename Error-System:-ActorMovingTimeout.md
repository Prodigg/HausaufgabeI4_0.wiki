# prupose

The Actor moving timeout is a watchdog that will detect, when the Actor is movment is takeing to long.

# class diagram

In the Diagram bellow is documentet how the Actor Moving Timeout works.

```mermaid
classDiagram
    ActorMovingTimeout "1" --* "1" TON
    ActorMovingTimeout "1" --* "1" TcAlarm
    ActorMovingTimeoutManager "1" --* "1..*" ActorMovingTimeout 
    ActorMovingTimeoutManager "1" --* "1" TcMessage
    ErrorManager "1" --* "1" ActorMovingTimeoutManager
    
    class ErrorManager{

    }
    class ActorMovingTimeoutManager{
        
    }
    class ActorMovingTimeout{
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

```

The ActorMovingTimeoutManager is for managing the objects. Form there the ActorMovingTimeoutManager is managed by the ErrorManager.