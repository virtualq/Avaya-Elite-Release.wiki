The [CM Configuration](https://github.com/virtualq/Avaya-Elite-Release/wiki/Configuration#cm-configuration) is obtained as following:  
  
### CM Username & Password Details 
Login to the CM Interface and Create the following user with the following privileges  
  
![CM portal](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/aesCreateUserForVQ.png)  
  
  
### Variable Configuration:
Edit the Vars.xml for configuring the Variables  

```xml
<sec_prefix>https://</sec_prefix>
<AesFlag>true</AesFlag>
```
  
  
### AesFlag=true
If AesFlag is set to true then the Application will use SMS Webservice from AES to update the variables and the Variable Assignments and position will be required  
Multiple tags can be used for all the variables in the VDN Tag list  

```xml
<VE>
    <assignment>Assignment_3</assignment>
    <position>73</position>    
</VE>
```

The Variables can be Created anywhere in the CM by using the change variable command  
  
![vectorChangeVQ](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/VectorChangeVQ.png)  
  
Open AES SMS page by opening https://aesIPAddress/smsxml/smsxml_test.php  
  

![smsPortal](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/smsProtal.png)  
  
Get the Assignment and Position of each variable  
CMLogin ID: CM User@CM IP Address  
Password: CM Password  
SMS Host : http://aesIPAddress  
  
  
### AesFlag=false
  
If AesFlag is set to False, then the Application will use CM directly using an SSH session to write the variables. Each variable in the VDN Tag list needs to be the first Variable on any page.  
  
![variableCM](https://github.com/virtualq/Avaya-Elite-Release/blob/master/Docs/imges/virtualQvaribaleOnCM.png)  
  
Description: VirtualQ  
Type: value  
Assignment: 0   


