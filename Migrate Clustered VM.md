# Move a Clustered Virtual Machine to Another Cluster

1. Determine the storage location on the target cluster.
2. Verify sufficient capacity.
3. If necessary, move the VM to a more accessible node in its current cluster.
4. Remove the VM from clustered roles.
5. Perform Shared Nothing Live Migration to a node in the target cluster.
6. Add the VM to clustered roles on the target cluster.

## Notes

* For step 3, this might be necessary to make the move operation easier. For example, if you have connected to node 1, but node 3 currently hosts the VM, a second-hop situation will be required to directly move the VM to the target cluster. Live Migrating the VM to node 1 before removing it from the cluster will eliminate the second hop.
* Skip step 4 if the VM is not currently clustered.
* Skip step 6 if the VM will not be clustered at the destination.
