###Background/Purpose
 - Logging: Expose 28 parametric values (per command) to compare against actual disk drive operation
 - Tagging: Give each command a unique ID

###Changes
 - Modifications to disksim_diskctlr.c and disksim_diskcache.c
* Unique tag assigned to the command as it is added/removed into/from the disk controller queue
* Tagging exposes command queue performance
* Logging exposes command execution values
 - Added files disksim_simresult.c and disksim_simresult.h
 - The parameters monitored per disksim request are found in `struct sim_result`

