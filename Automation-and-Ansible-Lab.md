Received help on this lab from Hannelore S.

# Lab Setup
* Refer to previous wikis regarding nmtui/ubuntu setup with netplan
* Refer to previous wikis regarding user creation/group adding


# Ansible Installation
1. Use the following command to install ansible:
`sudo apt install ansible sshpass python3-paramiko`

2. Create /etc/sudoers.d/sys265 on each system using nano

3. Enter following line into that file

`deployer       ALL=(ALL)      NOPASSWD: ALL`

4. Generate keypair with passphrase, copying over public keys using `ssh-copy-id`


# Ansible Use

* `ansible all -m ping -i inventory.txt`
* `ansible all -a id -i inventory.txt`
* `ansible webmin -m ping -i inventory.txt`
> * 
![image](https://github.com/user-attachments/assets/3069d7a5-31c3-4f5f-bab7-0f542334c490)
* ansible-galaxy install semuadmin.webmin -p roles/

# Ansible Config/Playbook Files

## List of .yml files used during troubleshooting/attempting builds
* 
![image](https://github.com/user-attachments/assets/b9b05e7a-2654-479d-9918-4540309be74d)

* 
![image](https://github.com/user-attachments/assets/a219bfdb-e2b1-49b0-955b-cbb287f17374)

* 
![image](https://github.com/user-attachments/assets/34e46dd7-e2e7-4f62-ac80-efe284ea17fb)

* 
![image](https://github.com/user-attachments/assets/eae6c648-f772-47f3-babd-4fd566eefb7a)

* 
![image](https://github.com/user-attachments/assets/a0b86dd3-b441-4d28-8f99-86e8613e753b)

* 
![image](https://github.com/user-attachments/assets/8d27a643-9258-4806-ae33-30a0483a151e)

* 
![image](https://github.com/user-attachments/assets/2b0d91df-7115-4f34-95a9-bd7e1f69cd22)



