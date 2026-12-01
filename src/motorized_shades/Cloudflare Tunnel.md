# Configure a Cloudflare Tunnel for Remote Access

This document details the process of registering a domain to Cloudflare, setting up a tunnel, and routing traffic through the Raspberry Pi so that we can interface with the Google SDK and access Home Assistant remotely without opening ports on our AT&T router.

## Register Domain to Cloudflare

In this example, I have the domain [dumbtheranos.com](https://dumbtheranos.com) purchased because it's hilarious. To get started, you will need to purchase a domain through a registar like Square Space or Go Daddy. Once you have a domain, you can sign up for a Cloudflare account and add the domain:

<img src='./software/cloudflare_domain.png' alt='Domain List' width='600'>

Cloudflare will give you two nameservers that you will have to configure in your registar's portal (for me, this is Square Space). Once you replace the existing nameservers, Cloudflare will recognize the DNS change and activate the domain.

<img src='./software/ss_cloudflare_ns.png' alt='Name Servers' width='600'>

## Install Cloudflared in Home Assistant

From Home Assistant, go to Settings -> Apps and find Cloudflared. 

<img src='./software/cloudflared_ha.png' alt='Cloudflared' width='600'>

## Create a Cloudflare Tunnel

From Cloudflare's dashboard, go to Networks -> Tunnels and create a new tunnel. Choose Cloudflared as the connector, name it, then copy the token that is given for the tunnel - we will add the route later:

<img src='./software/cloudflare_tunnel.png' alt='Tunnel' width='600'>

## Connect Tunnel to Home Assistant

In Home Assistant, open the Cloudflared app and go to configuration. Use the copied token to establish a connection to the tunnel then restart the Cloudflared app.

<img src='./software/configure_cloudflared_ha.png' alt='Cloudflared Configure' width='600'>

## Create Public Hostname

Return back to Cloudflare's dashboard and from Networks -> Tunnels add a route to the tunnel that was just created. Fill out the following fields, replacing the proper domain and port for your Home Assistant local:
- Type: Public hostname
- Subdomain: ha
- Domain: dumbtheranos.com
- Full Hostname: ha.dumbtheranos.com
- Service type: HTTP
- Serive URL: http://homeassistant.local:8123 

<img src='./software/tunnel_route.png' alt='Route' width='600'>

## Configure Trusted Proxies in Home Assistant

To pull everything together, open Home Assistant and navigate to Settings -> System -> Network. Open the HTTP settings and configure a the trusted proxy range:

<img src='./software/trusted_proxy.png' alt='Route' width='600'>

Home Assistant will restart and then you will be able to access it from the remote url you provided. In my case, ha.dumbtheranos.com. Next read the [Google Home document](./Google%20Home.md) to call control the Home Assistant shade scripts with the Google Home.