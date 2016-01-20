## Branches 
The recalbox-buildroot git branches are created this way :  
- the **unstable** branch for a version is the most recent version identified : _rb-4.0.X_.  The new code is pushed on this branch.  
- when a major release must be done (**4.0.0**), a new branch is created (_rb-4.1.X_) and the _rb-4.0.X_ branch is stabilized (all buildroot packages versions are locked to a commit or branch).  
- for a minor version of a stabilized branch, release and tags will be suffisent.

## Builds and releases
- the **_nightly_** builds are created each night on the current _unstable_ branch.  
- the **_unstable_** images are created with the last _nightly_ that have been tested and working.  
- the **_stable_** images are created with the image of a _unstable_.  

## Recalbox updates
The recalboxOS can be configured to make it's updates from one of the three levels :  
The recalbox.conf `system.updates.version` can be set to `stable`, `unstable` or `nightly`. (TODO)

