# Tailscale for my homelab

A practical, personal guide to how I use Tailscale to reach my homelab from my own devices. It grew out of a simple problem: I wanted to check on my first server when I was away from home, and I did not yet understand networking well enough to make the options I tried work.

This README combines that story with the setup I actually run, explanations of the networking concepts I learned, and clearly marked examples for readers whose environments differ. It is not a claim that every feature below is enabled in my tailnet.

In my setup, Tailscale gives my own devices private connectivity to CT 101, Funnel makes the configured LinkStack service available to public visitors, and CT 101 can route a client's general internet traffic when that client selects it as an exit node. These are three separate jobs: installing Tailscale does not publish every service or route every device's traffic.

## Table of contents

- [Why I chose Tailscale](#why-i-chose-tailscale)
- [Tailscale, tailnets, and VPNs](#tailscale-tailnets-and-vpns)
- [My homelab](#my-homelab)
- [How the pieces fit together](#how-the-pieces-fit-together)
- [Remote access to media services](#remote-access-to-media-services)
- [Create a tailnet and add devices](#create-a-tailnet-and-add-devices)
- [Install Tailscale in a Proxmox LXC](#install-tailscale-in-a-proxmox-lxc)
- [Use the LXC as an exit node](#use-the-lxc-as-an-exit-node)
- [Tailscale Funnel](#tailscale-funnel)
- [Subnet routing is a separate feature](#subnet-routing-is-a-separate-feature)
- [DNS, AdGuard Home, and MagicDNS](#dns-adguard-home-and-magicdns)
- [Taildrop](#taildrop)
- [Troubleshooting](#troubleshooting)
- [Security and maintenance](#security-and-maintenance)
- [What I learned](#what-i-learned)
- [Related projects](#related-projects)
- [A note about Headscale](#a-note-about-headscale)
- [References](#references)

## Why I chose Tailscale

When I first set up a homelab, I wanted to monitor and reach it while away from home. I started by researching router port forwarding and domains. That approach was confusing for a beginner, and I learned that exposing a service through a forwarded port can make it reachable from the public internet. The exact risk depends on what is exposed and how the router, firewall, and service are configured; a forwarded port does not automatically expose an entire private network, but it does deserve careful security decisions.

I also tried Cloudflare Tunnel and Zero Trust. They can be useful for publishing selected web applications behind identity-aware policies, but I struggled to understand and configure the pieces at the time. I never got my early setup working the way I wanted.

Tailscale was a more approachable fit for my personal goal: connect my own devices to my homelab without making each service a public-facing website. That does not make Tailscale universally safer or better than Cloudflare, a carefully configured VPN, or another design. They solve different problems and have different trust models. A tunnel can be a good fit for a web app that should be reachable by other people; a private tailnet is a natural fit when the devices I control need private connectivity.

The main thing I gained was a working remote-access setup and a reason to learn what the network was doing instead of treating it as magic.

## Tailscale, tailnets, and VPNs

A **tailnet** is the private network of devices associated with a Tailscale account or organization. After a device is authenticated and added, Tailscale coordinates secure connectivity between tailnet devices. Tailscale uses WireGuard-based encryption for device traffic. It tries to establish direct peer-to-peer connections when possible; when network conditions prevent that, encrypted traffic can be relayed through a DERP server.

The coordination service helps devices discover one another and exchange the information needed to connect. It is not the same thing as sending every packet through a traditional central VPN gateway. A direct path is not guaranteed, and a relay may be used when direct connectivity is unavailable.

| Approach | Typical traffic path | Common use |
| --- | --- | --- |
| Traditional remote-access VPN | A client connects to a central VPN gateway, which routes permitted traffic onward. | Enter a private network through a controlled gateway. |
| Tailscale mesh connectivity | Authenticated devices can connect to one another over encrypted paths; connections are direct when possible and may use a DERP relay when needed. | Private device-to-device access without manually building a central VPN gateway. |
| Tailscale exit node | A selected tailnet device becomes the gateway for a client's general internet traffic. | Use another network's internet egress, such as a trusted home connection, while travelling. |
| Tailscale subnet router | A Tailscale device advertises routes to a private IP subnet. | Reach selected devices on a LAN that do not run Tailscale themselves. |

These are related but distinct capabilities. Installing Tailscale on one Linux container does not automatically make every VM, LXC, or Docker application a tailnet device. An exit node routes a client's default internet traffic when that client selects it; a subnet router advertises specific private-network routes. Neither should be assumed to be configured just because Tailscale is installed.

## My homelab

Here is the hardware and layout relevant to this setup. Resource values are the configuration I have recorded; I am not listing a Proxmox VE version or specifications for CT 100 and CT 102 because I have not documented them here.

| Layer / ID | What runs there | Recorded details |
| --- | --- | --- |
| Hardware | Lenovo ThinkPad T480 | Intel Core i5-8350U, 16 GB DDR4-2400, 2 TB NVMe |
| Hypervisor | Proxmox VE on the T480 | Hosts the Linux containers below; version not specified. |
| CT 100 | AdGuard Home | DNS resolver for my setup. |
| CT 101 | Debian 13 Docker LXC | 6 CPUs, 8 GB RAM, 512 MB swap, 50 GB root disk. Tailscale is installed here, alongside Docker and its services. |
| CT 102 | LinkStack LXC | LinkStack; no resource specifications listed. |

**Important distinction:** Proxmox VE is the hypervisor on the physical host. An LXC is an operating-system container that shares the host's Linux kernel. Docker containers run inside the Debian LXC in CT 101. A virtual machine is different: it has its own guest kernel and more hardware virtualization overhead. In this homelab, putting Tailscale in CT 101 gives that LXC a tailnet identity and lets me reach services exposed through it. It does not enroll every Docker container, other LXC, or VM into the tailnet.

## How the pieces fit together

The diagram shows the roles and the public Funnel request path; it does not mean every service listens on every interface. Tailscale runs in CT 101; the Docker applications remain separate containers managed by Docker. AdGuard Home is a separate LXC. I use it as the tailnet DNS resolver, and MagicDNS is enabled.

```mermaid
flowchart LR
    subgraph Away[My personal devices, away from home]
        IPad[iPad Air 5th generation<br/>Tailscale client]
        IPhone[iPhone<br/>Tailscale client]
    end

    Visitor[Public visitor<br/>does not need to join my tailnet]
    LANDevice[Device on my home LAN]

    subgraph Tailnet[My Tailscale tailnet]
        Mesh[Encrypted device connectivity<br/>direct when possible, DERP relay if needed]
    end

    subgraph Homelab[Proxmox VE on Lenovo ThinkPad T480]
        subgraph DockerLXC[Debian 13 Docker LXC, CT 101]
            Node[Tailscale node<br/>advertises IPv4 and IPv6 exit routes]
            Funnel[Tailscale Funnel<br/>public HTTPS :443]
            Apps[Jellyfin :8096<br/>Navidrome :4533<br/>Mealie :9925]
        end
        DNS[AdGuard Home, CT 100<br/>DNS resolver]
        LinkStack[Debian 13 LinkStack LXC, CT 102<br/>Apache2 :80]
    end

    Internet[Public internet]

    IPad --> Mesh
    IPhone --> Mesh
    Mesh --> Node
    Node --> Apps
    LANDevice -->|Local LAN route to host port| Apps
    Visitor -->|HTTPS to public hostname| Funnel
    Funnel -->|HTTP to LinkStack on port 80| LinkStack
    Mesh -. DNS requests, when the resolver path is reachable .-> DNS
    Node -->|Only when a client selects this exit node| Internet
```

A client can still connect to ordinary tailnet devices without selecting an exit node. Selecting the home exit node changes that client's default internet route; it is not required for every private connection. Reaching CT 100 or CT 102 as a device is a separate matter: that requires the right network path, such as Tailscale installed on the device or an explicitly configured route. The diagram does not imply that I advertise a LAN subnet.

## Remote access to media services

I use an **iPad Air (5th generation)** and an **iPhone** as Tailscale client devices to reach media services running in Docker on the Debian 13 LXC, **CT 101**. When I am away from home, Tailscale must be connected on the client and the tailnet's access policy must allow the connection. These are private Tailscale URLs, not public internet endpoints:

| Service | Remote URL while Tailscale is connected |
| --- | --- |
| Jellyfin | [http://100.115.208.74:8096](http://100.115.208.74:8096) |
| Navidrome | [http://100.115.208.74:4533](http://100.115.208.74:4533) |
| Mealie | [http://100.115.208.74:9925](http://100.115.208.74:9925) |

All three URLs use the **same Tailscale IP for CT 101**; the port selects the service's Docker-published host port. The individual Docker containers do not each have their own Tailscale IP. CT 101 is the Debian Docker LXC running on Proxmox VE; it is not the Proxmox host.

These connections use Tailscale access to CT 101; the Apple devices do not need to select CT 101 as an exit node to open these service URLs.

At home, a device can instead use the Docker LXC's LAN address and the same service port, for example `http://<DOCKER_LXC_LAN_IP>:8096` for Jellyfin. Replace the placeholder with the LAN address known on the private network; it is intentionally not published here. This local connection follows the home LAN route and is not router port forwarding. Away from that LAN, use the Tailscale URLs above with Tailscale connected.

## Create a tailnet and add devices

1. Visit [tailscale.com](https://tailscale.com/) and create an account or sign in with an identity provider you use. This creates or joins a tailnet.
2. Install Tailscale on each personal device you want to connect. Sign in to the same tailnet and approve the device if your tailnet's device-approval settings require it.
3. Open the [Tailscale documentation](https://tailscale.com/docs/) or the relevant platform instructions below if the app's sign-in flow differs.
4. Check that the device appears online in the admin console and in the client's device list. The admin console is also where administrators manage devices, DNS, access rules, and advertised routes.

| Device | Official installation page | Typical connect flow |
| --- | --- | --- |
| Windows | [Tailscale for Windows](https://tailscale.com/download/windows) | Install the app, open it, and sign in to the intended tailnet. |
| Linux | [Distribution-specific Linux instructions](https://tailscale.com/docs/install/linux) | Choose the instructions for the exact distribution and version, install the package, then authenticate with `tailscale up`. The [Linux download page](https://tailscale.com/download/linux) also links to these instructions. |
| macOS | [Tailscale for macOS](https://tailscale.com/download/mac) | Install the app, start it, and sign in to the intended tailnet. |
| iPhone / iPad | [Tailscale for iOS](https://tailscale.com/download/ios) | Install the app from the linked official distribution, sign in, and allow the requested VPN configuration. |
| Android | [Tailscale for Android](https://tailscale.com/download/android) | Install the app from the linked official distribution, sign in, and approve its VPN connection request. |

Use the Tailscale site for current download options and client-specific prompts. On phones, the operating system may ask permission to add a VPN configuration; that is how the Tailscale app creates the device's VPN connection. A device can be signed in but still be offline, blocked by device approval, or unable to reach a particular service due to access policy or local firewall rules.

Useful checks on a connected device:

```sh
tailscale status
tailscale ip -4
tailscale ping <DEVICE_NAME>
```

`tailscale status` lists known tailnet peers and their connection state. `tailscale ip -4` prints this device's Tailscale IPv4 address. `tailscale ping` checks connectivity to a peer by its tailnet device name; it is a diagnostic, not a test of every application port.

## Install Tailscale in a Proxmox LXC

### What I run

Tailscale is installed **inside the Debian 13 Docker LXC, CT 101**. It is not installed separately in each Docker application, and I did not install it on the Proxmox host as part of this setup. CT 101 is configured as an exit node, with IPv4 and IPv6 forwarding enabled and both default routes advertised. That configuration is working for my personal devices. The addresses needed to explain the configured Funnel path are listed below; unrelated private addresses and account details are omitted.

Installing Tailscale in an LXC is possible, but the container must have the networking access needed by Tailscale. Depending on the Proxmox and container configuration, this can involve access to `/dev/net/tun`, network capabilities, forwarding settings, and compatible firewall/routing rules. Requirements vary with the host kernel and container configuration. Prefer the least privilege that works; do not make a container privileged or enable unrestricted nesting as a reflex. Check the current Tailscale and Proxmox guidance for your environment.

The [Proxmox VE Community Helper-Scripts project](https://community-scripts.github.io/ProxmoxVE/) includes community-maintained scripts and may be one way to create or configure a service container. It is **optional**, is not my current installation method, and is not an official Tailscale installation path. Read and understand any script before running it, verify what it changes, and decide whether its permissions and maintenance model fit your setup.

### Generic Debian example

This is an example for a Debian-based Linux guest with suitable container networking permissions. It is not a copy of my complete LXC configuration, and it is not a universal one-command installer. Follow the [official distribution-specific Linux installation instructions](https://tailscale.com/docs/install/linux) for the exact distribution and release to configure the package source and install Tailscale.

After installing the package, a typical systemd-based Debian guest can start the daemon and authenticate like this:

```sh
sudo systemctl enable --now tailscaled
sudo tailscale up
```

`tailscale up` displays an authentication URL when interactive login is needed. Open it, sign in to the intended tailnet, and authorize the device. Do not paste an authentication key or generated install script into a public issue or README. Then verify the daemon and the new tailnet connection:

```sh
systemctl status tailscaled
tailscale status
tailscale ip -4
```

The service name, package steps, and container permissions can vary by distribution and Proxmox configuration. If the daemon cannot access TUN or configure routes, fix the guest/host networking deliberately rather than granting broad privileges without understanding the effect.

## Use the LXC as an exit node

An **exit node** is a Tailscale device that a client can select as its gateway for general internet traffic. In my setup, CT 101 is configured as an exit node and advertises both IPv4 and IPv6 default routes (`0.0.0.0/0` and `::/0`). IPv4 and IPv6 forwarding are enabled, and I have confirmed the configuration works.

Advertising, approving, and using an exit node are separate steps:

1. **Enable forwarding on the Linux device.** Forwarding lets the Linux kernel route packets that arrive on one interface onward through another. The following is the requested illustrative persistent configuration for a Linux exit node; review the target system's existing sysctl policy before applying it.

   ```sh
   sudo tee /etc/sysctl.d/99-tailscale.conf <<'EOF'
   net.ipv4.ip_forward = 1
   net.ipv6.conf.all.forwarding = 1
   EOF
   sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
   ```

   `net.ipv4.ip_forward` enables IPv4 forwarding. `net.ipv6.conf.all.forwarding` enables IPv6 forwarding for interfaces. The file under `/etc/sysctl.d/` keeps these settings across reboots; `sysctl -p` applies the file immediately.

2. **Advertise the exit-node capability.** On the Linux device, run:

   ```sh
   sudo tailscale set --advertise-exit-node
   ```

   This asks Tailscale to advertise the device as an exit node. Check `tailscale status` and the admin console for the device's advertised routes and approval state.

3. **Approve or enable it in the admin console if required.** Tailnet policy and current admin-console controls determine whether an administrator must approve the advertised routes before clients can use them. Advertising alone does not force any client to route through the device.

4. **Select it on each client that should use it.** Choose the exit node in that device's Tailscale client settings. To stop using it, deselect the exit node or choose no exit node. A different client can continue using it independently.

5. **Verify the result.** Confirm the client reports the selected exit node, test access to the intended destinations, and compare the client's observed public internet egress before and after selection if that is appropriate for your network. Check IPv4 and IPv6 behavior separately; a working IPv4 path does not prove that IPv6 is forwarded correctly.

The client-to-device tailnet connection and the client's general internet traffic are different flows. Selecting an exit node sends the client's default internet routes through the chosen device, subject to client settings, OS behavior, firewall rules, and policy. It does not automatically make every device on the home LAN reachable, and it does not mean other clients are using the exit node.

For the official feature guide, see [Tailscale exit nodes](https://tailscale.com/docs/features/exit-nodes).

## Tailscale Funnel

**Tailscale Funnel** publishes a configured service to the public internet through a public HTTPS endpoint. This is different from **Tailscale Serve**, which makes a service available privately to devices in the tailnet. Tailnet-only access requires an authorized tailnet connection; Funnel visitors can reach the published endpoint without joining my tailnet.

In my setup, Funnel runs in the Debian 13 Docker LXC, **CT 101** (Tailscale IP `100.115.208.74`, MagicDNS name `docker.tailecf1e4.ts.net`). It accepts public HTTPS requests on port 443 at [https://docker.tailecf1e4.ts.net/](https://docker.tailecf1e4.ts.net/) and forwards them over the home network to **CT 102** at `http://<LINKSTACK_LAN_IP>:80`. CT 102 is a separate Debian 13 LXC running LinkStack with Apache2; the app is under `/var/www/html/linkstack`, and my profile route is `/@eddycak37`.

The request path is: a visitor opens the public HTTPS hostname without joining my tailnet; Funnel on CT 101 receives the request and proxies it over HTTP to LinkStack on CT 102. The LinkStack LXC is not exposed directly to the public internet. HTTPS protects the visitor's connection to Funnel; the internal CT 101-to-CT 102 connection is HTTP on my home network.

I verified that Funnel is enabled and running, the public HTTPS hostname responds, Funnel reaches the LinkStack LXC, and the `/@eddycak37` profile route returns HTTP 200.

This public ingress path coexists with CT 101's exit-node configuration. Funnel publishes this one configured service; the exit node routes a client's general internet traffic only when that client selects CT 101. Neither feature enables the other, and the Funnel configuration does not replace or remove the exit-node routes or forwarding settings.

On CT 101, inspect Funnel with:

```sh
tailscale funnel status
```

To disable the public HTTPS endpoint on port 443:

```sh
tailscale funnel --https=443 off
```

Disabling Funnel does not stop LinkStack or change the exit-node configuration. Because Funnel makes the configured service publicly reachable, it does not provide application-level authentication or protect LinkStack's admin interface. Use a strong LinkStack admin password, disable public registration if it is unnecessary, and keep both LinkStack and Tailscale updated.

## Subnet routing is a separate feature

A **subnet router** advertises routes to a private IP network so tailnet clients can reach devices on that network that do not run Tailscale themselves. For example, an administrator could configure a router to advertise a home LAN route, then approve that route in the admin console and select/accept it on the relevant clients as required by the platform and policy.

That differs from an exit node:

| Feature | What is routed | Typical advertised route |
| --- | --- | --- |
| Exit node | A client's general internet traffic | `0.0.0.0/0` and, when configured, `::/0` |
| Subnet router | Traffic for a specific private network | A LAN prefix such as `<LAN_SUBNET_CIDR>` |

An optional example, **not known to be configured in my homelab**, is:

```sh
sudo tailscale set --advertise-routes=<LAN_SUBNET_CIDR>
```

Replace the placeholder with a real network prefix only after confirming the router has a valid path to that network. Route advertisement, administrator approval, client route acceptance, IP forwarding, firewall rules, and return routing all matter. I am not claiming that CT 101 advertises any home-LAN subnet. See [Tailscale subnet routers](https://tailscale.com/docs/features/subnet-routers) for current requirements.

## DNS, AdGuard Home, and MagicDNS

DNS translates names into IP addresses. In my homelab, **AdGuard Home (CT 100) is the DNS resolver configured for Tailscale**, and **MagicDNS is enabled**. The resolver's real address is not included in this repository; use `<ADGUARD_IP>` as a placeholder when adapting the instructions.

In the Tailscale admin DNS settings, global nameservers specify resolvers for devices in the tailnet. The **Override DNS servers** setting controls whether Tailscale clients use the configured nameservers in preference to DNS servers provided by their local network. The exact interaction can vary by client operating system and its DNS behavior, so verify it on the devices you use. Do not remove working nameservers or disable OS security protections just to make a test pass.

For a resolver running at home, connectivity matters as much as the DNS setting. The client must have a route to `<ADGUARD_IP>` and the resolver must accept requests from that source. If the resolver is reachable only from the home LAN, a remote client may not be able to contact it unless an appropriate network path exists, such as a subnet route or a selected exit node that can reach that LAN. An exit node does not guarantee that every LAN service is reachable; routing, firewall rules, and AdGuard's listen/access configuration still apply.

**MagicDNS** gives tailnet devices names that can be used instead of their Tailscale IP addresses. It is a DNS convenience for devices in the tailnet, not a route, firewall rule, or authorization grant. It does not by itself resolve every custom home-LAN name, nor does it make an otherwise unreachable resolver reachable. Keep the distinction clear:

- **Tailscale connectivity** provides the network path between authorized devices.
- **AdGuard Home** resolves DNS queries according to its configuration and upstreams.
- **MagicDNS** provides names for tailnet devices.

See the official guides for [DNS in Tailscale](https://tailscale.com/docs/reference/dns-in-tailscale) and [MagicDNS](https://tailscale.com/docs/features/magicdns).

## Taildrop

[Taildrop](https://tailscale.com/docs/features/taildrop) is Tailscale's feature for transferring files between supported devices in a tailnet. As currently documented, an administrator must opt in to the Send Files feature in the tailnet's General settings; its availability and UI can change. It is useful for an occasional device-to-device transfer; it is not a shared file server, backup system, or replacement for a service such as Nextcloud.

Availability and the send/receive experience depend on the client platform and current Tailscale version. Make sure both devices are signed in to the intended tailnet, online, and allowed to exchange files. If a device does not offer Taildrop, check the current platform support in the official documentation rather than assuming the feature is present everywhere. My older admin-console screenshot showed the Send files setting, but the current UI and controls may differ.

## Troubleshooting

Start with read-only checks and follow the path from device authentication, to tailnet connectivity, to routing, and finally to the application or DNS service. A successful `tailscale ping` proves neither that a web app is listening nor that its firewall allows the application's port.

| Symptom | Checks and next steps |
| --- | --- |
| Device is missing from the admin console | Confirm it signed in to the intended tailnet. Check whether device approval is required, the login expired, or an authentication flow is still pending. |
| Device appears offline | Check the Tailscale app/daemon, local internet access, and whether the device is awake. On Linux, inspect `systemctl status tailscaled` and `tailscale status`. |
| Peer is listed but unreachable | Check the device's Tailscale address with `tailscale ip -4`, run `tailscale ping <DEVICE_NAME>`, and inspect `tailscale netcheck`. Confirm both devices are online and tailnet access policy permits the connection. |
| Tailnet device connects, but a service does not | Check that the application is running, listening on the expected interface/port, and reachable from the LXC. Review Docker port publishing, host/LXC firewall rules, and service logs. Tailscale does not automatically publish every Docker port. |
| DNS names fail, but IP connectivity works | Check the tailnet DNS settings, MagicDNS status, client DNS behavior, and whether the configured resolver is reachable. Compare a lookup by name with a connection to a known, authorized IP. |
| AdGuard Home cannot be reached remotely | Confirm `<ADGUARD_IP>` is correct on the private network, the resolver listens on a reachable interface, and there is a route from the client. A private LAN address is not reachable over Tailscale without a valid route or a suitable selected exit node. Check firewall rules and AdGuard's client access settings. |
| Exit node is not offered to a client | Confirm the node is online, `--advertise-exit-node` is enabled, its default routes are approved in the admin console if required, and the client app supports exit-node selection. |
| Exit node is selected but internet traffic fails | Check forwarding, routes, firewall/NAT behavior, and the LXC's network access. Test IPv4 and IPv6 separately; verify `0.0.0.0/0` and `::/0` as appropriate. Confirm the client actually selected the node. |
| Exit node works for IPv4 but not IPv6 (or the reverse) | Check the matching forwarding sysctl and route family on the exit node and client. A successful test for one IP family does not validate the other. |
| LXC cannot start Tailscale networking | Review Proxmox container permissions, TUN access, capabilities, host-kernel support, and firewall configuration. Avoid resolving this by blindly making the LXC privileged or enabling unrestricted nesting. |
| MagicDNS name does not resolve | Verify MagicDNS is enabled for the tailnet, the device is signed in, and its name is visible in the admin console. Check client DNS settings and possible local search-domain conflicts. |

Useful checks on the Linux LXC:

```sh
systemctl status tailscaled
tailscale status
tailscale ip -4
tailscale netcheck
tailscale ping <DEVICE_NAME>
ip route
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
```

`ip route` shows IPv4 routes; use `ip -6 route` when inspecting IPv6 routes. The two `sysctl` commands should report `1` on a Linux device configured to forward the corresponding protocol. These commands inspect state; they do not reset Tailscale or remove configuration.

## Security and maintenance

Tailscale encrypts device traffic, but encryption is only one part of a secure setup. It does not patch vulnerable applications, secure a compromised endpoint, replace a host firewall, or decide which users should access which services. Authentication, device approval, and access policies determine who can join and what the tailnet permits; configure and review those controls for your use case.

- Protect the identity-provider account used for the tailnet with strong authentication and multi-factor authentication where available.
- Review the device list periodically and remove devices that are lost, retired, or no longer trusted. Use device approval if it fits your threat model.
- Keep Tailscale, Proxmox, Debian, Docker images, and exposed applications updated.
- Treat authentication keys and login links as credentials. Do not publish them, commit them, or leave them in shell history or screenshots.
- Review who can use an exit node and what traffic it can forward. Selecting a home exit node sends that client's general internet traffic through the home connection.
- Keep access policies narrow enough for the services and people that need them. A tailnet connection alone should not be treated as application-level authorization.
- Avoid publishing admin interfaces directly to the internet unless there is a specific need and an appropriate security design.
- Avoid publishing private or Tailscale IP addresses, device names, tailnet names, email addresses, or account details unless they are necessary and deliberately approved for the documentation's audience. This README includes CT 101's Tailscale address for the private service URLs; LAN addresses use placeholders. Never include authentication keys or other credentials.

The screenshots originally committed with this repository contain personal account information, tailnet/device identifiers, and private or Tailscale IP addresses; their admin-console UI is also dated. They are intentionally **not embedded in this README**. The image files have been left in the repository unchanged. Review and redact them before sharing them elsewhere; other examples in this text use placeholders such as `<TAILSCALE_IP>`, `<DOCKER_LXC_IP>`, and `<TAILNET_NAME>`.

## What I learned

This project started as a way to check my homelab remotely. Along the way I learned the difference between exposing a public web service and creating private device connectivity; what a tailnet and mesh VPN are; how DNS names differ from network routes; why IP forwarding is needed for an exit node; and how Proxmox, an LXC, Docker, and a VM fit together.

I also learned not to assume that installing a VPN client automatically grants access to every service or device behind it. The route, firewall, DNS, client selection, and tailnet policy all matter. Tailscale made remote access approachable for my use case, and the networking details became easier to learn once I had a setup I could test.

## Related projects

- [Homelab-Journey](https://github.com/eddycak37/Homelab-Journey) - notes and projects from my homelab journey.
- [Proxmox-VE](https://github.com/eddycak37/Proxmox-VE) - my Proxmox VE-related project and configuration notes.
- [Adguard-Home](https://github.com/eddycak37/Adguard-Home) - my AdGuard Home project.
- [Docker-Media-Server](https://github.com/eddycak37/Docker-Media-Server) - my Docker media-server project.
- [Nextcloud](https://github.com/eddycak37/Nextcloud) - a historical project; it is no longer active.

## A note about Headscale

[Headscale](https://github.com/juanfont/headscale) is an open-source, self-hosted implementation of the Tailscale coordination server. It is something I may explore in the future if I want to operate more of the coordination layer myself. It is **not installed in this homelab** and is not required for my current Tailscale setup. Self-hosting the coordination server changes operational responsibilities and should not be assumed to provide feature-for-feature equivalence with Tailscale's hosted service.

## References

- [Tailscale](https://tailscale.com/)
- [Tailscale documentation](https://tailscale.com/docs/)
- [Distribution-specific Linux installation instructions](https://tailscale.com/docs/install/linux)
- [Linux download page](https://tailscale.com/download/linux)
- [Exit nodes](https://tailscale.com/docs/features/exit-nodes)
- [Subnet routers](https://tailscale.com/docs/features/subnet-routers)
- [DNS in Tailscale](https://tailscale.com/docs/reference/dns-in-tailscale)
- [MagicDNS](https://tailscale.com/docs/features/magicdns)
- [Taildrop](https://tailscale.com/docs/features/taildrop)
- [Headscale](https://github.com/juanfont/headscale)
