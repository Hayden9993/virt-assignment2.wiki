My openstack assignment code can create, start, stop, destory and show status of 3 different vm's and their key infrastructure.
  
I have focused on seperating out each action into seperate functions especially in the case of working with the vm's as I had to create multiple.
  
![image](https://github.com/user-attachments/assets/f904f67e-91c2-47b6-9709-cb7bba89553b)
  
For example this createVM function which is called multiple times in the create function. This code is well commented already  and describes the process of checking if the server exists by querying the catalyst cloud api through openstack proxy methods. Then defining key vm features such as image type and associated network before finally returning the created server. The two seperate successful returns are for the two cases where either an optional ssh key is provided. A special quirk of these functions is the return 0. This is something I designed so that if an error occurs the function returns 0 otherwise it returns whatever its supposed to. This allows me to use simple logic like ```if network:``` to check if the network was successfully made or if it returned an error. This allows me to control whether dependant components are deployed based on the out come of a previous dependency.
  
![image](https://github.com/user-attachments/assets/8c839507-2dcf-457f-a2bc-265a8292f702)
  
In this above section of the create function, I am showing the network, the public network, and the vm's being created. A small detail here as due to having to use the private network for labs due to limited resources on our subscription, the network section here is after initially attempting to create a network that is doomed to fail and this is but a failsafe. The ```if not:``` and ```if web_server``` sections show handling the returned create functions for the vms and such handling either an error case and a failed creation, in which case it returns a helpful message, or a success and a message confirming the creation of that resource.
  
Heres an example of the code being run with the status parameter:
  
![image](https://github.com/user-attachments/assets/82b92139-714f-463e-ad74-a01bd1840225)
  
  

