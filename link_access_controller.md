1. Initializes NUM_OF_LINKS communication links.

2. Each Link is constructed with a reference to the shared Receiver and a unique link ID.

3. The controller registers itself as an observer to each link using attachObserver().

4. Called by a thread to request an available communication link.

5. If all links are currently in use, thread is suspended via a condition variable LAC_cv.

6. Once a link becomes free, it searches for and returns the first available link after setting it as in use.

7. Called when a thread is done using a link.

8. Marks the link as idle by calling Link::setIdle(), which in turn notifies the controller via the observer pattern.

9. LAC notifies one waiting thread via LAC_cv.notify_one() to resume and acquire the link.