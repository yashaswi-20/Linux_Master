
# Lab 1: Node.js Event Loop Blocking — Investigation and Resolution

## 1. Objective

To investigate how CPU-intensive and synchronous operations in a Node.js application affect application responsiveness, health checks and CPU utilization when deployed on AWS.

## 2. Infrastructure Setup

- Cloud provider: AWS
- Region: ap-southeast-2
- EC2 instance type: t3.micro
- CPU: 2 vCPUs
- RAM: 1 GiB
- Operating system: Ubuntu
- Load balancer: Application Load Balancer
- Application port: 3000
- ALB listener port: 80
- Health check endpoint: `/health`
- Health check timeout: 2 seconds
- Monitoring tools: CloudWatch, curl, top and Node.js perf_hooks

## 3. Performance Results

| Metric | Before Fix | After Fix |
|---|---:|---:|
| Maximum event loop delay after one export | 3835.7 ms | 23.2 ms |
| Slowest observed health check | 2.001905 s (timeout) | 0.926095 s |
| Number of failed health checks during three exports | Not separately recorded | 0 |
| Export completion time | 4.457 s | 4.917 s |

The maximum event loop delay was reduced by approximately 99.4%. No health check timeouts were observed during the final test with three concurrent export requests.

Multiple timeouts were recorded during the original repeated-export experiment, but the exact failure count for a separate three-export baseline was not recorded.

## 4. Incremental Improvements

| Application version | Maximum event loop delay | Export response time |
|---|---:|---:|
| Original application | 3835.7 ms | 4.457 s |
| After asynchronous cryptography | 2516.6 ms | 4.832 s |
| After implementing worker threads | 23.2 ms | 4.917 s |

## 5. Investigation Questions

### Q1. Was the teammate right about `/search`? Why or why not?

No. Although `/search` took 3.656 seconds to respond, it used an asynchronous timer that did not block the main JavaScript thread. Its maximum observed event loop delay was only 35.6 ms, allowing other requests to continue being processed.

### Q2. What are the two problems, and how long does each take?

- `buildReport()` performed approximately 200 million risk-score loop iterations and other report-processing operations on the main thread, taking 2.276 seconds.
- `signLink()` used synchronous `crypto.pbkdf2Sync()`, blocking the main thread for 1.546 seconds.

Together, these functions occupied the main thread for approximately 3.822 seconds.

### Q3. How did you fix each problem?

I replaced synchronous `crypto.pbkdf2Sync()` with asynchronous `crypto.pbkdf2()`, allowing the cryptographic operation to execute in the libuv thread pool.

I moved `buildReport()` into a separate worker thread using the Node.js `worker_threads` module, allowing the main event loop to continue processing incoming requests while the report was generated.

### Q4. The server has two CPUs, and the graph showed 50%. What does that mean?

The Linux top output showed 99.9% CPU utilization for the main Node.js thread, while overall instance CPU utilization was 50.2%.

This indicates that the main thread was consuming approximately one full vCPU's processing capacity, even though substantial CPU capacity remained available on the instance. Overall CPU utilization alone was therefore insufficient to identify the application bottleneck.

## 6. AWS Observations

- The EC2 instance continued running during the incident.
- Synthetic health checks timed out while the event loop was blocked.
- The ALB target remained healthy in the observed console and CloudWatch screenshots.
- An actual ALB unhealthy-target transition or EC2 replacement was not observed.
- After implementing both fixes, all observed synthetic health checks succeeded during three concurrent exports.

## 7. Conclusion

The root cause was not insufficient infrastructure capacity but inefficient handling of CPU-intensive and synchronous operations on the Node.js main thread.

By separating expensive computations from the main event loop, I reduced the maximum event loop delay by 99.4% without upgrading the EC2 instance or increasing the ALB health check timeout.

Although the single-export response time increased slightly in the final measurement, the application remained responsive to other requests during export processing.

## 8. Future Improvements

- Implement a fixed-size worker thread pool.
- Use a background job queue for expensive exports.
- Introduce concurrency limits.
- Publish event loop delay as a CloudWatch custom metric.
- Consider caching frequently generated reports.

## 9. Source Code

- `server-before.js` — Original blocking implementation.
- `server-async-crypto.js` — Intermediate implementation with asynchronous cryptography.
- `server.js` — Final implementation with asynchronous cryptography and worker threads.
