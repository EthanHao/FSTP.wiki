###How to Login the Ftp:  
ftp://140.192.34.65 UserName: ftpuser

###How to connect to the Redis  
the address of one instance of Redis is 140.192.34.65:6400   
by the way we need to modify the firewall through the **iptables** and **ip6tables** tool.  
like we can open the port 6400 through this command  
>sudo ip6tables -A INPUT -p tcp -m tcp --dport 6400 -j ACCEPT