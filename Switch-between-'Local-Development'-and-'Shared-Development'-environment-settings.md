Wiki: [[Home]] > [[Tips and Tricks]]
# Requirement
Most of the time when developing with BizTalk, you want to isolate your dependencies on external systems and services.  So you stub them out to work in a localised way.

However, every so often, you still need to connect to real developer instances of the source and target endpoints\services.  For example, you may need to:
* (Re)generate a schema.
* You may be asked to send a message to see if everything still works.
* You might want some messages sent to BizTalk to get confidence that everything still works.

# Solution
The BTDF environments spread sheet out-of-the-box gives you two environments:
•Local Development - Exported_LocalSettings.xml -> Work in a localised environment - external systems are stubbed. 
•Shared Development - Exported_DevSettings.xml -> Work with service developers - point to their developer service instances. 

In order to switch between the two environments, add the following to your .btdfproj file.
```
 <!-- Un-comment this line to use the shared developer settings -->
 <!-- <DeveloperPreProcessSettings>$(MSBuildProjectDirectory)\EnvironmentSettings\Exported_DevSettings.xml</DeveloperPreProcessSettings> -->
```

# References
Original Source: https://biztalkdeployment.codeplex.com/discussions/353808
