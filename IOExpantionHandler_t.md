# Purpose 
The IOExpantionHandler is the main object for handeling communication between the PLC and [IMPACT67 Pro EC DIO8 IO8 M12L 5P](https://shop.murrelektronik.com/en/I-O-Systems/Impact67/IMPACT67-Pro-EC-DIO8-IOL8-M12L-5P-54632.html). 

The IOExpantion (short for [IMPACT67 Pro EC DIO8 IO8 M12L 5P](https://shop.murrelektronik.com/en/I-O-Systems/Impact67/IMPACT67-Pro-EC-DIO8-IOL8-M12L-5P-54632.html)) is the main IO Device appart from the EtherCAT IO-Cards from Beckhoff. 

# Overview

The following diagram displays how the IOExpantionHandler_t is implemented: 

```mermaid
classDiagram
    class IOExpantionHandler_t {
      -callCallback(...) bool
      +comUpdate(...) bool
      -convertByteBit(...) bool 
      -extractSensorBit(...) bool
      -genMessageDescription(...) IOExpantionMessageDescriptor_t
      +getActor(actorID : actorID_t) bool
      -getMessage(...) bool
      -getNextMessageIndex(...) bool
      +getSensorStatus(...) bool
      -isMesDesEqual(...) bool
      -isNewMessageAvalable(...) bool
      +setActor(...) bool
      -setActorBit(...) bool
      +subscribe(...) bool 
      +unsubscribe(...) bool
    } 
```

## Sensors

For interfacing with actors on the IOExpantion the `IOExpantionHandler_t.setActor(...)` and `IOExpantionHandler_t.getActor(...)` may be used. 

For interfacing with sensors on the IOExpantion the `IOExpantion_t.getSensor(...)` may be used. 

## Communication

To get error messages from the IOExpantion the functions `IOExpantionHandler_t.subscribe(...)` may be used. With this function antoer part of the programm can subscribe to an specific message. If the message specified in the subscribe call is recived, the variable for the callback is set. 

To unsubscribe use the `IOExpantionHandler_t.unsubscribe(...)` function and specify the callback variable for the callback to remove.

### Identification of a message

To identify a message only part of the message to subscribe to should be specified. A message lookes like the following: 

```mermaid
---
title: "IOExpantion Message"
---

packet-beta
    0-31: "DiagCode"
    32-47: "Flags"
    48-63: "TextID"
    64-127: "Timestamp"
    128-143: "Flags Param 1" 
    144-159: "Param 1 (variable size)"
```

The number of arguments depends of the type of message.

To identify the messages we use the `DiagCode` and the `TextID`.


# Internal

## Bit manipulations

For setting the bits in the IOExpantion we use a bit of bitshifting. 

For setting the bits the following code is used: 

```TwinCat3
tmpByte := (NOT SHL(1, offset)) AND byteVal^;
byteVal^ := TO_BYTE(SHL(TO_INT(value), offset)) OR tmpByte;
``` 

For getting a bit following code is used: 

```TwinCat3
convertByteBit := TO_BOOL(( byteVal AND (SHL(1, offset ))));
``` 

## comunication 

To read and check the messages from the IOExpantion we use following statemachine: 

```mermaid
stateDiagram-v2

    state if_state <<choice>>
    state if_state2 <<choice>>
    state "Read Newest Message Index" as ReadNewestMessageIndex
    state "Read Message" as ReadMessage
    [*] --> ReadNewestMessageIndex
    ReadNewestMessageIndex --> if_state
    note left of if_state : lastMessage = newestMessage
    if_state --> ReadNewestMessageIndex: yes
    if_state --> ReadMessage: no
    ReadMessage --> if_state2
    note left of if_state2 : lastMessage = newestMessage
    if_state2 --> ReadMessage: no
    if_state2 --> [*]: yes
```

