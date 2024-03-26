Flow Production Tracking creates an event log entry for every action that happens on your Flow Production Tracking site. You can see these events in your site, as well as through the Flow Production Tracking API. In addition to simply seeing your event history, you can write your own event listener scripts to poll the EventLog and act on certain events you care about. Your script can execute other internal scripts in your pipeline, use the Flow Production Tracking API to update data Flow Production Tracking or both.

The event trigger framework is a daemon process that runs on a server and monitors the Flow Production Tracking event stream. When events are found, the daemon hands the events out to a series of registered plugins. Each plugin can process the event as it wishes.

## IMPORTANT NOTICE

This system doesn't guarantee event delivery. Please read the section on [Event Backlogs](wiki/Technical_Overview#event-backlogs). If guaranteed event delivery is required, please consider using [Webhooks](https://help.autodesk.com/view/SGDEV/ENU/?contextId=WE_WEBOOK_GUIDE) which weren't a thing when this framework was written over 10 years ago.

## Contents

* [Installation](wiki/Installation)
    * [System Requirements](wiki/Installation#wiki-System_Requirements)
    * [Installing the API](wiki/Installation#wiki-Installing_Shotgun_API)
    * [Installing shotgunEvents](wiki/Installation#wiki-Installing_shotgunEvents)
        * [Cloning the source](wiki/Installation#wiki-Cloning_Source)
        * [Downloading the archive](wiki/Installation#wiki-Downloading_Archive)
    * [Windows Specifics](wiki/Installation#wiki-Windows_Specifics)
* [Configuration](wiki/Configuration)
    * [Edit shotgunEventDaemon.conf](wiki/Configuration#wiki-Edit_shotgunEventDaemon_conf)
        * [Flow Production Tracking Settings](wiki/Configuration#wiki-Shotgun_Settings)
        * [Plugin Settings](wiki/Configuration#wiki-Plugin_Settings)
        * [Location of shotgunEventDaemon.conf](wiki/Configuration#wiki-Location_of_shotgunEventDaemon_conf)
    * [Testing the daemon](wiki/Configuration#wiki-Testing_the_Daemon)
    * [Running the daemon](wiki/Configuration#wiki-Running_the_Daemon)
        * [A Note About Logging](wiki/Configuration#wiki-A_Note_About_Logging)
    * [Common Errors](wiki/Configuration#wiki-Common_Errors)
    * [List of Configuration File Settings](wiki/Configuration#wiki-List_of_Configuration_File_Settings)
        * [Daemon Settings](wiki/Configuration#wiki-Daemon_Settings)
        * [Flow Production Tracking Settings](wiki/Configuration#wiki-Shotgun_Settings)
        * [Plugin Settings](wiki/Configuration#wiki-Plugin_Settings_details)
        * [Email Settings](wiki/Configuration#wiki-Email_Settings)
* [Plugins](wiki/Plugins)
    * [registerCallbacks function](wiki/Plugins#wiki-registerCallbacks_function)
    * [Callbacks](wiki/Plugins#wiki-Callbacks)
    * [Logging](wiki/Plugins#wiki-Logging)
    * [Building Robust Plugins](wiki/Plugins#wiki-Robust)
* [API](wiki/API)
    * [registerCallbacks](wiki/API#wiki-registerCallbacks)
    * [Registrar](wiki/API#wiki-Registrar)
    * [Callback](wiki/API#wiki-Callback)
* [Technical Details](wiki/Technical_Overview)
    * [Event Types](wiki/Technical_Overview#event-types)
    * [Plugin processing order](wiki/Technical_Overview#wiki-Plugin_Processing_Order)
    * [Sharing state](wiki/Technical_Overview#wiki-Sharing_State)
    * [Event Backlogs](wiki/Technical_Overview#event-backlogs)
* [Example Plugins](wiki/Example-Plugins)
    * [Plugin Template](wiki/Example-Plugins#1-code-template)
    * [Plugin Example 1: New Entities](wiki/Example-Plugins#2-note-subject-renaming)
    * [Plugin Example 2: Create Notes for Retired Entities](wiki/Example-Plugins#2-field-deletion-warning)


## Known Issues

- When processing a large amount of items through a batch process. The resulting
  events may not be processed. There is code to address this but it is rather
  new and might not be completely bug free.

If you would like to submit issues please go to the [GitHub issues
page](http://github.com/shotgunsoftware/shotgunEvents/issues).


## Going forward

Here is some stuff that could be changed or added going forward:

- Parallelize the processing of events. A tough one considering possible event
  dependencies.
- Pass all data to the callbacks using a context object for better future
  scalability.
- Allow for late creation of the Flow Production Tracking connections on access by the callback.
- Make config reading more robust.