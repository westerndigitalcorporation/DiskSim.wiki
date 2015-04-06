###Background/Purpose
Modern HDDs have different seek profiles for reads and writes. The 4.0 release uses only one (read) seek profile, plus a constant value of "add. write settling delay" for "extracted" format. This change allows for much more verbose seek profiles to be used for reads and writes. 

###Changes
 - Prototype used for bison and flex  
* Mech_g1.modspec
 - Disk Model
* Mech_g1_load.c
* Mech_g1_seektime.c
* Mech_g1.h (struct dm_mech_g1)
 - Additional (write) seek look-up table in seek profile
 - Automatic integration and backwards compatibility 
* Adding a fourth timing column will trigger the new code