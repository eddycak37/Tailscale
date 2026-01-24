<h1 align="center"> Tailscale </h1>

<div align="center">
<img src="https://cdn.sanity.io/images/w77i7m8x/production-v2/8e0455b2d9b33c6151016afdf2ea81d7623c2f04-1200x628.png" width= 500"/>
</div>

Back in july, after setting up my first homelab, I wasn't able to access my server when I was out and it was something that was bothering me since I wanted to be able to monitor it from anywhere. I had to do a lot of research and asked some Ai chatbot to find a way. At first, some suggestions were to forward my ports with the router and create a domain that would redirect to my server. The configuration was hard to do because I had zero knowledge whatsoever. The problem with it is that it wasn't very secure because you actually open a port toward your private network, thus leading to an easier access in your private network. At that time, I didn't know it was a security problem because after trying to set everything up, I believe that I still didn't achieve it because I end up trying Cloudflared tunnels.

With Cloudflare tunnels, you can still use the domain you created, but it would be more secure withing the Cloudflare network as long as you add Zero trust (Rules within your connection) and Cloudflare's built-in security. With all honesty, doing all the setup was a pain in the ass because I still barely knew nor understood how everything could work. I had to create a tunnel within the cloudflare network that would connect with my domain to my server. Guess what, after creating accounts, setting up some configuration and creating a domain towards the IPs I wished to be redirected, I believe it still didn't work again because else I wouldn't be talking about Tailscale today. 

You see, with Tailscale, I was able to achieve what I wanted but the security is not the same as Cloudflare. The difference is in the connections. Cloudflare, with Zero trust configured and the built-in security features, would make your connection secure while Tailscale is a mesh connection between your devices within a Virtual Private Network (Peer-to-peer mesh Virtual Private Network). Does it make Cloudflare more secure than Tailscale? Yes and no, they just have different protocol of security and utilities. Cloudflare uses tunnels for routing traffic so it's good for web-facing services while Tailscale is a VPN for your devices. In my case, Tailscale was a better option knowing that I would be the only one using it.

Also, the configuration between these two are completely different.

>[!NOTE]
>If I would've setup my domains properly, forwarding ports correctly or even setting up Cloudflare the right way, Tailscale wouldn't be needed in my Proxmox server. However, I'm really happy to have discovered this VPN because it was so easy to install. But the most interesting fact is it's a Canadian company based in Toronto!

## Table of contents
- Installation
  - Computer
  - LXC container
  - Phones/Tablet
  - Server
- Configuration
   - General settings
      - Taildrop
   - DNS configuration for Adguard
- Conclusion
  - Headscale

## Installation

The installation of Tailscale really depends on the devices. However, the first step is to create your Tailnet. Pretty easy step if you ask me. 

You only have to go to the official [Tailscale ](https://tailscale.com/) website and click on **Get started - It's free!**. It will ask you how you want to sign in. Since it's your first time, you just have to click on the sign-in options such as Google, Microsoft, Github, etc. That's where you will answer questions about your usage and how your heard about them. Just stuff used for their analytics, nothing special here. 

Next page will be how you wish to add your first device. Like I said, the configuration is very different depending on the device, but the connection process is all the same. Connect to your Tailnet with the sign-in option used from the start.

### Computer

Depending on if you have a Linux, Windows or Mac, just select the the option between these three and it will tell you how to configure them. 

In my case, I am using Window for all my computers since my Lenovo who had Linux is now used for Proxmox so I only have to download [Tailscale](https://tailscale.com/download/windows) and then connect to my Tailnet with the sign-in option used. 

For Linux, if you choose this option, it will let you copy a *curl* command to paste into your terminal then follow the steps showed. 

For MacOS, go to the appstore and download the [Tailscale](https://apps.apple.com/ca/app/tailscale/id1475387142?mt=12) app and same connection process.

Other OS, here's the official documentation page of [Tailscale](https://tailscale.com/kb/1347/installation)

### LXC container

If you wish to install Tailscale in your containers within Proxmox, you can follow the link to [Proxmox VE Helper-Script](https://community-scripts.github.io/ProxmoxVE/scripts?id=add-tailscale-lxc) and follow the steps on the page.

>[!TIP]
>This script may not work for some containers. If you do get a message, go to my next step **Server** or find out by yourself :)


### Phones/Tablets

For iOS devices, go to the appstore and download the [Tailscale iOS app](https://apps.apple.com/us/app/tailscale/id1470499037?ls=1). Install it and connect to your Tailnet with the same proccess. For Android devices, go to the Google Play Store and download the [Tailscale Android app](https://play.google.com/store/apps/details?id=com.tailscale.ipn). Same proccess with the connection.

### Server

With tailscale, you can add your server as an exit-node. That makes all your LXC containers and VMs accessible within your Tailnet without having to install Tailscale on each of them (If I'm not wrong). This option won't be showed when you add your first device, but when you get into the GUI. In the machines page, you have to click on **Add device** and select **Linux Server**. On the new page, there will be three steps:

1. Set up device
2. Set up authentication key
3. Generate install script

What we want is in the first step where it says *Use as exit node*. You have to check that one. Then generate the install script and paste it into your Proxmox Shell. It will create a container for Tailscale and then same process for the connection.

![Linux device](addlinuxserver.PNG)

Now, to use your Tailscale container as an *Exit node*, you have to manually configure it on your device. For Windows, right-click on Tailscale from your background apps list, hover on Exit node and select your server. In my case, it is named *tailscale*. For your mobile devices, in the app, click on *Exit node* and select your Exit node to Enable it. For Linux and MacOS, I can't really tell since I don't use none of them.

### Configuration

For the configuration, I haven't done much for it since Tailscale is for me a straight out the box ready to use platform. The only thing I changed was in the *General settings* and the DNS page configuration.

#### General settings
##### Taildrop

With Tailscale, there's a nice built-in feature called **Taildrop**. It allows you to send files between all your devices. You only have to check the *Send files* and that's it.

![General Settings](generalsettings.PNG)

#### DNS configuration for Adguard Home

Since I am using Adguard Home for resolving my DNS queries, I have to make sure that my Tailscale is using it. To do that, you have to go in the **DNS** section and scroll down until you see **Nameservers**. In this section, you will see *Global nameservers* and an option to *Override DNS servers*. Check that one and write your DNS in the box. You can either change the list and put your DNS on top or delete the other DNS.

![DNS setting](dnspage.PNG)

## Conclusion

That's it for the installation and configuration process of my Tailscale VPN. When I first configured it, I won't lie it took me a long time to understand all the sections and how to manage my devices. Reading documentations on the official page, some reddit threads and watching youtube videos.

Here's how my Tailscale look

![Machines](machinepage.PNG)

### Headscale

I just found out that you could actually self-host your own Tailscale network. More control and all your data passes in your own server instead of Tailscale's server. I didn't install it yet, but I'm planning to add it on my server. Stay tuned for an update!

>[!NOTE]
>Am I going to use Headscale over Tailscale? I don't know, but the fact that you can self-host your own VPN is something I really look forward to.

<div align="center">
<img src="https://repository-images.githubusercontent.com/273871859/f1e0953c-56b1-48a2-8f36-80b784329303" width= 500"/>
</div>


