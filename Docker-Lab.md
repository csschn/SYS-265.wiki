# Lab Deliverables
1. Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu. 

2.  Confirm the Docker Service is running and provide a screenshot similar to the one below.

3.  Confirm that your sudo user can access and print out version information

4.  After running the docker hello world application as your named user & providing a screenshot similar to the one below, explain what has happened?

5.  Provide a screenshot similar to the one below that shows the docker-compose version.

6.  Provide a screenshot similar to the one below showing your "Hello Message":

7.  Provide a screenshot similar to the one below and an answer to the question:  Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

8.  Research the docker run command.  What does the -d and -P mean?

9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)

10.  Provide a screenshot showing a completed Wordpress installation that contains reference to the course and your name.  You should be accessing it by hostname and not IP address.

[Completed Deliverables Document](https://docs.google.com/document/d/1H9zhDxmD89WVuOZbXLxGzkb0dcVvXpkpspmmS-JeHwA/edit?usp=sharing)

# Configuring Netplan on Ubuntu Systems

## Netplan Setup For docker01-connor
![image](https://github.com/user-attachments/assets/948963e4-c4df-43c7-9f6d-d880cc39d817)
* ens160 is network device
* dhcp4 needs to be disabled so this can be manually configured
* addresses details the ip for the machine
* routes helps define the gateway
* nameservers details a search domain/DNS server to connect to


# Adding Sudo User in Ubuntu
* "sudo adduser [user]" to add user
* "sudo usermod -aG sudo [user]" to add specific user to sudo group

# Important Docker Commands
* "docker ps" - details what containers/images are running
* "docker run" - runs a docker image
* "docker images" - details what images you have on the docker
* "docker-compose" - composes a loaded docker image using compose file
* "docker version" - shows version of docker software