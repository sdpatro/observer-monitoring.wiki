Welcome to the observer-monitoring wiki!

As given in the readme file, the architecture is laid out as following: 
**Remote sender** is supposed to run on the remote system which sends the monitoring data on a per-second basis.
**Root/central server** has five components:
* **TCP listener** is the receving endpoint of the TCP connection between the root server and multiple remote senders.
* **Dashboard server** is the website hosting server.
* **Simulation server** is the server doing browser automation testing.
* **Live server** is the server for sending realtime monitoring.
* **Compute server** is for fetching statistical data and other computation purposes.
  
*Addresses associated with the servers:*
+ **Remote sender** : [REMOTE_IP_ADDRESS]:8888
+ **TCP listener** : [ROOT_IP_ADDRESS]:8889
+ **Dashboard server** : [ROOT_IP_ADDRESS]:9000
+ **Simulation server** : [ROOT_IP_ADDRESS]:9001
+ **Live server** : [ROOT_IP_ADDRESS]:9002
+ **Compute server** : [ROOT_IP_ADDRESS]:9003 