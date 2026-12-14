# Irrigation System

There is an existing [Rain Bird ESP-Me](https://www.rainbird.com/products/esp-me3-series-controllers?field_language_target_id=4361) system installed at our house. This model was pre-2016 and does not have WiFi compatibility, there was a 2016 and 2019 model for the ESP-Me but Rain Bird has 

|  |  |
| :---: | :---: |
| <img src='pictures/rb_espme.png' alt='Rain Bird' width='300'> | <img src='pictures/espme_back.jpeg' alt='Wiring' width='300'>|


There are a few routes to go forward on this:
- Do nothing and accept life with Rain Bird's panel controls.
- Buy a discontinued [Rain Bird conversion kit](https://www.amazon.com/dp/B0CLJVLY62?lv=shuf&hvlocphy=9016785&hvptwo=&hvnetw=g&mcid=&hvext=373557962095&hvadid=813006339551&language=en_US&hvpone=&hvlocint=&hvcampaign=23936963034&hydadcr=8862_13966115_2505096&hvpos=&hvdev=c&hvdvcmdl=&hvocijid=3293861760281344883--&hvqmt=a&hvexpln=0&tag=smgglusdsadts-20&hvtargid=kwl-2484167636399&adgrpid=196776859679&hvrand=3293861760281344883&channelId=500&ref_=&plpRedirect=mhFallback).
- Install a new control system.


## New System

Since the sprinkler heads and zones are already wired into a system, a new install is not as complex as it first seems. It is also less expensive than trying to update the existing system both immediately and in the grand scheme of lawn care - I gotta be able to control this thing from my phone, with my voice, and put it on a schedule or I will have dead grass. 

I'll consider these options and make a purchase in the Spring when I can start using it:
- [Rain Bird ARC8](https://store.rainbird.com/arc8-120v-8-station-cp.html?utm_source=google&utm_medium=cpc&utm_campaign=RainBirdPLA&utm_term=%7Bkeyword%7D&gad_source=1&gad_campaignid=24256554208&gbraid=0AAAAAD4gNcuwrwo8FPbN08PaEVo3IMmvU&gclid=CjwKCAiA_vPYBhA4EiwAiexW8gM3ORQHTTmJRRXLIg8bpGl8GW-x6UdfhYXO0UoTNWcPROxX7Z-cOhoCE5gQAvD_BwE)
- [Rachio 3](https://rachio.com/products/rachio-3)
- [B-hyve XR](https://www.orbitonline.com/products/b-hyve-xr-smart-indoor-outdoor-sprinkler-timer)


## Software Considerations

Every option above is compatible with Home Assistant and will enable dashboard controls. The Rachio and B-hyve have some built-in weather intelligence capabilities, while the Rain Bird is the least expensive option. 

With any of these, I should be able to make an automated schedule based on local weather data through scripting and manage zones through the HA dashboard. 

