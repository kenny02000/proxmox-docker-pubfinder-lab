# Proxmox Home Server and Docker Pub Finder

A step-by-step home-lab project for installing Proxmox VE on a spare PC, creating an Ubuntu Server VM, installing Docker Compose, and hosting a location-aware nearby-pubs demo app.

The demo searches Geoapify Places and sorts nearby pubs by distance. It does not claim an objective best rating because it has no dependable customer-review data. Never commit an API key to GitHub.

## Project files

Download and extract the [updated source bundle](proxmox-docker-pubfinder-lab-source-mini-pc-verified.zip). It contains the installation docs, Docker configuration, and Pub Finder app.

## Before you begin

- Use a spare 64-bit Intel or AMD PC with hardware virtualization enabled. Proxmox takes over the selected disks and erases the install target. Back up first.
- Wired Ethernet is recommended. Use a second computer or phone to open the web interfaces.
- 16 GB RAM and an SSD are a comfortable starting point; 8 GB can work for one small VM. Leave memory for Proxmox itself.
- You need a Geoapify Places API key. Keep it in the local .env file; never publish it.

## 1. Install Proxmox VE

1. Download the current ISO from https://www.proxmox.com/en/downloads/proxmox-virtual-environment. Check current release notes and requirements.
2. Write the ISO to a USB drive with an imaging tool. This erases the USB drive. Boot the spare PC from it.
3. Choose Install Proxmox VE. Carefully select the target disk, which will be erased. Set region, time zone, keyboard, strong root password, and email.
4. Choose wired networking and a stable home-network address. Record the address shown by the installer. Complete installation, remove the USB, and reboot.
5. From another device on your home network open https://PROXMOX-IP:8006. Sign in as root, realm Linux PAM.

## 2. Create an Ubuntu Server VM

1. Download an Ubuntu Server LTS ISO from https://ubuntu.com/download/server. Upload it in Proxmox to local storage under ISO Images.
2. Choose Create VM and name it docker-host. Attach the ISO. Allocate 2 CPU cores, 4 GB RAM, and at least 32 GB disk. Use VirtIO networking on vmbr0 and leave memory available for the Proxmox host.
3. Start the VM and complete Ubuntu setup. Install OpenSSH Server if useful, apply updates, and record the VM IP address.

## 3. Install Docker Engine and Compose

On the Ubuntu VM, follow Docker’s official guide: https://docs.docker.com/engine/install/ubuntu/. Install Docker Engine, CLI, containerd, and Compose plugin from Docker’s apt repository. Verify with sudo docker run hello-world and docker compose version. Docker group access is root-equivalent; add only trusted administrators.

## 4. Configure and run Pub Finder

1. Create a Geoapify account and API key with Places access: https://apidocs.geoapify.com/docs/places/.
2. Extract the source bundle. Copy the pubfinder folder to your Ubuntu VM.
3. In pubfinder, make a private .env file from .env.example and set GEOAPIFY_API_KEY=your_key. The .env file is ignored by Git.
4. In that folder run docker compose up -d --build. Check logs with docker compose logs -f.
5. On your home network open http://VM-IP:8080. Browser location usually needs localhost or HTTPS; otherwise enter latitude and longitude manually. Stop with docker compose down.

The app sends a search area and key to Geoapify. Browser location asks your permission and is used for the search. Review the provider’s privacy terms and limits. This demo is for a trusted home network; public hosting needs HTTPS, authentication, and rate limits. Follow map attribution at https://www.openstreetmap.org/copyright

## Project test status

Proxmox VE was successfully installed and verified by the project owner and a friend on a mini PC. The exact Proxmox release has not yet been recorded. The Ubuntu guest, Docker setup, Pub Finder container, and Geoapify search remain separate checks and are not being claimed as tested here.

## Official references

- Proxmox VE: https://www.proxmox.com/en/downloads/proxmox-virtual-environment
- Ubuntu Server: https://ubuntu.com/server/docs
- Docker Engine on Ubuntu: https://docs.docker.com/engine/install/ubuntu/
- Geoapify Places: https://apidocs.geoapify.com/docs/places/
- Browser geolocation: https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API
- OpenStreetMap attribution: https://www.openstreetmap.org/copyright

## License

The source bundle includes the MIT License. Third-party products and services retain their own terms.
