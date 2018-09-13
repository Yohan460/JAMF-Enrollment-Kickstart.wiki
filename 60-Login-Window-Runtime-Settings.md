# Login Window Runtime Settings

To enable the login window runtime of the initial configuration policy call I have added a way to bypass the user check in the configuration script.

This can be done by adding the [Login Window Runtime Config.sh](https://github.com/Yohan460/JAMF-Enrollment-Kickstart/blob/master/Login%20Window%20Runtime%20Config.sh) to the [LaunchDaemon Installation Policy](https://github.com/Yohan460/JAMF-Enrollment-Kickstart/wiki/50-Pre-existing-JSS-configuration-Guide#step-3-launchdaemon-installation-policy) as a Before priority. 

```
Script: Login Window Runtime Config.sh
Priority: Before
```


