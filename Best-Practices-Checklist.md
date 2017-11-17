Wiki: [[Home]] > [[Tips and Tricks]]
# Environment Settings
* Create empty coloured rows on the spread sheets to group settings.  For example:
  * Receive Locations
  * Send Ports
  * Users and Groups
  * Hosts
  * Tracking
  * BT360Deploy
* If a setting value for an environment is the same as the default value, leave the cell blank.
* In local development environments, set the send port retry count to 0 and decrease timeouts.  
* Define and use a standard set of Tracking settings from SettingsFileGenerator.xml for all Receive Ports and Send Ports.