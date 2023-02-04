# Introduction
This page contains notes for setting up and configuring Taky on Ubuntu


## Installation
```
sudo python3 -m pip install taky
```


## Setup
```
sudo adduser --no-create-home --disabled-password --disabled-login taky
sudo takyctl setup --host atak.kartographia.com --public-ip 50.211.149.102 --user taky
```


## Configuration
```
sudo vi /etc/taky/taky.conf
```


## Start/Stop Server
```
takyctl status
systemctl stop taky
systemctl start taky
```


## Add Users
Run the following command to generate a client certificate for ATAK/Wintak/TAKTracker
```
sudo takyctl build_client mark
```
This will generate a zip file that a client app like ATAK will "Import"


## Source Code
```
/usr/local/lib/python3.10/dist-packages/taky/
```