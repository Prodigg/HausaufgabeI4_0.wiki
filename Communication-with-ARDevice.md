# Overview

The ARDevice is a device running the Festo Didactic AR app. This app communicates via WebSocket with a Node-RED application hosted on a PLC. The Node-RED application communicates with the PLC via MQTT. The MQTT broker is also running on the PLC. This communication is illustrated in the diagram below:

```mermaid
flowchart LR
    ARDevice -->|websocket| NodeRed
    NodeRed -->|MQTT| PLC
```

In this communication chain, the data isn't transformed in any way, which makes expanding and programming easier—unlike with OPC UA.

# Implemenmtation

The PLC uses the [MQTT IoT libary from Beckhoff](https://www.beckhoff.com/de-ch/produkte/automation/twincat/tfxxxx-twincat-3-functions/tf6xxx-connectivity/tf6701.html). 

To implement the library, a parent class is used that inherits behavior from the class provided by the library. In this code, the callback method is used, as no buffer is required.

```mermaid
classDiagram
    ARCommunicationMQTT_t *-- ARCommunicationMQTTExtention_t
    ARCommunicationMQTTExtention_t <|.. FB_IotMqttClient

    ARDeviceAPI_t *-- ARCommunicationMQTT_t
    ARDeviceAPI_t *-- pulseSignalGenerator_t
    ARDeviceAPI_t *-- WSJSONStringBuilder_t

    class ARCommunicationMQTT_t{
        +getConnectionStatus() bool
        +getLastMessage() STRING 
        +newMessageAvalable() bool
        +sendNewMessage() bool
        +update() bool
    }

    class ARCommunicationMQTTExtention_t{
        -bool _newMessageAvalable
        -STRING sTopicRcv
        -STRING sPayloadRcv

        +getPayload()
        +OnMqttMessage()
    }

    class FB_IotMqttClient {
        +OnMqttMessage()* 
        +Execute()
        +Publish()
        +Subscribe()
        +Unsubscribe()
        +ActivateExponentialBackoff()
        +DeactivateExponentialBackoff()
        +GetTimeSinceLastBrokerMessage()

        +STRING sClientId
        +STRING sHostName 
        +UINT nHostPort
        +STRING sTopicPrefix
        +UINT nKeepAlive 
        +STRING sUserName
        +STRING sUserPassword
        +ST_IotMqttWill stWill   
        +ST_IotMqttTls stTLS 
        +I_IotMqttMessageQueue ipMessageQueue
    }

    class pulseSignalGenerator_t {
        +update() bool
        +bool signal
        +UINT durrationBetweenSignals
    }

    class ARDeviceAPI_t {
        -checkKeyValue() bool
        -ConvrtToBool() bool
        -deconstructMessage() bool
        -detectNewState() bool
        -sendData() bool
        +update() bool
    }

    class WSJSONStringBuilder_t {
        +addAttributeBool(string key, bool value) bool
        +addAttributeString(string key, string value) bool 
        +addAttributeINT(string key, int value) bool
        +build() string
        +clear() bool
        -formateAttribute(string key, string value) string
        -formateAttributeInt(string key, int value) string
    }
```

As seen above, the ARDeviceAPI_t is the class where the other components of the TwinCAT 3 program interact with the ARDevice. With this structure, each class and function has a clear responsibility. The ARDeviceAPI_t is then instantiated in the main function of the program and is passed to other systems via a pointer.

## WSJSONStringBuilder_t

The `WSJSONStringBuilder_t` builds the JSON requests and follows the [Factory Design Pattern](https://refactoring.guru/design-patterns/factory-method). This allows for easy extension of the values sent to the ARDevice.

## pulseSignalGeneratior_t

The pulseSignalGenerator_t generates a one-cycle signal with a specified pulse. This is used to resend the data every 10 seconds if the ARDevice loses connection or a packet is dropped. This also ensures that the data is guaranteed to be accurate every 10 seconds.

