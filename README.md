# myhnea's Homelab
Work in progress homelab setup. Self-hosting and experimenting.

### Network Diagram
![Diagram](https://github.com/myhneaa/homelab/blob/main/Photos/network.drawio.png)


### Hardware

<img src="https://github.com/myhneaa/homelab/blob/main/Photos/front.jpeg" width="1125" height="1500"/>
<img src="https://github.com/myhneaa/homelab/blob/main/Photos/rear.jpeg" width="1125" height="1500"/>

- Esprimo Q556/2 Mini-PC:
    - **CPU**: Intel Core i5 7500T
    - **Memory**: 16GB 2400MHz CL19
    - **Storage**: 512GB NVMe

    *Runs 24/7 on the network*
- PC:
    - **CPU**: AMD Ryzen 5 1600X w/ AMD Wraith Stealth cooler
    - **Memory**: 16GB 2400MHz CL16
    - **Storage**: 120GB SATA3 SSD
    - **GPU**: NVIDIA GeForce GTX 1060 3GB

    *Only powered on when VMs needed*

- Switch (Unmanaged): TP-Link LS1005G


### Services & Software
#### Esprimo Server:
<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.adguardcdn.com/website/adguard.com/media-kits/logos/logo_adguard_shield.svg"></td>
        <td><a href="https://adguard.com/en/adguard-home/overview.html">AdGuard Home</a></td>
        <td>Network-wide Ad Blocking</td>
    </tr>
    <tr>
        <td><img width="32" src="https://casaos.zimaspace.com/images/casa_9c491a0f.svg"></td>
        <td><a href="https://casaos.zimaspace.com/">CasaOS</a></td>
        <td>Simple & Intuitive system-wide GUI for managing services</td>
    </tr>
    <tr>
        <td><img width="32" src="https://www.docker.com/wp-content/uploads/2022/03/Moby-logo.png"></td>
        <td><a href="https://www.docker.com">Docker</a></td>
        <td>Running all services in separate containers</td>
    </tr>
    <tr>
        <td><img width="32" src="https://nextcloud.com/c/uploads/2022/11/logo_nextcloud_white.svg"></td>
        <td><a href="https://nextcloud.com/">Nextcloud</a></td>
        <td>Self-Hosted Cloud Solution</td>
    </tr>
    <tr>
        <td><img width="32" src="https://avatars.githubusercontent.com/u/48932923?s=200&v=4"></td>
        <td><a href="https://tailscale.com">Tailscale</a></td>
        <td>VPN Tunnel, avoids Port-Forwarding</td>
    </tr>
</table>


#### Ryzen PC:
<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://www.proxmox.com/images/proxmox/Proxmox_logo_standard_hex_400px.png#joomlaImage://local-images/proxmox/Proxmox_logo_standard_hex_400px.png?width=400&height=60"></td>
        <td><a href="https://www.proxmox.com/en/products/proxmox-virtual-environment/overview">Proxmox Virtual Environment</a></td>
        <td>Virtualization Server Management</td>
    </tr>
</table>



### Acknowledgements

References used:
- https://perseuslynx.dev/blog/nextcloud-tailscale
- https://github.com/AdguardTeam/AdGuardHome/wiki/Docker
- https://www.youtube.com/watch?v=lFzWDJcRsqo
- https://github.com/khuedoan/homelab
- https://app.diagrams.net/
- https://creately.com/guides/how-to-draw-a-network-diagram/

