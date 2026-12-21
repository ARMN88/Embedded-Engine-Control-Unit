# Embedded Engine Control Unit
An STM32 based engine controller that reads crankshaft position, temperature, and pressure, looks up ignition timing and fueling from RPM/load maps, and drives an ignition coil and fuel injector.

## Features
- Crank position and RPM from a 28-2 reluctor wheel
- Ignition timing and air-fuel maps indexed by RPM and load
- Coil and injector drive timed to the engine cycle
- Live data and map editing from a PC app

## Sensor Data
### Crankshaft Position Sensor
I used an LS3 sensor to read from a 28-2 reluctor wheel that I designed in AutoCAD and had machined from carbon steel. The wheel sits about 1 mm from the sensor. I implemmented a timer to read every rising edge to calculate RPM as well as crank angle using the gap as my starting position.
### Temperature Sensor
Temperature comes from a thermistor from a Mazda B2200 pickup, measuring intake air temperature. It sits in a voltage divider feeding an ADC input, and the firmware converts the reading to °C using the Steinhart-Hart equation.
### Pressure Sensor
Manifold pressure comes from a 2 bar MAP sensor from an LS engine. The ADC reads its analog output, scaled down to 3.3 V with a divider, and the firmware converts it to absolute pressure in bar using the sensor's linear transfer function.
## Ignition and Fuel Timing

## Broadcasting to Application
