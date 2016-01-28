# SensorDataDescription

This element is the main entry to describe different data (sensor-data for instance) with SensIDL. The SensorDataDescription-element consists of zero or many DataSet-elements. 

## DataSet
The primary responsibility of the DataSet-element is to group severel Data-elements or (sub)DataSet-elements. This concept allows the user to create a nested structure of Data-elements. 

## Data
The already named Data-element is a abstract element and can be instantiated by the two concrete elements MeasurementData and NonMeasurementData.

### MeasurementData
The main use of MeasurementData is to represent data which was primarly measured by sensors. To describe a given data more percisely the MeasurementData-element contains additionally a unit-attribute. TO get a better intuition of the MeasurementData-element take a look at the <h ref="">eMeter example</h>  