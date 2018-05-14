# New JSS configuration Guide

This guide is for JSSs that have VERY few to no machines currently enrolled and configured. Basically JSSs that are still being configured for production. If you are implementing this on top of a production JSS please reference the [Pre-Existing JSS configuration Guide](https://github.com/Yohan460/JAMF-Enrollment-Kickstart/wiki/50-Pre-existing-JSS-configuration-Guide).

## Step 1: Extension Attribute
```
Display Name: Initial Configuration Complete Check
Data Type: String
Inventory Display: Extension Attributes (Not Used)
Input Type: Script
Script: See Below
```
Script: Please copy the contents of the [Initial Configuration Complete Check.sh](https://github.com/Yohan460/JAMF-Enrollment-Kickstart/blob/master/Initial%20Configuration%20Complete%20Check.sh) file here

## Step 2: Smart Groups

```
1. Display Name: Configuration Required
        Criteria: WIP
```

## Step 3: LaunchDaemon Installation Policy

```
WIP
```

## Step 4: InitialConfig Policy list setup

```
WIP
```

## Step 5: Configuration Receipt Policy

```
WIP
```

## Step 6: LaunchDaemon Unload and Removal Policy

```
WIP
```
