# eMeter Vorto

This <a href="https://github.com/SENSIDL-PROJECT/SensIDL/tree/master/code/examples/de.fzi.sensidl.example.emeter.vorto">example</a> is an implementation of the eMeter example as Vorto Information Model.

<b>Please note:</b> After importing this example in your eclipse workspace creating a "mappings" folder in the root directory of the project is necessary for Vorto to generate any code.

## Component mappings

| SensIDL        | Vorto         |
| :------------- | :------------- |
| sensorInterface eMeter | functionblock EMeter |  
| dataSet Conductor | event Conductor |  
| subDataSet Info | mandatory info | 
| nonMeasurementData recordType | mandatory recordType |  
| measurementData recordType | mandatory recordType |  
| measurementData voltage | mandatory voltage |  
| measurementData current | mandatory current |  
| measurementData power | mandatory power |  
| measurementData powerFactor | mandatory powerFactor |  
| measurementData identicator | mandatory identicator |  
| dataSet NeutralConductor | event NeutralConductor |  
| subDataSet Info | mandatory info | 
| nonMeasurementData recordType | mandatory recordType |  
| measurementData current | mandatory current |  
| measurementData powerFactor  | mandatory powerFactor |  
| dataSet Energy | event Energy |  
| subDataSet Info | mandatory info | 
| nonMeasurementData recordType | mandatory recordType |  
| measurementData l1 | mandatory l1 |  
| measurementData l2 | mandatory l2 |  
| measurementData l2 | mandatory l2 |
| dataSet Info | event Info |  
| nonMeasurementData deviceType | mandatory deviceType |  

## Type mappings

| SensIDL        | Vorto         |
| :------------- | :------------- |
| UINT8  | byte |  
| INT16 | short |  
| FLOAT | float |  
| dataSet Info | entity Info |  