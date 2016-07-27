# Umgebungskachel Vorto

This <a href="https://github.com/SENSIDL-PROJECT/SensIDL/tree/master/code/examples/de.fzi.sensidl.example.umgebungskachel.vorto">example</a> is an implementation of the <a href="https://github.com/SENSIDL-PROJECT/SensIDL/tree/master/code/examples/de.fzi.sensidl.example.umgebungskachel">Umgebungskachel example</a> as Vorto Information Model.

## Component mappings

| SensIDL        | Vorto         |
| :------------- | :------------- |
| sensorInterface Umgebungskachel | functionblock Umgebungskachel |  
| dataSet AlertThresholdBrightness | event AlertThresholdBrightness |  
| measurementData threshold_brightness | mandatory threshold_brightness |  
| dataSet AlertThresholdTemperatureFahrenheit | event AlertThresholdTemperatureFahrenheit |  
| measurementData threshold_temperature  | mandatory threshold_temperature |  
| dataSet AlertThresholdTemperature | event AlertThresholdTemperature |  
| measurementData threshold_temperature  | mandatory threshold_temperature |  
| dataSet LedToggle | event LedToggle |  
| measurementData led  | mandatory led |  
| dataSet SensorState | event SensorState |  
| measurementData led | mandatory led |  
| measurementData temperature_c | mandatory temperature_c |  
| measurementData temperature_f | mandatory temperature_f |
| measurementData brightness | mandatory brightness |  
| measurementData treshold_temperature | mandatory treshold_temperature |  
| measurementData treshold_brightness | mandatory treshold_brightness |

## Type mappings

| SensIDL        | Vorto         |
| :------------- | :------------- |
| UINT8  | byte |  
| INT16 | short |  
| FLOAT | float |  
| dataSet Info | entity Info |  