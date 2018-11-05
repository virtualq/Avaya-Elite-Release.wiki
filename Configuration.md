Edit the Config.XML file in a Notepad Editor  
  
![config](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/wiz3.png)  
  
Configure the XML File  
  

```xml  
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <general>
    <isMonitorEnabled>true</isMonitorEnabled>    
    <isUcidEnabled>false</isUcidEnabled>
    <UseExtAppToWrite>true</UseExtAppToWrite>
    <path>C:\Program Files (x86)\VirtualQ\Service\</path>
    <wdelay>200</wdelay>
    <params>200</params>
  </general>
  <aesserver>
    <ipaddress>10.1.0.133</ipaddress>
    <unsecureport>4721</unsecureport>
    <username>avaya</username>
    <password>avayapassword</password>
    <switchname>CM</switchname>
    <switchIpInterface>10.1.0.113</switchIpInterface>
    <aesprotocolversion>6.3.3</aesprotocolversion>
    <sessioncleanupdelay>60</sessioncleanupdelay>
    <sessionduration>300</sessionduration>
  </aesserver> 
  <vdns>
    <vdn>
      <normalvdn>9850,9851</normalvdn>
      <highvdn>9889</highvdn>
      <skill>1</skill>
      <splitExten>0000</splitExten>     
      <lineID>3069</lineID>
      <lineGroup>212</lineGroup>
      <IsActiveVar>VE</IsActiveVar>
      <virtualqconfiguration>
		  <apikey>DSH2XzCCAeu44MhT29xj</apikey>
		  <apibaseaddress>https://api.virtualq.io</apibaseaddress>
		  <enabled>true</enabled>
		  <proxyadd>NA</proxyadd>
		  <proxyport>0</proxyport>
		  <proxyuser></proxyuser>
		  <proxypass></proxypass>
	  </virtualqconfiguration>  
    </vdn>
  </vdns>
  <CM>
    <ip>10.1.0.113</ip>
    <user>smstest</user>
    <password>smstest01</password>
    <pin></pin>
    <delay>30</delay>
    <reasons>ACD,Avail</reasons>
  </CM>
</configuration>
```  


### General Configuration

| Parameter | Value | Description | 
| --- | --- | --- |
| isMonitorEnabled | true\false | - Enable or Disable AES Monitoring to update Queue Events.<br>- AES Server parameters must be configured for this to work.<br>- The High VDN Must also be configured to be monitor the events |
| isUcidEnabled	| true\false | - Enables the UCID Database Insertion<br>- The UCIDInsert.exe.config must be configured to enable insertion into the Database <br>- isMonitorEnabled needs to be enabled for this parameter to work |
| UseExtAppToWrite | true\false | - This value must be set to true for the application to update the Activation Variable in the CM <br>- The CM Parameters must be configured to this to work.<br>- The AES Parameters need to be set if AesFlag is set to true in vars.xml |
| path | %InstallDIr | - This parameter must be set to the path where the Service has been installed <br>- The default value is “C:\Program Files (x86)\VirtualQ\Service” |
| wdelay | 200 | - Internal Parameters used if UseExtAppToWrite<br>- Changing of this parameter is not recommended unless requested by the Admin |
| params | 200 | - Internal Parameters used if UseExtAppToWrite<br>- Changing of this parameter is not recommended unless requested by the Admin |


### AES Server Configuration

| Parameter | Value | Description | 
| --- | --- | --- |
| ipaddress | x.x.x.x | - IP Address of the AES. (Virtual IP Address in case of HA ). <br>- Set the Value to "NA" if isMonitorEnabled is set to false & AesFlag is set to false in vars.xml
| unsecureport | 4721 | - AES Port (Non Secured). <br>- Can be Set to blank if ipaddress is set to “NA”
| username | | - Username of the CT User. <br>- Can be Set to blank if ipaddress is set to “NA”
| password | | - Password of the CT Password. <br>- Can be Set to blank if ipaddress is set to “NA”
| switchname | | - CM Switch Name configured in AES. <br>- Can be Set to blank if ipaddress is set to “NA”
| switchIpInterface | x.x.x.x | - IP Interface of the Switch. <br>- Can be Set to blank if ipaddress is set to “NA”
| aesprotocolversion | 6.3.3 | - Version of the AES. <br>- Can be Set to blank if ipaddress is set to “NA”
| sessioncleanupdelay | | - Clean Up delay must be set to 180. <br>- Can be Set to 0 if ipaddress is set to “NA”
| sessionduration | | - Session Duration must be set to 60.  <br>- Can be Set to 0 if ipaddress is set to “NA”
  
[AES Configuration Setup](https://github.com/virtualq/Avaya-Elite-Release/wiki/AES-Parameters-Reference#aes-port-unsecureport) tells how above AES configurations can be acquired.  
   
  
### VDN Configuration
  
| Parameter | Value | Description | 
| --- | --- | --- |
| normalvdn | 0000 | - Normal VDN required for Monitoring if IsUcidEnabled is set to true<br>- Multiple VDNs can be given separated by comma | 
| highvdn | | High VDN required for monitoring of the call to update VirtualQ when the agent picks up the call |
| skill | |  - Skill of the queue for which the stats need to be collected<br>- This value is required and needs the CM Parameters to be configured |
| splitExten | 0000 | Not Required anymore |
| lineID | |  VirtualQ LineID that corresponds to the skill |
| lineGroup | |  VirtualQ  LineGroup that corresponds to the skill | 
| IsActiveVar | |  - Variable to Set the ISActive on the CM against the skill. <br>- Write permissions are required on CM for this option to work |
  
  
### CM Configuration
| Parameter | Value | Description | 
| --- | --- | --- |
ip | x.x.x.x | IP Address of the CM 
user | | - CM Username with right to run monitor bcms, status and list commands.<br> -Write permissions will be required
password | | CM Password
pin | | Leave Blank if not required 
delay | 30 | Interval in seconds after which the CM stats are retrieved 
reasons | | -Reasons for which the agent will be considered as staffed <br> -Multiple reasons can be provided separated by comma 
  
[CM Configuration Setup](https://github.com/virtualq/Avaya-Elite-Release/wiki/AES-Parameters-Reference#cm-username--password-details) tells how above AES configurations can be acquired.  
  
  
### virtualQ Configuration

| Parameter | Value | Description | 
| --- | --- | --- |
apikey | | Key provided by VirtualQ Dashboard Interface
apibaseaddress | | https://api.virtualq.io
enabled | true\false | Needs to be set to true
proxyadd | NA | - Give the proxy Value if proxy is required <br>- NA if not required 
proxyport | 0 | Proxy Port- 0 if not required
proxyuser | | Proxy Port
proxypass | | Proxy Password