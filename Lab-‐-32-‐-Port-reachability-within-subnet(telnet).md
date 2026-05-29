# Port reachability within subnet(telnet)

If we want to check port reachability, then we have to first see if the telnet command is working.
 
<img width="975" height="166" alt="image" src="https://github.com/user-attachments/assets/4d8048de-a248-4a5d-bfdb-222f60da939b" />


Our command isn't working here. Because that command is not installed in our server. So, we have to install that command first by the following 
command-

```
Yum install telnet
```
 
<img width="975" height="438" alt="image" src="https://github.com/user-attachments/assets/be8b9868-586e-4efb-8191-99a353cf9ee5" />


But our command is stuck here. Sowe needs to troubleshoot the security rules inside security list.

<img width="975" height="301" alt="image" src="https://github.com/user-attachments/assets/45787928-05c2-4005-b0e8-aca6e46320bc" />

 
As we can see, there is only the ICMP Protocol. So we have to add TCP Protocol here. Then our command will work again.

 
<img width="975" height="384" alt="image" src="https://github.com/user-attachments/assets/46e18cf5-7eaa-495f-9d06-a3ca04cf7987" />


After adding the rule telnet installed successfully.

<img width="975" height="512" alt="image" src="https://github.com/user-attachments/assets/2988c024-203a-4c4f-92d0-2f69685ee22e" />
 

Now our telnet command is working properly.
 
<img width="673" height="185" alt="image" src="https://github.com/user-attachments/assets/08d93ff0-9eb1-4e8b-a71b-2d80bfa5dc65" />


**The next step is to validate port connectivity between the source server and the target server. Specifically, we need to confirm that the source server can establish a connection to the target server on port 22. **

But when we are checking the connectivity of the target server on port 22, it is not connecting.
 
<img width="657" height="326" alt="image" src="https://github.com/user-attachments/assets/57ea0c40-07d3-483e-995e-9f8322f77291" />


So we have to add a security rule to the security list. So that the target server will connect to port 22.

**In the Ingress rule**

**Source CIDR – Source Server IP**

**IP Protocol - TCP**

**Destination Port range - 22**

<img width="975" height="370" alt="image" src="https://github.com/user-attachments/assets/b1c7d7d8-7198-4a95-80b2-233ba68b5a53" />



**In the egress rule**

**Destination CIDR- Target Server IP**

**IP Protocol – TCP**

**Destination Port range- 22**

 
<img width="975" height="375" alt="image" src="https://github.com/user-attachments/assets/51c54c6d-c01e-429f-8a2f-439833640ccc" />

 

After adding the required security rule, the server was able to successfully connect to the source server on port 22. 

<img width="813" height="567" alt="image" src="https://github.com/user-attachments/assets/406956ba-60e2-4666-b057-2522d47094ae" />

 
