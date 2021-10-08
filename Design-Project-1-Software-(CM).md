## PI Hub

### MYKodo

The installation with the following commands. This may take some time.

```
curl -L https://kizniche.github.io/Mycodo/install | bash
```

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/MI%201.PNG)

Once the instilation is complete navigate to the address that is given at the end of the install. In this case it was 192.168.1.104 and create a new user for Mycodo. 

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/MI%202.PNG)

This is as far as we can go without setting up the inputs which we will be doing later on once we get the required equipment. 

### Cockpit Client

To install Cockpit use the following commands 

```
sudo apt install cockpit
systemctl status cockpit.socket 
```
image 1


## Pi-MAnagement

### Cockpit Controller


To install Cockpit use the following commands 

```
sudo apt install cockpit
systemctl status cockpit.socket 
```
![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/CP%201.PNG)

Now browser to the managment ip address with port 9090. Log in and select the box that gives your permissions in the manager. navigate to dashboard and seleted add new server and enter the info for pi-hub

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/CP%202.PNG)

## Errors

The proper disk space was not given with the install of raspian so we needed to fix this. I set it as step one as it is less of an error and more of a step that needs to be done. 
## Expanding disk space

We need to make sure that the Pis have all of there storage available. This step will ensure that the rest of the storage can be used. 

```
sudo raspi-congif
```
Then select the following in the menu 

advanced options 
advanced file systems
finish

It will now restart
This needs to be doen on both Pis
