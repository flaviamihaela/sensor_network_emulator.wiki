Welcome to the sensor_network_emulator wiki! This is a more in depth look into what the program does.

## Program peeks:

[main()](https://github.com/flaviamihaela/sensor_network_emulator/wiki/main())

## Design patterns used:

### Factory Pattern for Sensor Object Creation

- Separates sensor construction code from the code that actually uses the sensor

- Interface for creating Sensor objects

- Sensor declares the interface common to all Sensor types that can be produced by the SensorFactory and its subclasses

- Pressure Sensor, Temperature Sensor and Capacitive Sensor are all different implementations of the Sensor interface

- SensorFactory class contains the factory method - the return type matches the Sensor interface

- To add a new sensor type - create a new creator subclass and override the factory method in it

### Singleton Pattern for Bus Controller and Link Access Controller instance creation

- Ensures a class has only one instance and provides a global access point to this instance

- Make default constructor private

- Create a static creation method that acts as a constructor calling on the private constructor and saving the object in a static field 

- All following calls to static method to return cached object

### Observer Pattern for Link Access Controller thread notification

- Defines a subscription method to notify multiple objects about any events that happen to the object they are observing

- When the Link Access Controller becomes free - LAC goes over the threads list and calls the notification method declared in the thread interface

- Notified thread grabs onto the LAC and passes its sensor data to the Receiver

## Data Structures and Algorithms
