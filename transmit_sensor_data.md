transmitSensorData() Function Summary
Handles the data transmission phase for a thread by sending collected sensor readings to the Receiver via a communication Link.

✅ Link Acquisition
Calls LinkAccessController::requestLink() to obtain a reference to an available communication Link.

1. If all links are in use, the calling thread blocks until one becomes free.

2. Logs a message confirming successful link acquisition using the thread’s index and link ID.

3. Transmits three SensorData objects (t_s_data, p_s_data, c_s_data) through the acquired Link to the Receiver.

4. Calls LinkAccessController::releaseLink() to mark the Link as idle and this internally notifies any threads blocked on link availability.

5. The thread sleeps for a random delay between 1 and 10 milliseconds after transmission to simulate real-world processing delays and reduce contention.