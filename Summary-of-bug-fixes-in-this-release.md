###March 2015 release
 - Updated the routine to check for disk max lba
 - Misc. int to pointer conversions fixed
 - Issue for fast write level set to non-zero
 - SynthIO counter now increments correctly (no more premature exits)
 - Refactored disksim macros to play nice with IDEs like eclipse
 - Datatypes converted from ints to floating point to avoid 64bit math overflow