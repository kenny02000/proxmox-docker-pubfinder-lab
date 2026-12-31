# Proxmox home lab

Guide to install Proxmox VE on a spare PC, create an Ubuntu Server VM, install Docker Compose, and host a nearby-pubs demo app. The app uses Geoapify Places and sorts results by distance; it does not claim a best rating without review data. Never commit your API key.

## Requirements
Spare x86-64 PC (selected disk is erased), wired Ethernet, second computer, hardware virtualization enabled, and Geoapify Places API key. 16 GB RAM and SSD recommended; 8 GB can work for one small VM. Back up the target disk first.

## Install Proxmox VE
1. Download current ISO at https://www.proxmox.com/en/downloads/proxmox-virtual-environment and read release notes.
2. Write ISO to USB (erases USB), boot the PC, choose Install Proxmox VE.
3. Select the target disk carefully (it is erased). Set region, strong root password, and network settings. Prefer wired Ethernet and a stable home IP. Record the address.
4. Reboot without USB. From another device visit https://PROXMOX-IP:8006 and sign in as root, realm Linux PAM.

## Ubuntu VM and Docker
1. Download Ubuntu Server LTS from https://ubuntu.com/download/server; upload its ISO in Proxmox under local storage, ISO Images.
2. Create a VM named docker-host: 2 CPU cores, 4 GB RAM, 32 GB disk, VirtIO network on vmbr0. Leave RAM for Proxmox. Start and install Ubuntu; install OpenSSH if useful. Update Ubuntu and record its IP.
3. Follow Docker’s official Ubuntu instructions at https://docs.docker.com/engine/install/ubuntu/ to install Docker Engine, CLI, containerd, and Compose plugin. Verify with sudo docker run hello-world and docker compose version. The docker group gives root-equivalent access; add only trusted admins.

## Run Pub Finder
1. Get a Geoapify Places API key: https://apidocs.geoapify.com/docs/places/ . Keep it private.
2. Copy the pubfinder folder to Ubuntu. Create a private .env from .env.example and set GEOAPIFY_API_KEY=your_key. The .env file is ignored by Git.
3. Run docker compose up -d --build. View logs with docker compose logs -f.
4. Open http://VM-IP:3000 on your home network. Browser location generally requires localhost or HTTPS; otherwise enter latitude and longitude manually. Stop with docker compose down.

The app sends a search area and API key to Geoapify. Browser location asks permission and is used for the search. Check the provider’s privacy terms and usage limits. Do not expose publicly without HTTPS, authentication, and rate limits. Follow map attribution at https://www.openstreetmap.org/copyright

## Status
Prepared for generic home PC/server; not verified on physical Proxmox hardware by maintainers. Report issues with hardware details and errors. Ubuntu docs: https://ubuntu.com/server/docs . Browser geolocation requirements: https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API

MIT License; see LICENSE.
