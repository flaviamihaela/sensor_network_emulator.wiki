Welcome to the sensor_network_emulator wiki! This is a more in depth look into what the program does:

main() {

Declares a vector to hold dynamically created sensor objects (Sensor* pointers).

Three different types of sensors are created dynamically via the MakeSensorFactory function and stored in the vector:
- TempSensor
- PressureSensor
- CapacitiveSensor

These inherit from the abstract base class Sensor and each override getValue() to return a randomized value in a different range.

Creates an array of threads.

Each thread:
- Runs the function run()
- Gets a reference to a singleton instance of BC (Bus Controller), initialized with the sensors vector
- Gets a reference to the singleton LinkAccessController
- Is passed an index i to identify the thread

Main thread waits for all threads to finish (join() blocks until each thread terminates).

Displays the number of times each sensor was accessed (thread-safe atomic counters).

Receiver is a singleton that stores and prints all data written to it.

Frees all memory allocated for the Sensor objects created.

} 