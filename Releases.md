## Branches : 

The recalbox-buildroot git branches are created this way : 

The **unstable** branch for a version is the most recent version identified : _rb-4.0.X_.  The new code is pushed on this branch.

When a major release must be done (**4.0.0**), a new branch is created (_rb-4.1.X_) and the _rb-4.0.X_ branch is stabilized (all buildroot packages versions are locked to a commit or branch).

For a minor version of a stabilized branch, release and tags will be suffisent.

## Builds and releases :
The nightly builds are created each night on the current unstable branch.  
The tested images are created with the last nightly that have been tested and working.  
The stable images are created with the image of a tested.  
