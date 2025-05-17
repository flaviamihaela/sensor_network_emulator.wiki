1. Define the behavior of three concrete sensor types that inherit from the abstract Sensor base class:

- TempSensor

- PressureSensor

- CapacitiveSensor

2. Each sensor type overrides the pure virtual method getValue() to return a random value from a type-specific range:

- TempSensor: 10.0 – 30.0 °C

- PressureSensor: 95.0 – 105.0 kPa

- CapacitiveSensor: 1.0 – 5.0 units

3. Uses thread_local random distributions for each sensor type, ensuring thread-safe, independent random values per thread without locking.

4. The constructor for each sensor takes a std::string to identify its type and stores it in the sensorType field inherited from Sensor.

5. Implements the factory function MakeSensorFactory(SensorType type):

- Creates the correct derived sensor based on the SensorType enum.

- Returns a dynamically allocated pointer to the corresponding Sensor object.

- Uses global string constants (t_s, p_s, c_s) for sensor type identification.