## 3. Performance Results

| Metric | Before Fix | After Fix |
| :--- | :--- | :--- |
| Maximum event loop delay after one export | 3835.7 ms | 23.2 ms |
| Slowest observed health check | 2.001905 s (timeout) | 0.926095 s |
| Number of 000 during 3 exports | 4 | 0 |
| Time for /export itself | 4.457 s | 4.917 s |

5. Investigation Questions

Q1. Was the teammate right about /search? Why or why not?
  No he was not right seach was not blocking the event loop it was doing sleep for 3 sec asynchoronously hence js the main thread was not stuck there rather it schedule web api like settimeout for 3 sec 
  and do other task.Its maximum observed event loop delay was only 35.6 ms.

Q2. What are the two problems, and how long does each take?
  Two problems were one buildreport and crypto operation both were cpu intensive task hence blocking the main thread for around 4 sec combined.

Q3. How did you fix each problem?
  i replaced sync crypto operation to ansync and let libuv handle the crypto oprtaion via underlying thread of default threadpool.
  and created a worker thread for buildreport maths heavy calculations.Also cashing the the report generated for 30 sec.

Q4. The server has two CPUs, and the graph showed 50%. What does that mean?
  yes it was because nodejs thread was being ussed 100% but since 2 core cpu one thread is using 100% of a cpu and have one more cpu thread free, it only sum upto 50% overall usage


