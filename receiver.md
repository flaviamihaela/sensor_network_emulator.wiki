1. Implements the Receiver singleton class, which acts as the central data sink for all sensor readings transmitted by threads.

2. Constructor is private to enforce the singleton pattern.

3. Data Collection

- receiveData(SensorData sd):
- Accepts a SensorData object from a thread.
- Acquires a lock (mtx) to ensure thread-safe insertion.
- Determines the sensor type (t_s, p_s, c_s) and appends its values to the appropriate internal std::deque: temp_data, press_data, or cap_data.

4. Displays all collected readings grouped by sensor type.

