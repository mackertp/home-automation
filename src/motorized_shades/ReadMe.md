# Motorized Shades Project

This project uses Home Assistant to accept voice commands that control the shades on the main floor of the house. There are two shades to configure, a Living Room roman shade that will be controlled through a [BroadLink RM4 Pro](https://www.newegg.com/p/0YH-053W-00002?item=9SIC75JM1T3819&utm_source=transactional&utm_medium=email&cm_mmc=TEMC-Order-Confirmation-_-9SIC75JM1T3819-_-103399&utm_campaign=TEMC-Order-Confirmation-_-9SIC75JM1T3819-_-103399) and a Sliding Door shade that uses Hunter Douglas' [PowerView Hub Gen 2](https://www.ebay.com/itm/336212817396?chn=ps&norover=1&mkevt=1&mkrid=711-173151-913341-5&mkcid=2&mkscid=101&itemid=336212817396&targetid=2451667593817&device=c&mktype=pla&googleloc=9016785&poi=&campaignid=24181850127&mkgroupid=196604410981&rlsatarget=aud-1297900594210:pla-2451667593817&abcId=10813846&merchantid=5545017498&gad_source=1&gad_campaignid=24181850127&gbraid=0AAAAAD_QDh8AQLZI-RxCD7LpzLKnlCcwz&gclid=CjwKCAiAt6_YBhA7EiwAeGntHMTIMng1STNVRZu9vL4_Z0TN1eRHMH8lKmJ5hmygAY8-0b3yvQgnlBoCD7EQAvD_BwE).

## Shades

| Shade | Picture | Remote | RF Signal Router |
| --- | :---: | :---: | :---: |
| Living Room | <img src='../../pictures/shades/living_room.png' alt='Living Room' width='180'> | <img src='../../pictures/shades/dooya_remote.png' alt='Living Room Remote' width='85'> | <img src='../../pictures/hardware/broadlink_rm4.png' alt='Broadlink RM4' width='250'> |
| Sliding Door | <img src='../../pictures/shades/sliding_door.png' alt='Sliding Door' width='180'> | <img src='../../pictures/shades/hunterdouglass_remote.png' alt='Sliding Door Remote' width='150'> | <img src='../../pictures/hardware/hd_powerview.png' alt='Hunter Douglas PowerView' width='250'> |

## Configuration

There are three markdown files that detail how you configure your software so that custom voice commands can control your shades:

1. **Broadlink RM4 Pro** - How to setup the universal remote, connect it to Home Assistant OS and learn the open, close, and stop controls from the original remote.
---
2. **Cloudflare Tunnel** - How to setup a Cloudflare Tunnel to route traffic through a custom domain purchased on Squarespace. Allows remote access to Home Assistant through HTTPS so that we can send and receive data from Google Cloud.
---
3. **Google Home** - How to create a Google Home Developer project, service account, and use the HomeGraph API to link your Cloudflare URL and synchronize Home Assistant with Google Home to operate custom commands.
---
- The Hunter Douglas PowerView software is straightforward. Create scripts in Home Assistant with the PowerView integration and ask Google to sync devices to use voice commands
---
**Operating Google Home Commands**

| Room | Blind name | Google command |
| --- | --- | --- |
| Main Floor | Living Room Shade | Open Living Room Shade |
| Main Floor | Living Room Shade | Close Living Room Shade |
| Main Floor | Living Room Shade | Stop Living Room Shade |
| Main Floor | Sliding Door Shade | Open Sliding Door Shade |
| Main Floor | Sliding Door Shade | Close Sliding Door Shade |
| Main Floor | Sliding Door Shade | Stop Sliding Door Shade |
| Main Floor | Sliding Door Shade | Set Sliding Door Shade to 25% |
| Main Floor | Sliding Door Shade | Set Sliding Door Shade to 50% |
| Main Floor | All Shades | Open All Shades |
| Main Floor | All Shades | Close All Shades |
| Main Floor | All Shades | Stop All Shades |

*Google will accept commands that are close to the action as well, such as "raise" or "lower" Living Room Shade. You can also give the stop command without saying "Hey Google" again if you only want to open the shade partially.* 
