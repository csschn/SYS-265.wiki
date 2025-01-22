# fw01
* Can access pfsense config by going to https://10.0.5.2 on wks01
* Hostname: fw01-connor
* Domain: connor.local
* DNS: 8.8.8.8
* Do not block RFC1918
* can set ip through options console popping up
* test config by using "ping -c1 google.com"

# wks01
* create new named admin user
* can set new ip through looking at interfaces and changing properties
* add to domain

# ad01
* set up computer with basic config
* install AD services
* Install Forest

# MGMT01
* Initial Config, similar to other machines
* Install Remote Server Administration Tools
* Add AD01 through server manager
* Can add reverse lookups/ptrs in DNS Manager within Server Manager

# Three terms
* Forest
> similar to domain, group of computers
* DNS Server Resource Record Command
> Ran into difficulty getting it to work for PTRS, but worked for A records
* Powershell config
> Learned how to config using powershell/through command line and skip guis