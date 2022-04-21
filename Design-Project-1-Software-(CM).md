## PI Hub

### MYKodo DEPRECIATED (See [[Thingspeak]])

The installation with the following commands. This may take some time.

```
curl -L https://kizniche.github.io/Mycodo/install | bash
```

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/pics/MI%201.PNG)

Once the instilation is complete navigate to the address that is given at the end of the install. In this case it was 192.168.1.104 and create a new user for Mycodo. 

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/pics/MI%202.PNG)

This is as far as we can go without setting up the inputs which we will be doing later on once we get the required equipment. 

### Cockpit Client

To install Cockpit use the following commands 

```
sudo apt install cockpit
systemctl status cockpit.socket 
```
The rest of this is done in Pi Management


## Pi-MAnagement

### Cockpit Controller


To install Cockpit use the following commands 

```
sudo apt install cockpit
systemctl status cockpit.socket 
```
![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/pics/CP%201.PNG)

Now browser to the management ip address with port 9090. Log in and select the box that gives your permissions in the manager. navigate to dashboard and select add new server and enter the info for pi-hub

![](https://github.com/ArtTHEbard/Hydro-Pi-nics/blob/main/pics/CP%202.PNG)

## Errors

The Pi's hard drives were  partitioned wrong out of the box and we needed to repartitions them to access the full 32 gbs. 
