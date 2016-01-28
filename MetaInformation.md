# MetaInformation

The starting point of SensIDL is the SensorInterface-element. In the SensorInterface the user has to specifiy on the one hand metainformations which are represented as EncodingSettings. On the other hand the data structure has to be created which describes data of a certain domain like sensor-data for instance (see more at [[SensorDataDescription]]). 

* **EncodingSettings**: The settings allows the user to specify various options:
  1. **Coding**: At this stage the user has the choice to pick between binary or json coding.

  1. **Endianness**: As generally known there exist two kinds of endianness: Big endian and little endian (see <a href="https://en.wikipedia.org/wiki/Endianness">also</a>).

  1. **Alignment**: The alignment is represented by a simple integer value which indicates the _n_ bit alignment.


 
