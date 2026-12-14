# Home Automation Repository

This repository stores home projects that use a Raspberry Pi as a home server to operate different utilities around the house. [Home Assistant OS](https://www.home-assistant.io/installation/raspberrypi/) is installed to the Pi and is connected via ethernet so all projects can be managed at [homeassistant.local](http://homeassistant.local/).

The motorized shades project sets up a Cloudflare Tunnel that enables Home Assistant to be used remotely (e.g. you can login from your phone when you are not home) at [ha.dumbtheranos.com](https://ha.dumbtheranos.com)

## Raspberry Pi Configuration

- Board: [Raspberry Pi 4 Model B](https://www.newegg.com/raspberry-pi-4-model-b/p/3D0-004G-00002)
- Case: [Mini Tower Case w/ Fan](https://www.amazon.com/dp/B0H6PRL9TN?ref=ppx_yo2ov_dt_b_fed_asin_title)
- Boot Loader: [SanDisk 128gb A1](https://www.newegg.com/sandisk-64gb-microsd-a1-class-10-u1-v10/p/N82E16820173722?Item=N82E16820173722&_gl=1*cvo4mg*_gcl_aw*R0NMLjE3OTQ3OTQ4NzcuQ2owS0NRaUF6ZVhYQmhDR0FSSXNBRE81LXpGRE9UbzNMUXZDQ2tQZlBwdXM5X1dJVHYwUTRyT2U4RkNqbV83by1NQ3lRUDl1RmZuNmNQSWFBb3VmRUFMd193Y0I.*_gcl_dc*R0NMLjE3OTQ3OTQ4NzcuQ2owS0NRaUF6ZVhYQmhDR0FSSXNBRE81LXpGRE9UbzNMUXZDQ2tQZlBwdXM5X1dJVHYwUTRyT2U4RkNqbV83by1NQ3lRUDl1RmZuNmNQSWFBb3VmRUFMd193Y0I.*_gcl_au*NTQ4NjMyNzgxLjE3OTQ3OTQ2OTQuMTY4OTQ0MTY2LjE3OTQ3OTQ5MzcuMTc5NDc5NDkzNi4xMjg3ODc3MzQ0LjE3OTQ3OTQ5MzcuMTc5NDc5NDkzNg..*_ga*MTM3MTcyMjg5MC4xNzk0Nzk0Njk0*_ga_TR46GG8HLR*czE3OTQ3OTQ2OTQkbzEkZzEkdDE3OTQ3OTYyOTUkajU4JGwwJGg5NDQ3MTcxOTE.)
- Storage: [Intel 730 Series 240gb](https://www.amazon.com/Intel-SSDSC2BP240G410-730-240GB-SSD/dp/B00IGMLRHY/ref=sr_1_1?adgrpid=199698591833&dib=eyJ2IjoiMSJ9.gykADstJFWlU0xTHDh_a08mti-UldtWXpbUWRszknoDbDr3MamLBC8kQgIlgK8H7_tKv-sVGVLpU7WCptnr4aKngkmKKGa-gQeSpVNz6iPgO7BMtC2wGgCY-0ACSTqy6-uZR77_oNnB4oaJYeqsN2acJQ53HTEKyqmiNR_g9X9_s3_srxgq7iaHNYd0r6dpt6klOeuImsZW4T9Vqp8bKPagSQAmuBGTCcZP3NAY-_JE.xaXgWKzmX9BG2_GUGDaagL-4cLCjCgC5d3yXIXvew7g&dib_tag=se&hvadid=816789043118&hvcampaign=24014517965&hvdev=c&hvexpln=0&hvlocphy=9016785&hvnetw=g&hvocijid=15320554858328622003--&hvqmt=e&hvrand=15320554858328622003&hvtargid=kwd-298993092860&hydadcr=10729_13953728_2518296&keywords=intel+ssd+730+series&mcid=c23c5c5a2b34393991c973f98044af22&qid=1795393279&sr=8-1)
- Operating System: [Home Assistant](https://www.home-assistant.io/installation/raspberrypi/) 

|  |  |
| :---: | :---: |
| <img src='pictures/hardware/board.png' alt='PiSetup' width='200'> | <img src='pictures/hardware/ssd.png' alt='SSD' width='260'>|

## Router and Network Configuration

This project requires a 2.4 GHz Wi-Fi frequency with DHCP Server active. My network is setup through AT&T fiber using the default router: [BGW320](https://www.att.com/support/article/internet/000092497/). 

- Check Frequencies: [AT&T gateway configuration page](http://192.168.1.254/cgi-bin/home.ha)
- Manage Devices: [IP Allocation](http://192.168.1.254/cgi-bin/ipalloc.ha)

<img src='pictures/hardware/router.png' alt='RouterPi' width='200'>

## Voice Assistant

The first project built in this repo configures motorized shades through Home Assistant. As part of this project, a [Google Nest Hub Max](https://store.google.com/product/google_nest_hub_max?hl=en-US) is configured to accept any [custom script](https://www.home-assistant.io/integrations/script/) in Home Assistant.

<img src='pictures/hardware/nest_hub.png' alt='RouterPi' width='300'>

