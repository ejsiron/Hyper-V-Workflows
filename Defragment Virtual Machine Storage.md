# Defragment Virtual Machine Storage

1. Create a new empty volume (NTFS or ReFS) or select an SMB target with sufficient storage to hold all data on the source location (can be temporary)
2. Use Storage Migration to move all virtual machines to the new location
3. Use traditional file copy to move any remaining non-virtual machine data
4. Completely wipe the source location (standard disk format suffices if you intend to restore the data)
5. If desired, move the data back to the source location in the same order (#2, then #3)
6. If the storage in #1 was temporary, decommission according to organization practices for sensitive data

*Note 1*: Defragmentation is a holdover practice from the 1990s that no longer has demonstrable value outside abnormal edge cases. These instructions are provided to give administrators a downtime-free method to comply with expectations at organizations that have not adopted modern practices.

*Note 2*: This procedure has no effect on data organization inside the virtual machines.
