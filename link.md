1. Stores a reference to the Receiver and assigns a unique linkId

2. Registers the LinkAccessController as an observer.

3. Returns the current usage status of the link (true if in use).

4. Marks the link as busy. Called when a thread successfully acquires the link.

5. Marks the link as idle and notifies the observer (LinkAccessController) that it is now free.

6. It calls observer->update(this) to notify the controller that the link is now idle and available for reuse.

7. Sends the provided sensor data to the Receiver by calling receiveData(sd).

