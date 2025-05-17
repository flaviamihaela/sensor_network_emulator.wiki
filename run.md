1. Each thread inserts its std::thread::id and assigned index (idx) into the global threadIDs map.

2. Initializes three SensorData objects - containers to store sampled sensor values during the thread’s data acquisition phase.

3. Uses the BC (Bus Controller) singleton to access sensors in a synchronized manner.

4. Randomly selects sensors, samples their values, and appends them to the appropriate SensorData object.

5. Requests an available communication Link from the LinkAccessController.

6. Sends the collected SensorData objects to the Receiver.

7. Releases the Link and logs success.

8. Sleeps briefly to simulate processing delay.

