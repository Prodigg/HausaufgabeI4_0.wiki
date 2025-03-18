
# class diagram
```mermaid
classDiagram
    GenericErrorWatchdog_t "1" --* "1" TON
    GenericErrorWatchdog_t "1" --* "1" TcAlarm

    ActorMovingTimeoutEx_t "1" --* "1" GenericErrorWatchdog_t 
    ActorMovingTimeoutManager_t "1" --* "1..*" ActorMovingTimeoutEx_t
    ErrorManager_t "1" --* "1" ActorMovingTimeoutManager_t

    ActorStartMovingTimeoutEx_t "1" --* "1" GenericErrorWatchdog_t
    ActorStartMovingTimeoutManager_t "1" --* "1..*" ActorStartMovingTimeoutEx_t
    ErrorManager_t "1" --* "1" ActorStartMovingTimeoutManager_t

    PrimitiveWatchdogEx_t "1" --* "1" GenericErrorWatchdog_t
    PrimitiveWatchdogManager_t "1" --* "1..*" PrimitiveWatchdogEx_t
    ErrorManager_t "1" --* "1" PrimitiveWatchdogManager_t 

    IOExpantionMessageErrorHandler_t "1" --* "1..*" IOExpantionMessageErrorEx_t
    IOExpantionMessageErrorHandler_t "1" --* "1" PrimitiveWatchdogManager_t
    ErrorManager_t "1" --* "1" IOExpantionMessageErrorHandler_t
 
    class ErrorManager_t{
        +confirmAll() bool
        +hasError() bool
        +reset() bool
        +setIOExpantionHandler() bool
        +startErrors() bool
        +stopErrors() bool
        +update() bool
    }

    class ActorMovingTimeoutManager_t{
        +clear() bool
        +confirmAll() bool
        +hasError() bool
        +register() bool
        +resetAll() bool
        -resolveSensors() bool
        +setIOExpantionHandler() bool
        +update() bool
    }

    class GenericErrorWatchdog_t{
      +confirm() bool
      +isAlarmRased() bool
      +register() bool
      +restet() bool
      +update() bool
    }
    
    note for TcAlarm "From Tc3_EventLogger"
    class TcAlarm{
       
    }

    note for TON "From Tc2_Standard"
    class TON{
        
    }
   
    class ActorMovingTimeoutEx_t{
         <<struct>> 
        ActorMovingTimeout : GernericErrorWatchdog_t
        sensorPtr1 : POINTER TO BOOL
        sensorPtr2 : POINTER TO BOOL
        sensorPtr3 : POINTER TO BOOL
        sensorID1 : sensorID_t
        sensorID2 : sensorID_t
        sensorID3 : sensorID_t
    }

    class ActorStartMovingTimeoutEx_t {
         <<struct>> 
        ActorStartMovingTimeout : GernericErrorWatchdog_t
        expectedActorValue : BOOL
        sensorPtr : POINTER TO BOOL
        actorPtr : POINTER TO BOOL
        sensorID : sensorID_t
        actorID : actorID_t
    }

    class PrimitiveWatchdogEx_t {
         <<struct>> 
        primitiveWatchdog : GernericErrorWatchdog_t
        invert : BOOL
        sensorID : sensorID_t
        sensorPtr : POINTER TO BOOL
    }

    class IOExpantionMessageErrorEx_t {
         <<struct>> 
        isErrorActive : BOOL
        errorMessageCallback : BOOL
        clearMessageCallback : BOOL
    }

    class ActorStartMovingTimeoutManager_t {
        +clear() bool
        +confirmAll() bool
        +hasError() bool
        +register() bool
        +resetAll() bool
        -resolveWatchdogInput() bool
        +setIOExpantionHandler() bool
        +update() bool
    }

    class PrimitiveWatchdogManager_t {
        +clear() bool
        +confirmAll() bool
        +hasError() bool
        +register() bool
        +resetAll() bool
        -resolveWatchdogInput() bool
        +setIOExpantionHandler() bool
        +update() bool
    }

    class IOExpantionMessageErrorHandler_t {
        +clear() bool
        +confirmAll() bool
        +hasError() bool
        +register() bool
        +resetAll() bool
        -resolveWatchdogInput() bool
        +setIOExpantionHandler() bool
        +update() bool
    }
```