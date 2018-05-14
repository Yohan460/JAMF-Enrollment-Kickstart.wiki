# Reasoning

Currently when a new JAMF machine gets enrolled there is an `enrollmentComplete` policy trigger that happens. This trigger is extremely unreliable though as it can be interrupted by multiple items:

1. A transition of the machine from having `_mbtsetupuser` logged in to having the user account logged in causes the policy call to stop executing
2. A lack of network connectivity causes the `enollmentComplete` trigger to not return any polices

Both of these things lead to the JAMF policy call not executing correctly and/or fully. Therefore I developed a better way to do it reliably