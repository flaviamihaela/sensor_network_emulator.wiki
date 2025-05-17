1. Iterates NUM_OF_SAMPLES times to collect a batch of sensor readings.

2. Calls theBC.requestBC() to lock the bus, blocking if another thread is using it.

3. Uses thread-local RNG to pick one of the three sensor types at random (0 to 2).

4. Reads the selected sensor's value and type via BC methods.

5. Adds the value to the corresponding SensorData object based on sensor type.

6. Calls theBC.releaseBC() to unlock the bus so other threads may access it.

7. Introduces a random short sleep to reduce contention and simulate real-world timing.

