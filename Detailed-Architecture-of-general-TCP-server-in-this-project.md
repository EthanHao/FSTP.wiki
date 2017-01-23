###1. Description
As a tcp server, the basical requirements are mainly as following  
* accepting as many clients as it can (required)   
* recieving data from these clients  (required)    
* sending data back  (required)   
* sending data to other servers (optional)  
* recieving data from other servers (optional)  
* recieving instruction data from the management platform (required) 
* reporting status data to the management platform periodically (required)  

###2. Basic Thread and Process Model
[[https://github.com/EthanHao/FSTP/blob/master/Wiki/es_thread.png|alt=thread]]

###3. Basic Class Diagram
[[https://github.com/EthanHao/FSTP/blob/master/Wiki/server_class-diagram.png|alt=thread]]