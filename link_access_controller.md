1. Initializes NUM_OF_LINKS communication links.

2. Each Link is constructed with a reference to the shared Receiver and a unique link ID.

3. The controller registers itself as an observer to each link using attachObserver().

4. Called by a thread to request an available communication link.

5. Acquires LAC_mu mutex to ensure mutual exclusion during link access.

6. If all links are currently in use, the thread is suspended via a condition variable LAC_cv.

7. Once a link becomes free, it searches for and returns the first available link after setting it as in use.

8. Called when a thread is done using a link.

9. Marks the link as idle by calling Link::setIdle(), which in turn notifies the controller via the observer pattern.

10. Triggered when a link calls notifyObserver() after becoming idle.

11. If the link is indeed idle, the controller notifies one waiting thread via LAC_cv.notify_one() to resume and acquire the link.