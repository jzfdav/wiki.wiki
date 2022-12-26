Check the load average and how long the system has been up and running
```
uptime
```

Check the number of CPUs allocated to the environment
```
cat /proc/cpuinfo
```
OR
```
lscpu
```

Check the top processes
```
top
```

Press `c` to show the full path to commands
Press `Shift + p` to sort the processes by CPU utilization

Check the kernel ring buffer
```
dmesg -T
```
OR check for devices like sda/sdb/sdc
```
dmesg -T | grep sd
```
`dmesg` is a command on Linux that allows you to view the kernel ring buffer. The kernel ring buffer is a data structure in the Linux kernel that stores log messages produced by the kernel and other parts of the operating system. These log messages can provide valuable information about the system, such as hardware initialization messages, error messages, and warning messages.

You can use the dmesg command to view the kernel ring buffer in real-time, or you can use it to view the contents of the buffer after the fact. By default, dmesg will display the most recent log messages at the end of the output.

You can also use options with the dmesg command to control the output of the command. For example, the -c option will clear the kernel ring buffer after the output is displayed, and the -T option will show the timestamp of each log message.

Check the disk usage: Use the `df` command to check the usage of your disks. If a particular disk is almost full, that could be causing the slow performance.

```
df -hT
```