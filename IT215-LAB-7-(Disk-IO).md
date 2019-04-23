### Goals of scheduling

- Maximum throughput (Operations per sec)
- Maximum fairness (All disk requests equally)
- Avoid Starvation (Avoid long waits)
- Real time concerns (e.g deadlines)

### Possible Algos

- Pessimist: Go for the furthest request
- Optimal: Go for the closest request
- FCFS: First Come First Serve
- Elevator: Move back and forth
- Cyclic Elevator: Elevator but sweeps in one direction only.
- Deadline Scheduler: Requests with deadline to get fulfilled


### Linux Disk Scheduling

**CFQ**:
This is the default algorithm in most Linux distributions. It attempts to distribute all I/O bandwidth evenly among all processes requesting I/O. It is ideal for most purposes.

**NOOP**:
Noop scheduler in principle does not reorder requests. However, if a new request is immediately after the previous request, the new one will be merged into the existing one in the queue.

**Deadline**:
This scheduling algorithm places I/O requests in a priority queue so each is guaranteed to be ran within a certain time. It is often used in real-time operating systems. It checks to see if any deadlines have expired, and starts a new batch at the request with the expired deadline if so.

**Anticipatory**:
This algorithm attempts to reorder all disk I/O operations to optimize disk seeks. It is designed to increase performance on systems that have slow disks. [(Paper)](https://www.cs.rice.edu/~druschel/publications/nwcs.pdf)

Deceptive Idleness: A condition where the scheduler incorrectly assumes that the last request issuing process has no further requests,and becomes forced to switch to a request from another process.

This scheduling algo solves this issue. All it has in addition to deadline scheduling to do is to wait for a short period of time so that, it could fulfill the request came from the same process and not go for requests from different processes. The disk is kept idle for short periods of time, but the benefits gained from being able to service multiple requests from the same process easily outweigh this loss in utilization.

### Some useful commands :frowning_man: 
```
# sudo -s
runs the shell specified by the SHELL env variable
since used sudo thus would enter SHELL as a root user

# cd /dev
change dir to /dev

# ls s*
list out files with s in the beginning and files of dirs with s in the beginning.

# lsblk -o KNAME,TYPE,SIZE,MODEL
list information about all available or the specified block devices in (KNAME,TYPE,SIZE,MODEL) Format

# lshw
shows hardware configurations of machine

# lshw -class disk
only shows the disk controllers of hardware.

# lshw -class disk -class storage
Lists all disks and storage controllers in the system

# lshw -class disk -class storage -short
Lists all disks and storage controllers in compact format

# lsusb
Gives usb port info

# lspci
Lists all pci devices/controllers

# ls
list items of current dir

# ls -l
list in tabular form and with all information

# ls -l sda
list items of hard disk mounted on sda

# ls -l sda1
list items of partition mounted on sda1
```

### Changing Schedulers in Linux

```sh
# cat /sys/block/sda/queue/scheduler
noop anticipatory deadline [cfq]

# echo noop > /sys/block/sda/queue/scheduler
# cat /sys/block/sda/queue/scheduler
[noop] anticipatory deadline cfq
```

### Algorithm Analysis
1. Optimal
    - It is known to have highest performance in operations per second.
    - It’s unfair to requests toward the edges of the disk.
    - It allows for [starvation](https://en.wikipedia.org/wiki/Starvation_(computer_science)).

2. FCFS
    - It’s fair and avoids starvation.
    - It’s medium lousy performance.
    - Some simple OSs use this.

3. Elevator (Non-Cyclic by DEFAULT)
    - Performance good
    - Fair, but files near the middle of the disk get more attention.

4. Cyclic Elevator (C-SCAN, C-LOOK)
    - It’s fair and starvation-proof.
    - It’s very good performance - Almost as good as elevator.
    - It’s used in real life (and every textbook).

5. Deadline Scheduler
    - Gives Priority to Real Time Processes, Fair otherwise.
    - No [starvation](https://en.wikipedia.org/wiki/Starvation_(computer_science)), unless a real time process misbehaves.

6. Anticipatory Scheduling
    - Fair, No [starvation](https://en.wikipedia.org/wiki/Starvation_(computer_science)). No support for real time. 
    - Makes assumptions about how processes work in real life.

7. CFQ
    - Has Real Time support. Fair.
    - No [starvation](https://en.wikipedia.org/wiki/Starvation_(computer_science)) is possible. Allows for priorities.

[GeeksForGeeks - Disk Scheduling Algorithms](https://www.geeksforgeeks.org/disk-scheduling-algorithms/)