# Purpose 
The IOExpansionHandler is the main object for handling communication between the PLC and the [IMPACT67 Pro EC DIO8 IO8 M12L 5P](https://shop.murrelektronik.com/en/I-O-Systems/Impact67/IMPACT67-Pro-EC-DIO8-IOL8-M12L-5P-54632.html).

The IOExpansion (short for [IMPACT67 Pro EC DIO8 IO8 M12L 5P](https://shop.murrelektronik.com/en/I-O-Systems/Impact67/IMPACT67-Pro-EC-DIO8-IOL8-M12L-5P-54632.html)) is the main IO device, apart from the EtherCAT IO cards from Beckhoff.

# Overview

The following diagram displays how the IOExpansionHandler_t is implemented:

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

To interface with actors on the IOExpansion, the `IOExpansionHandler_t.setActor(...)` and `IOExpansionHandler_t.getActor(...)` methods may be used.

To interface with sensors on the IOExpansion, the `IOExpansion_t.getSensor(...)` method may be used.

<!-- ## Communication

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
-->

#Read And Write Bits

To set the bits in the IOExpansion, we use bit shifting.

The following code is used to set the bits:

```TwinCat3
tmpByte := (NOT SHL(1, offset)) AND byteVal^;
byteVal^ := TO_BYTE(SHL(TO_INT(value), offset)) OR tmpByte;
``` 

The following code is used to get a bit:

```TwinCat3
convertByteBit := TO_BOOL(( byteVal AND (SHL(1, offset ))));
``` 