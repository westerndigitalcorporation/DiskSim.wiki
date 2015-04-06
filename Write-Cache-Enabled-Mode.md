### Background/Purpose
The 4.0 release of disksim did not include support for write cache enabled(WCE) simulation. Enabling write cache on a disk for certain write dominate workloads can have drastic effects on the characteristics of a drive's performance. We wished to enable this support for disksim simulations. 

### Changes
 - Implemented a framework for WCE
 - Updated the disk controller state machine to implement the behavior of a disk drive with WCE

### Status
 - Still experimental
 - Write cache flush mechanisms not implemented