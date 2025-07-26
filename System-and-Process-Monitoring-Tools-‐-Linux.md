# 🔍 Linux Process Monitoring Tools – Complete Reference

This guide covers essential Linux commands and tools for monitoring system performance, memory, CPU, and individual processes. Ideal for Data Scientists, DevOps, or Embedded Engineers.

## ✅ Summary Table – Linux Monitoring Tools

| 🔧 Tool     | 📝 Purpose                                |
|------------|--------------------------------------------|
| `top`      | Live CPU and memory usage                 |
| `htop`     | Enhanced interactive view of processes    |
| `free -h`  | Memory usage snapshot (human-readable)    |
| `vmstat`   | CPU, memory, and swap usage trends        |
| `iostat`   | Disk I/O performance and CPU wait         |
| `uptime`   | System uptime and load averages           |
| `dmesg`    | Kernel, boot, and device logs             |
| `watch`    | Repeat any command periodically           |


---

# CPU, Memory, Disk I/O Utilization tools: 

## 1. top 

List the process details on the system. 

## 2. htop  

More extended version of it with enhances cpu amd memory utilization highlights..  

**Features:** 

* Scrollable and colored display

* Mouse and keyboard support

* Tree view of process hierarchy

* Easy sorting and filtering

# RAM Monitoring

## 1. free -h  

| Field           | Description                                      |
|-----------------|--------------------------------------------------|
| total           | Total physical memory (RAM)                      |
| used            | Memory currently in use by processes             |
| free            | Memory not in use at all                         |
| shared          | Memory used by tmpfs (shared between processes)  |
| buff/cache      | Memory used by OS buffers and file cache         |
| available       | Estimated memory available for new applications  |

# Virtual Memory Monitoring

## 1.  vmstat 2 3 

| Field | Description                                      |
|-------|--------------------------------------------------|
| r     | Number of processes waiting for run time (CPU)   |
| b     | Number of processes in uninterruptible sleep     |
| swpd  | Amount of virtual memory used (swap)             |
| free  | Free memory                                      |
| buff  | Memory used as buffers by the kernel             |
| cache | Memory used as cache by the kernel               |
| si    | Memory swapped in from disk per second           |
| so    | Memory swapped out to disk per second            |
| us    | CPU time spent in user mode                      |
| sy    | CPU time spent in system (kernel) mode           |
| id    | CPU idle time percentage                         |
| wa    | Time the CPU is waiting for I/O to complete      |
| st    | Stolen time (time stolen from VM by hypervisor)  |


# CPU and Disk I/O utlization

## 1. iostat 

| Field         | Description                                         |
|---------------|-----------------------------------------------------|
| Device        | Name of the disk device (e.g., sda)                |
| tps           | Transfers per second (I/O operations/sec)          |
| kB_read/s     | Kilobytes read from disk per second                |
| kB_wrtn/s     | Kilobytes written to disk per second               |
| kB_read       | Total kilobytes read                               |
| kB_wrtn       | Total kilobytes written                            |
| rrqm/s        | Read requests merged per second                    |
| wrqm/s        | Write requests merged per second                   |
| r/s           | Read requests issued per second                    |
| w/s           | Write requests issued per second                   |
| avgrq-sz      | Average size (in sectors) of the I/O requests      |
| avgqu-sz      | Average queue length of the requests               |
| await         | Average wait time per I/O request (ms)             |
| r_await       | Average wait time for read requests (ms)           |
| w_await       | Average wait time for write requests (ms)          |
| svctm         | Average service time (deprecated in newer iostat) |
| %util         | % of time the device was busy (100% = saturated)   |


# System uptime and load averages 

## 1. uptime 

Example Output:

14:35:26 up 5 days, 3:45,  2 users,  load average: 0.15, 0.10, 0.05
Load average: 1, 5, and 15-minute CPU load.

1.0 per CPU core = optimal

1.0 = overloading

## 2. dmesg – Kernel and Boot Logs
Command:

dmesg | tail
Human-readable timestamps:


dmesg -T | tail
Useful for:

* Kernel logs

* Device plug/unplug

* Driver or module loading

