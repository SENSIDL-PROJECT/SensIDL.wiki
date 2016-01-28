# SensorDataDescription

This element is the main entry to describe different data (sensor-data for instance) with SensIDL. The SensorDataDescription-element consists of zero or many DataSet-elements. 

## DataSet
The primary responsibility of the DataSet-element is to group severel Data-elements or (sub)DataSet-elements. This concept allows the user to create a nested structure of Data-elements. 

## Data
The already named Data-element is a abstract element and can be instantiated by the two concrete elements MeasurementData and NonMeasurementData.

### MeasurementData
The main use of MeasurementData is to represent data which was primarly measured by sensors. To describe a given data more percisely the MeasurementData-element contains additionally a unit-attribute. To get a better intuition of the MeasurementData-element take a look at the <a href="https://github.com/SENSIDL-PROJECT/SensIDL/tree/master/code/examples/de.fzi.sensidl.example.emeter">eMeter example</a>. There exist also the possibility to adjust a given MeasurementData by a DataAdjustment which is explained below.

### NonMeasurementData
The NonMeasurementData-element can be used to specify data like variables or constants data. For example a sensor which measures a couple of things can be identified by an ID. Another example is the need of a counter which can be used by a sensor to calculate the throughput rate of packets or something else. Like said before there is the possibility to specify NonMeasurementData as constant data (e.g. identifier) or as variable data (e.g. counter). Both can optionally be initialized with values. The <a href="https://github.com/SENSIDL-PROJECT/SensIDL/tree/master/code/examples/de.fzi.sensidl.example.emeter">eMeter example</a> can help either to get a better understanding.   

## DataAdjustment
DataAdjustment is a abstract element which serves as central element for concrete adjustement elements like the DataConversion.

### DataConversion
DataConversion represents a concrete DataAdjustment and can additionally subdivided into the two conversions:
* **LinearDataConversion**: Represents a linear mapping. The element contains the attributes _scalingFactor_ and _offset_ which are necessary for the linear mapping.

* **LinearDataConversionWithInterval**:  The LinearDataConversionWithInterval-element represents also a linear mapping. The difference to the LinearDataConversion-element is the specification of two intervals. The user specifies an interval which is mapped to the other one.  