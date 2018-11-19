OK, so some clarifications on what the columns on the board mean: https://github.com/orgs/joylogics/projects/2

### Planning:
These Issues are being worked on to capture what's needed for the issue to be complete. If you see you're assigned to one of the issues here, please keep an eye as you may be asked to actually work on the Issue; and your input to make sure the specifications are clear would be important.

### To Do:
Once Issues are deemed clear enough, they are placed here. This is basically the work queue for development. If you do not have any work in progress and you see an Issue here that you can work on (or you are assigned to it) - please bring it to the next column (Dev WIP), and start working on it!

### Dev WIP (Work In Progress):
This lists all the Issues that are currently being worked on by our development team.
Please note that there should only be one item here per developer!

### Need Integration Test
Once implementation and unit tests are completed, but the developer feels that additional tests in an integration environment are needed, it should be placed here.
For now, please add a comment as to which build (i.e., Plugin 2.0.21, or REST container tagged master-123) should be tested.

### Ready for Release Testing
Once implementation and unit tests are completed and the developer feels it's ready for release, it should be placed here.
For now, please add a comment as to which build (i.e., Plugin 2.0.21, or REST container tagged master-123) should be tested.

Note Issues in 'Need Integration Test', after passing the test, should be placed here.

Note the release testing process goes something like this:
All the latest container tags in 'ready for release testing' column are collected and applied to the list of tags (https://github.com/catalogicsoftware/dpx/blob/master/dpx-container-tags). This denotes the release candidate, along with a specific version of the vPlugin.

The set is tested and if accepted, will be checked in and tagged with a version number. E.g., https://github.com/catalogicsoftware/dpx/releases
