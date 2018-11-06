The [AES Configuration](https://github.com/virtualq/Avaya-Elite-Release/wiki/Configuration#aes-server-configuration) is obtained from the AES Web Interface https://aesipaddress.  
  
### AES Port (unsecureport)
  
Login to AES and Goto Networking - > Ports. Please check the Unencrypted port is enabled  
![aes1](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/aesportal1.png)  
  
Goto Security - > Standard Reserved Ports. Please make sure that the HTTP Port 80 is enabled.  
  
![aes2](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/aesportal2.png)  
  
  
### AES Username & Password (username & password)
  
Login to AES and Goto User Management - > List All Ports. Create a user with the following settings  
![aes3](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/aesportal3.png)  
  
Goto Security - > Security Database -> CTI Users -> List All Users > Edit  
  
![aes4](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/aesportal4.png)  
  
Make sure that user has the Access to monitor the VDNs  
  
  
### CM Switch Name (switchname)
  
Login to AES and Goto Communication Manager Interface - > Switch Connections. The CM Name can be retrieved from the Connection Name. In case of multiple CM, separate application needs to be run. 
  
![aes5](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/aesportal5.png)  
  
The IP address can be retrieved by pressing the Edit Connection Button  
  
  
### AES Protocol Version (aesprotocolversion)
  
The AES version can be obtained by logging into the AES Web Interface. It will appear on the top right corner
  
![aesVersion](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/aesversion.png)  
  
Possible Versions 

3.0          
3.1            
4.0            
4.1            
4.2            
5.2            
6.1            
6.2            
6.3            
6.3.1          
6.3.3          
7.0  
For Version 7.1 please use 7.0 as the version number  
  
