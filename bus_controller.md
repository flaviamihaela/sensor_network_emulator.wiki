1. Called by a thread before accessing any sensor.

2. If the bus is locked (lock == true), the thread waits on the condition variable vc.

3. Once the bus becomes available, the thread acquires the lock.

