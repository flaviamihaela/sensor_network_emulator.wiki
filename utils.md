1. printing(const std::string& str) - helper function:

- Ensures thread-safe printing to std::cout.
- Uses a local static mutex to serialize access to the console.
- Prevents interleaved or garbled output when multiple threads print simultaneously.

2. search() - helper function:
- Returns the logical thread index (int) associated with the calling thread’s std::thread::id.
- Looks up the calling thread’s ID in the global threadIDs map.
- Protects the map using map_mu to ensure safe concurrent access.