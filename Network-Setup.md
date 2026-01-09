# Network Setup

This page details how to setup the network on your Mac or Windows machine to allow you to connect to the Raspberry Pi and share an internet connection with it.

## Windows

## Mac

1. Connect to the Pi's ethernet port via a USB-to-ethernet converter or USB-C dock.
2. Go to System Settings->Network and click on the ethernet interface (e.g `USB 10/100 LAN`).
3. Go to Details->TCP/IP and configure the following:

    a. Set `Configure IPv4` to "Manually"
    b. Set `IP address` to 192.168.2.1
    b. Set `Subnet mask` to 255.255.255.0

4. Go to System Settings->General->Sharing.
5. Turn on Internet Sharing.
6. A window should pop up confirming that you want to turn on internet sharing. Hit "Configure".
7. A list of network interfaces should pop up. Find the one from step 2 and toggle it on. 
8. At the top of the box, toggle on the Internet Sharing.
9. Finish by clicking OK.

## Testing

To test that these steps were successful, open up a terminal and enter the following command:

```
ssh pi@192.168.2.2 "ping google.com"
```

It should ask for a password. The default password for the pi is `cpsvip42`. After entering the password the terminal should print a ping response every second.

### Troubleshooting 

If the command never asks for a password but instead hangs and eventually prints the error `ssh: connect to host 192.168.2.2 port 22: Network is unreachable` that probably means you did something wrong in setting up the interface (step 3 for MacOS).

If you put in the password, but it still hangs and eventually prints the error `ping: google.com: Temporary failure in name resolution` that probably means you did something wrong when setting up network sharing.
