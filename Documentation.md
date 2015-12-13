#SensIDL Overview

The following figure provides an overview on the SensIDL artifacts and their relations. The elements are described in the following.

<p align="center">
  <img src="http://sensidl-project.github.io/SensIDL/images/SensIDL_Kurzfassung.png" width="800px" height="600px">
</p>

* <strong>SensIDL Toolchain</strong>  
The SensIDL toolchain consist of a metamodel for the description language, a textual editor allowing user-friendly sensor description specifications, and code generators for different target programming languages.
* <strong>Stakeholders</strong>  
SensIDL supports both, sensor and receiver developers. Sensor developers can use the editor to describe and document sensor-specific data structures and generate code for their sensor device. Receiver developers use sensor descriptions and generate code for the receiver device.
* <strong>Physical devices</strong>  
Physical devices communicate using the data structures defined in the sensor descriptions. By doing so, sensors and receivers can use different programming languages. A typical example would be a C-based sensor implementation and a Java-based Android application. The SensIDL generators create data structures for all platforms, e.g. structs for C or classes for Java. Generated encoders and decoders handle the conversion to transmitted and exchanged information.

# Getting Started
The general usage of SensIDL to define a simple data structure and generate executable code from it are demonstrated. Please refer to the following screencast as a starting point: <a href="https://www.youtube.com/watch?v=bnnUxyKRDR4&feature=youtu.be">Youtube link</a>
Alternatively the following sections will describe the general usage of sensidl. 