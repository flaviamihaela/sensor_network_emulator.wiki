1. Implements the SensorData class, a container for storing and transferring sensor readings.

2. Constructor accepts a std::string representing sensor type and stores it in a private member.

3. Internally uses a std::deque<double> to store a sequence of sensor values:

- deque allows efficient appending and is well-suited for streaming or batch sensor data.

4. Provides three public methods:

- getSensorType() – returns the string identifying the sensor type.
- getSensorData() – returns a read-only reference to the internal deque of data.
- addData(double) – appends a new reading to the internal deque.

5. Acts as the data payload used by each thread to collect and eventually transmit sensor data to the Receiver.