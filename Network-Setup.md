# Network Setup

This page details how to setup the network on your Mac or Windows machine to allow you to connect to the Raspberry Pi and share an internet connection with it.

## Windows

## Mac

1. Connect to the Pi's ethernet port via a USB-to-ethernet converter or USB-C dock.
2. Go to System Settings->Network and note the name of the ethernet interface (e.g `USB 10/100 LAN`).
3. Go to System Settings->General->Sharing.
4. Turn on Internet Sharing.
5. A window should pop up confirming that you want to turn on internet sharing. Hit "Configure".
6. A list of network interfaces should pop up. Find the one from step 2 and toggle it on. 
7. At the top of the box, toggle on the Internet Sharing.
8. Go back to System Settings->Network and click on the ethernet interface.
9. Go to Details->TCP/IP and configure the following:

    a. Set `Configure IPv4` to "Manually".
    b. Set `IP address` to 10.42.0.1
    c. Set `Subnet mask` to 255.255.255.0

10. Finish by clicking OK. If done correctly, you are now connected to the Pi while simultaneously sharing your computer's internet connection with it!