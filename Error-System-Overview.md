# overview

The error system is responsible for monitoring all activities of the actors. It is a fully detached system from the code that controls the actors. Therefore, a malfunction in the code that controls the actors won't interfere with the machine's ability to detect problems.

Another advantage of this approach is that changes in the control logic of the actors won't affect the behavior of the error reporting systems.

These systems hook into strategic variables (mostly output and input variables for actors) to monitor the behavior of the actors. When a certain condition is met, an error will be triggered, causing the machine to stop.

To hook into the variables pointers are used.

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

The machine uses a watchdog and timeout system for each error. For the next part, it is important to understand how watchdogs work.

A watchdog is, simply put, a timer that is constantly reset (fed). When a watchdog isn't reset (fed) after a certain amount of time, a timeout is triggered.

# Explination

The `ErrorManager_t` is a class for managing all errors. It is responsible for initializing all errors and provides interfaces for the rest of the program to interact with the error system. However, there is an exception: a system that hooks itself in and listens for errors directly in the `EventLogger`, thereby bypassing the `ErrorManager_t`. This system is the `ARDeviceErrorSystemLinker_t`, which is responsible for passing the state of errors to the AR device.

The classes that are below the `ErrorManager_t` (`IOExpansionMessageErrorHandler_t`, `PrimitiveWatchdogManager_t`, `ActorStartMovingTimeoutManager_t`, `ActorMovingTimeoutManager_t`) are the managers for each error type. These monitor the state of the variables they are assigned to. These managers feed watchdogs if certain conditions are met.

The parameters for determining whether a watchdog is fed, as well as the watchdog itself, are stored in an array of structs. These structs (`PrimitiveWatchdogEx_t`, `ActorMovingTimeoutEx_t`, `ActorStartMovingTimeoutEx_t`) contain the watchdog (`GenericErrorWatchdog_t`).

The watchdog (`GenericErrorWatchdog_t`) is at the heart of the error system—it is the component that will report an error. The `GenericErrorWatchdog_t` itself has a `register(...)` function, but it may only register one error at a time. If `register` is called twice or more, the old parameters are overwritten. At this level, only the most basic functionalities are provided.