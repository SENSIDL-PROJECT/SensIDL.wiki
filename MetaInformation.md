# MetaInformation

The starting point of SensIDL is the SensorInterface element. In the SensorInterface the user has to specify meta information which are represented by EncodingSettings element. Furthermore the data structure itself is to be created which describes data of a certain domain such as sensor data (see more at [[SensorDataDescription]]). 

* **EncodingSettings**: The settings allow the user to specify various options:
  1. **Coding**: At this stage the user has the choice to pick between binary or json coding.

  1. **Endianness**: There exist two kinds of endianness: Big endian and little endian (for more detailed information please see <a href="https://en.wikipedia.org/wiki/Endianness"> this wiki page</a>).

  1. **Alignment**: The alignment is represented by a simple integer value which indicates the _n_ bit alignment.


 
