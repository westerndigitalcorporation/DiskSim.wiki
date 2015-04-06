###Background/Purpose

The original 4.0 disksim release supported 32bit integers for LBAs, resulting in a cap of simulating up to 1TB capacity drives. With HDDs being much larger than 1TB now, this needed to be updated along with the 64bit OS upgrade.

###Changes

We created a new datatype LBA_t for LBAs and changed all LBA references in the code to use the type instead of a primitive. This LBA_t is a 64bit UINT, but can now be easily changed to any primitive with future updates.