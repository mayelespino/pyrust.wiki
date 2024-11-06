# DIAGNOSTICS.PY

This will be a python program that uses __the mylutils package__ , written in Rust, that reads the same system files that utilities like PS, TOP and others read. Many of them are in the __/proc__ folder.

__diagnostics.py__ will call the functions in __mylutils__ to perform some basic diagnostics. This can evolved into a few versions:

- a salt module version.
- a version that can be run on the command line.
- a version to run inside a container or a VM.

Each version will differ on what functions of __mylutils__ they call and how they use them to perform their diagnostics.

__diagnostics.py__ will also read from __prometheus__ node exporters. 



----

# MYLUTILS PKG

## mylutils version 0.2.0

- read_txt : Returns a list of strings, one line each.
- read_csv : Returns a list of lists of strings, one string on each column.

## mylutils version 0.3.0

- read_proc_stat_cpu : Returns a dictionary with data from the first line from /proc/stat, which corresponds to the consolidated CPU data.
- read_proc_meminfo : Returns a list of dictionaries with data from /proc/meminfo.
- read_proc_vmstat : Returns a dictionary with data from the first line from /proc/vmstat.
- read_proc_pid_stat : Returns a list of dictionaries with the data from  /proc/{PID}/stat file. One dictionary per pid. Please read man 5 proc for more information.

## TODO: version 0.4.0

- /proc/cpuinfo
- /proc/vmstat
- /proc/diskstats
- /proc/loading
- /proc/version
- /proc/pressure/cpu
- /proc/pressure/io
- /proc/pressure/memory
- /etc/os-release
- /etc/hostname
- /etc/environment
- /etc/machine-id
- /etc/timezone
- /etc/services

?????

- /proc/stat Done??
- /proc/vmstat Done??


## TODO: Later versions

- /proc/devices
- /proc/filesystems
- /proc/interrupts
- /proc/iomem
- /proc/ioports
- /proc/kallsyms
- /proc/keys
- /proc/key-users
- /proc/mdstat
- /proc/misc
- /proc/modules
- /proc/partitions
- /proc/schedstat
- /proc/softirqs
- /proc/swaps
- /proc/uptime
- /proc/version_signature
- /proc/acpi/wakeup
- /proc/bus/pci/devices
- /proc/dynamic_debug/control
- /proc/scsi/device_info
- /proc/zoneinfo

## /var/

- /var/crash - This is a directory
- /var/log/auth.log
- /var/log/bootstrap.log
- /var/log/dpkg.log
- /var/log/kern.log
- /var/log/alternatives.log
- /var/log/syslog
- /var/log/dmesg
- /var/log/wtmp
- /var/log/sysstat - This is a directory
- /var/log/unattended-upgrades - This is a directory
- /var/log/journal/5a9129eea2104f8e915ef1d61a342424/system.journal
- /var/log/journal/5a9129eea2104f8e915ef1d61a342424/user-1000.journal
- /var/run/systemd/ - This is a directory