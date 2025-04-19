# overview

The error system monitors activities of actors. The error system is build as a sub system and separated from the actor controllers.
The advantage of this is implementation is that control logic changes are not affecting the behavior of the error systemns wich improves the maintainebility of the system.

The error systems uses a public subscribe design pettern. The actor subscribes to the error system. By subscribing to the error system actors key variables (usually actors input and output parametres) are provided to the error system for error handling and processing. 
Specific conditions are used to tirgger an error which is resulting in a stop of the machine.  

The public subscribe implementaition utilizes pointers as a hook to provide access to the actors data. 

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

# watchdogs and timeouts

To trigger errors the machine uses watchdogs to detect, if the system is still running and if system conditions (implemented by actors) are in range of specified parameters. 
A watchdog is a timer which is conatantly reseted. If the timer is not reseted in an expected period of time, a timeout error is triggered. Additionally the wtachdock is checking if the provided parameters are meeting all specified conditions.


# Implementation Details 

The watchdog (`GenericErrorWatchdog_t`) is at the heart of the error system. It is the component that reports on errors. The `GenericErrorWatchdog_t` itself has a `register(...)` function, registering one error at a time. If `register` is called twice or more, the old parameters are overwritten. At this level, only the most basic functionalities are provided.

The class `ErrorManager_t` is responsible to manage all machine errors, which includes error initialization and providing an interfance to interact with t error system. Additionaly the watchdog provides an interface to the `ARDeviceErrorSystemLinker_t` which allows the AR system to directly read the events long and error messages for the AR visualization component. 

The classes `IOExpansionMessageErrorHandler_t`, `PrimitiveWatchdogManager_t`, `ActorStartMovingTimeoutManager_t`, `ActorMovingTimeoutManager_t` are used in the error manager to manage the different error types. Each of this classes are monitoring their specific variables.

Error parameters are stored in an array of structs. These structs (`PrimitiveWatchdogEx_t`, `ActorMovingTimeoutEx_t`, `ActorStartMovingTimeoutEx_t`) are containing the watchdog (`GenericErrorWatchdog_t`) as well.

