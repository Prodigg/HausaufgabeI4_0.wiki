# Welcome to the HausaufgabeI4_0 wiki!

This wiki details all aspects of the HausaufgabeI4_0 project. It serves as its main documentation for the code that runns on the PLC.

This documentation is outlining the programming side of the project. Diagrams are selfmade with the help of [mermaid](https://mermaid.js.org/). 

The documentation of classes are in UML (Unified Modeling Language) Here a link for an explanation of UML class diagrams: [UML class diagrams](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-class-diagram-tutorial/).

The reposetory for the ARDevice configuration file can be found in [this repsosetiory](https://github.com/Prodigg/SwissskillsARServer). 

## Dependancies

- TwinCAT Standart: 4026.13.0
- TE2000: Engineering 14.2.13
- TF1800: Runtime 1.0.3
- TF2000: Runtime 14.2.4
- TF6701: Engineering 3.5.3
- TF6770: Engineering 3.5.3
- TF8020: 1.0.4

These are the dependanies for running / dispalying the code on a PC. They are downloaded thrugh the Packet Manager.

## Licenses
 
- TC1200: TC3 PLC
- TF1800: TC3 PLC-HMI
- TF1810: TC3 PLC-HMI Web
- TF2000: TC3 HMI Server
- TF2020: TC3 HMI Clients Pack 3
- TF2060: TC3 HMI Targets Pack 3
- TF6701: TC3 IoT Communication (MQTT)
- TF8040: TC3 Building Automation

All the Licenses are Trial licanses that are valid for a week before they are renewed. 

## Ports

On the PLC, there are various web applications, each assigned to a specific port. Below is a brief overview of the most important ports.

|Port|Purpose|
|-|-|
|2020|This is the port for accessing the HMI of the PLC|
|1880|This is the Node-RED server|
|8000|This is the file server for accessing the files for the AR device|