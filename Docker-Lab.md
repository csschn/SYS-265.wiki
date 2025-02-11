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