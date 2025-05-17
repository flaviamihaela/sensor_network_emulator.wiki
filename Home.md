Welcome to the sensor_network_emulator wiki! This is a more in depth look into what the program does.

## Program peeks:

[main()](https://github.com/flaviamihaela/sensor_network_emulator/wiki/main())

[acquire_sensor_data](https://github.com/flaviamihaela/sensor_network_emulator/wiki/acquire_sensor_data)

[bus_controller](https://github.com/flaviamihaela/sensor_network_emulator/wiki/bus_controller)

[link](https://github.com/flaviamihaela/sensor_network_emulator/wiki/link)

[link_access_controller](https://github.com/flaviamihaela/sensor_network_emulator/wiki/link_access_controller)

[receiver](https://github.com/flaviamihaela/sensor_network_emulator/wiki/receiver)

[run](https://github.com/flaviamihaela/sensor_network_emulator/wiki/run)

[sensor_data](https://github.com/flaviamihaela/sensor_network_emulator/wiki/sensor_data)

[transmit_sensor_data](https://github.com/flaviamihaela/sensor_network_emulator/wiki/transmit_sensor_data)

[utils](https://github.com/flaviamihaela/sensor_network_emulator/wiki/utils)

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

- Defines a subscription method to notify LAC object about any events that happen to the Link objects they are observing

- When the Link object becomes free - notified LAC goes over the threads list and calls the notification method declared in the thread interface

- Notified thread grabs onto the idle Link object and passes its sensor data to the Receiver

## Data Structures and Algorithms

- std::deque - efficient for streaming sensor data with potential front/back access
- std::unordered_map<std::thread::id, int> - maps threads to IDs efficiently

## Thread Safety

- std::condition_variable - suspends threads until a specific condition is met - bus controller/ link access controller is locked
- std::mutex - protects shared data from concurrent access
- std::atomic<int> - lock-free, race-free incrementing from multiple threads
- thread_local - thread independent instances

