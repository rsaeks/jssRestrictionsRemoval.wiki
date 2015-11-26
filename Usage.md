# Overview
This app came about because we were looking for a way to delegate iOS device troubleshooting to various ability levels. The biggest challenge we saw was granting access to the JSS and worrying about an "oops" moment. Initially this started as a command-line tool, migrated to AppleScript for a more user-friendly GUI and finally into XCode as a Mac App.

# Tech Setup
## JSS Requirements
This application works by adding and removing a mobile device to a static mobile device group in your JSS. This group is then scoped as an exclusion to Config profiles that typically set restrictions on member devices. You will need to get the static mobile device group ID number in order to use this app. You can find the group ID number by visiting a group in the JSS and checking the URL:

`https://your.JSS:8443/staticMobileDeviceGroups.html?id=93&o=r&o=r` in this case, the group ID number is 93

The App uses the JSS API in order to add and remove devices. You will need to make sure the JSS login for the user has the ability to read mobile devices and to read / update static mobile device groups.

## Info for your users
For the best experience for your users, please provide them with the following information:
* Casper Server URL ( make sure not to include a trailing / )
* Exclusion Group ID Number

Once they have this information they should be good to go

## App Management
This app uses a plist in ~/Library/Preferences for persistent data across app-launches. If you would like to pre-configure the environment for the user by providing the above two pieces of information and then distributing the file you may use the following:

**File Name: com.rsaeks.JSS-Restrictions-Removal-Tool.plist**  
**Key Name:** kJSSURL  
**Data Type:** String  
**Value:** URL to your JSS

**Key Name:** kexclusionGID  
**Data Type:** String  
**Value:** Group ID number of your exclusion group

**Key Name:** kJSSUsername  
**Data Type:** String  
**Value:** Username for logging into the JSS. If you use a service-based account you may provide this username for the user

# End-User Usage
## Check connectivity
Enter in the address for you Casper Server and click the "Check Connection" Button. This will make sure we can reach your system. Once connection is verified, the status indicator will change to green and the Remove / Re-Apply buttons on the bottom will become available. The address may be provided for you ahead of time.

## Supply information
Enter in the provided Exclusion Group ID number, username and password. Some of this information may be provided for you ahead of time or filled in.

## Troubleshoot Device
When you are ready to troubleshoot a device, enter in the Serial Number and click the appropriate button. There will be a status indicator below the button to let you know if there is an issue as well as information about any error encountered.

## Save Settings
You may save the Casper Server address, Exclusion Group and your username by clicking the "Save Settings" button.
