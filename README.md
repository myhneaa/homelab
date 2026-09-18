# myhnea's Homelab
Work in progress homelab setup. Self-hosting and experimenting.

### Network Diagram
![Diagram](Photos/network.drawio.png)


### Hardware

<p align="center">
    <img src="Photos/front.jpeg" width="600" />
    <img src="Photos/rear.jpeg" width="600" />
</p>

- Esprimo Q556/2 Mini-PC:
    - **CPU**: Intel Core i5 7500T
    - **Memory**: 16GB 2400MHz CL19
    - **Storage**: 512GB NVMe
        
        *Runs 24/7 on the network as a PVE node*

- Test Bench PC:
    - **CPU**: AMD Ryzen 5 1600X w/ AMD Wraith Stealth cooler
    - **Memory**: Corsair Vengeance LPX 16GB 2400MHz CL16
    - **Motherboard**: Gigabyte A320-DS3 
    - **Storage**: Intenso 120GB SATA3 SSD
    - **GPU**: NVIDIA GeForce GTX 1060 3GB
    - **PSU**: Deepcool PK550D 550W 80+ Bronze
        
        *Powered on only when testing* 

 - Network Infrastructure:
    - **ISP Fiber Home Gateway**
    - **Wi-Fi 6 Access Point (Bridge Mode)**
    - **Unmanaged Switch**: TP-Link LS1005G 


### Services & Software

#### Esprimo Server:
<table align="center">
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
        <td><img width="32" src="https://immich.app/_app/immutable/assets/immich-logo-inline-dark.C4PioLn8.svg"></td>
        <td><a href="https://immich.app">Immich</a></td>
        <td>Self-hosted photo and video backup solution</td>
    </tr>
    <tr>
        <td><img width="32" src="https://jellyfin.org/images/logo.svg"></td>
        <td><a href="https://jellyfin.org">Jellyfin</a></td>
        <td>Media streaming service</td>
    </tr>
    <tr>
        <td><img width="32" src="https://www.proxmox.com/images/proxmox/Proxmox_logo_standard_hex_400px.png#joomlaImage://local-images/proxmox/Proxmox_logo_standard_hex_400px.png?width=400&height=60"></td>
        <td><a href="https://www.proxmox.com/en/products/proxmox-virtual-environment/overview">Proxmox Virtual Environment</a></td>
        <td>Virtualization Server Management</td>
    </tr>
    <tr>
        <td><img width="32" src="https://upload.wikimedia.org/wikipedia/commons/6/66/New_qBittorrent_Logo.svg"></td>
        <td><a href="https://www.qbittorrent.org">qBittorrent</a></td>
        <td>Open-source Bittorrent client</td>
    </tr>
    <tr>
        <td><img width="32" src="https://avatars.githubusercontent.com/u/48932923?s=200&v=4"></td>
        <td><a href="https://tailscale.com">Tailscale</a></td>
        <td>VPN Tunnel, avoids Port-Forwarding</td>
    </tr>
</table> 


#### Ryzen PC:
- Currently used as a bare-metal test bench for trying out various OSes, such as Linux distros and Windows variants (might hackintosh in the future). 



### Acknowledgements

References used:
- https://perseuslynx.dev/blog/nextcloud-tailscale
- https://github.com/AdguardTeam/AdGuardHome/wiki/Docker
- https://www.youtube.com/watch?v=lFzWDJcRsqo
- https://github.com/khuedoan/homelab
- https://app.diagrams.net/
- https://creately.com/guides/how-to-draw-a-network-diagram/
- https://community-scripts.org/ 

