Welcome to the What-s-Up wiki!

# I/O Scheduling Algorithms

## Anticipatory Scheduling

Some Terms and keywords

**Deceptive Idleness**: A condition where the scheduler incorrectly assumes that the last request issuing process has no further requests,and becomes forced to switch to a request from another process.

This scheduling algo solves this issue. All it has in addition to deadline scheduling to do is to wait for a short period of time so that, it could fulfill the request came from the same process and not go for requests from different processes. The disk is kept idle for short periods of time, but the benefits gained from being able to service multiple requests from the same process easily outweigh this loss in utilization.