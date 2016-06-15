# SensorDataDescription

This element is the main entry to define different data structures with SensIDL. The SensorDataDescription element consists of zero or many DataSet elements. 

## DataSet
The primary responsibility of the DataSet element is to group several Data elements or (sub)DataSet elements. This concept allows the user to create a nested structure of Data elements. 

## Data
The already named Data element is an abstract element and can be instantiated by the two concrete elements MeasurementData and NonMeasurementData.

### MeasurementData
The main use of MeasurementData is to represent data which was primarily measured and collected by sensors. To describe a given data more precisely the MeasurementData element contains additionally a unit attribute. To get a better intuition of the MeasurementData element take a look at the <a href="https://github.com/SENSIDL-PROJECT/SensIDL/tree/master/code/examples/de.fzi.sensidl.example.emeter">eMeter example</a>. There exist also the possibility to adjust a given MeasurementData by a DataAdjustment element which is explained below.

### NonMeasurementData
The NonMeasurementData element can be used to specify variable or constant data, that are not collected by the sensors, but are a part of the data structure that is to be transmitted. For example a sensor which measures a couple of things can be identified by an ID. Another example is the need of a counter which can be used by a sensor to calculate e.g. the throughput rate of packets. There is the possibility to specify NonMeasurementData as constant data (e.g. identifier) or as variable data (e.g. counter). Both can optionally be initialized with values. The <a href="https://github.com/SENSIDL-PROJECT/SensIDL/tree/master/code/examples/de.fzi.sensidl.example.emeter">eMeter example</a> can help to get a better understanding.   

### ListData
The ListData element encapsulates a DataSet element.

### List
Lists differ from MeasurementData and NonMeasurementData because there will not only the getter and setter method be generated but also an add method and a get method which returns only on element form the list as well. Lists are declared by the Keyword `as list of`.

### Method
Methods can also be declared to generate empty methods stubs. The methods can have parameters and a return type which is either a data type form the sensidl type system or a dataSet declared by the user. Furthermore methods can have different visibilities

### MethodParameter
The MethodParamater is primarily used by the Method element to identify the input-parameters. The MethodParamater is simular to paramaters which are used in general purpose languages and consist of a name and a corresponding data type.

## DataAdjustment
DataAdjustment is an abstract element which serves as central element for concrete adjustment elements like the DataConversion.

### DataConversion
DataConversion represents a concrete DataAdjustment and can additionally subdivided into the two types:
* **LinearDataConversion**: Represents a linear mapping. The element contains the attributes _scalingFactor_ and _offset_ which are necessary for the linear mapping.

* **LinearDataConversionWithInterval**:  The LinearDataConversionWithInterval element represents also a linear mapping. The difference to the LinearDataConversion element is the specification of two intervals. The user specifies an interval which is mapped to the other one.  

### DataRange
DataRange is a subtype of DataAdjustments and is primarily used to check if measured data is in between a specified MIN- and MAX-range.

### Interval
The Interval element specify a lower and upper bound which can be considered as a range. For instance the DataRange element uses the Interval element to specify its MIN- and MAX-range. 