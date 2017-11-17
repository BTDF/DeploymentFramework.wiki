Wiki: [[Home]] > [[Tips and Tricks]]
## Requirement
On your development machine, you want to test an https receive location secured in IIS using a certificate.  If you try using https://**localhost**/Service/MyService.svc you will receive an error such as “SecurityNegotiationException: Could not establish trust relationship for the SSL/TLS secure channel”.  

## Solution
Inject the machine name into the Environment Settings file using an [xmlpreprocessor property](http://xmlpreprocess.sourceforge.net/content/properties.htm).

https://**${_machine_name}**/Service/MyService.svc

## References:
* Original Source: https://biztalkdeployment.codeplex.com/discussions/244097
* Note: not all xmlpreprocess properties are yet supported by BTDF: https://github.com/BTDF/DeploymentFramework/issues/436