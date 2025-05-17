
1. Declares a vector to hold dynamically created sensor objects (Sensor* pointers).

2. Three different types of sensors are created dynamically via the MakeSensorFactory function and stored in the vector:
- TempSensor
- PressureSensor
- CapacitiveSensor

3. These inherit from the abstract base class Sensor and each override getValue() to return a randomized value in a different range.

4. Creates an array of threads.

5. Each thread:
- Runs the function run()
- Gets a reference to a singleton instance of BC (Bus Controller), initialized with the sensors vector
- Gets a reference to the singleton LinkAccessController
- Is passed an index i to identify the thread

6. Main thread waits for all threads to finish (join() blocks until each thread terminates).

7. Displays the number of times each sensor was accessed (thread-safe atomic counters).

8. Receiver is a singleton that stores and prints all data written to it.

9. Frees all memory allocated for the Sensor objects created.