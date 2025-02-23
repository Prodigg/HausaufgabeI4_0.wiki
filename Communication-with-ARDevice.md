# Overview

The ARDevice is a Tablet witch is running Festo Didactic AR app. This app communicates with websocket to a NodeRed application hosted on a PLC. The NodeRed application communicates via MQTT to the PLC. The MQTT broker is also running on the PLC. This Communication is illustrated in a diagram below: 

```mermaid
flowchart LR
    ARDevice -->|websocket| NodeRed
    NodeRed -->|MQTT| PLC
```

In this communication chain the data isn't changed in any way, this makes expanding and programming easier. In contrast to OPC UTA. 

# implemenmtation on PLC

The PLC uses the [MQTT IoT libary from Beckhoff](https://www.beckhoff.com/de-ch/produkte/automation/twincat/tfxxxx-twincat-3-functions/tf6xxx-connectivity/tf6701.html). 

To implement the libary a parrent class is used that inherates the behavure from the class providet from the libary. In this code the callback method is used. Because no buffer is needed. 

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

As seen above the ARDeviceAPI_t is the class where the other components of the TwinCAT 3 programm interact with the ARDevice. With this structure, there is a clear responabillity to all classes and function. The ARDeviceAPI_t is then instanciated in the main function of the programm and is handed to other systems with a pointer. 

## WSJSONStringBuilder_t

The WSJSONStringBuilder_t is building the JSON requests and is following the [Factory desing pattern](https://refactoring.guru/design-patterns/factory-method). This allows a easy extention of the values that are sent to the ARDevice.

## pulseSignalGeneratior_t

The pulseSignalGeneratior_t is generationg a one cycle signal in a specified pulse, this is for resending the data every 10 seconds, if the ARDevice has lost the connection or a packet has been dropped. This allsoenschures that data is garanteed to be accurate evry 10 seconds. 

