# JAMF Enrollment Kickstart Implementation guide

There are two main situations JAMF Instances are in that need to be taken into account when implementing this enrollment Kickstart.

1. New JSS's with VERY few to no enrolled machines
2. JSS's with already configured machines

When implementing the smart groups it is important to properly setup the criteria of each so that they do not overlap as this would cause machines to be double configured.

For Group 1, the Future Enrolled Machines please reference this: [New JSS configuration Guide](https://github.com/Yohan460/JAMF-Enrollment-Kickstart/wiki/40-New-JSS-configuration-Guide)

If you have previously configured machines that should not get re-configured using this enrollment method please reference Group 2, [Pre-existing JSS configuration Guide](https://github.com/Yohan460/JAMF-Enrollment-Kickstart/wiki/50-Pre-existing-JSS-configuration-Guide)