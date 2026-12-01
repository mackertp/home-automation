# Broadlink RM4 Pro Setup

This document walks through how to setup the RM4 Pro and then learn the shade controls through Home Assistant. If you are using any remote controlled shade that has a 433 MHz radio frequency, this Broadlink device is a great option as it has an out-of-the-box integration in Home Assistant.

<img src='../../pictures/hardware/broadlink_rm4.png' alt='Broadlink RM4' width='200'>

## Connect the RM4 to Wi-Fi

Unbox the RM4 and plug it into an available outlet near your shade(s). You will need to download the [Broadlink app](https://apps.apple.com/us/app/broadlink/id1450257910) on your phone/tablet and create an account.

<img src='./software/broadlink_app.jpg' alt='Broadlink App' width='200'>


On your phone, ensure you are connected to the same network as the Pi running Home Assistant then tap "Add Device". Select "Universal Remote / RM4 Pro", follow the prompts to pair, then connect with your Wi-Fi password. Your device should now show up in your Broadlink app's Home page. 

<img src='./software/broadlink_devices.jpg' alt='Broadlink Devices' width='200'>

## Add RM4 to Home Assistant

From Home Assistant, go to Settings -> Devices & Services -> Add Integration. Search and select Broadlink. Your device may be automatically discovered, if it isn't enter the IP address for your RM4 (available in Broadlink app or through [your router's IP allocation page](http://192.168.1.254/cgi-bin/ipalloc.ha)).

<img src='./software/ha_broadlink.png' alt='Broadlink App' width='400'>

## Learn Controls in Home Assistant

In Home Assistant, go to Settings -> Tools -> Actions and search for "Learn Remote Command". Select the RM4 as the target and then name entity you want to control and a command (e.g. Living Room Shade and Up, Down, or Stop). Use RF for type and give a brief timeout:

<img src='./software/ha_learn_remote.png' alt='Learn Remote' width='800'>

Click the "Perform action" button then click the corresponding command you want to learn on the physical remote that came with your shade. Repeat this process until you have successfully learned the Up, Down, and Stop commands (this can be a little finicky, but should give you a success message in Home Assistant).

## Create Scripts in Home Assistant

Once the three commands are learned, they can be used in Home Assistant scripts, created by going to Settings -> Automations & scenes -> Scripts:

<img src='./software/create_scripts.png' alt='Scripts' width='800'>

Create a script for each that defines a send action from the RM4 (target), then defines the custom device and command you named when learning the controls in the step above.

<img src='./software/ha_script.png' alt='Scripts' width='800'>


With scripts configured, next read the [Cloudflare Tunnel document](./Cloudflare%20Tunnel.md) to configure remote access so that your Google Home is able to call your Home Assistant scripts.