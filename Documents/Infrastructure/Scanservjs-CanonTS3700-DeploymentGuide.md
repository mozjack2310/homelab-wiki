Scanservjs & Canon TS3700 Deployment Guide

This document details the configuration, troubleshooting steps, and final working architecture for running Scanservjs in a Podman container on a Red Hat Enterprise Linux (RHEL) VM (hosted on Proxmox VE), integrated with a Canon TS3700 series multi-function scanner.

Architecture Overview

+-------------------------------------------------------------+
| Proxmox VE Host                                             |
|                                                             |
|  +-------------------------------------------------------+  |
|  | RHEL 9 VM (192.168.50.101)                            |  |
|  |                                                       |  |
|  |   +-----------------------------------------------+   |  |
|  |   | Podman Container: scanservjs                  |   |  |
|  |   | - SANE Backend: sane-airscan                  |   |  |
|  |   | - Driverless eSCL protocol over HTTP          |   |  |
|  |   +-----------------------------------------------+   |  |
|  +---------------------------|---------------------------+  |
+------------------------------|------------------------------+
                               | Cross-VLAN HTTP (TCP 80)
                               v
+-------------------------------------------------------------+
| IoT / Wireless Network (192.168.210.183)                    |
|                                                             |
|  +-------------------------------------------------------+  |
|  | Canon TS3700 Series Printer / Scanner                 |  |
|  | - Native eSCL Endpoint: http://192.168.210.183:80/eSCL|  |
|  +-------------------------------------------------------+  |
+-------------------------------------------------------------+


Root Cause Analysis: Why Direct USB Failed

During initial configuration, direct USB passthrough from Proxmox to the RHEL guest VM was attempted. This method was abandoned due to an insurmountable combination of kernel and driver conflicts specific to this hardware:

The Hijacker (ipp-usb): Modern Linux distributions run an ipp-usb daemon that intercepts USB printers and forces network emulation. The Canon TS3700 firmware is highly unstable when receiving these emulated eSCL commands over physical USB, causing the device controller to panic and drop the connection.

Outdated Native Drivers: Bypassing ipp-usb (via masking) to use raw USB (libusb) failed because the ultra-lightweight Debian base image used by Scanservjs contains a version of the native sane-pixma driver (v0.28.6) that is too old to recognize the TS3700's specific hardware hex codes.

The Airscan Paradox: The sane-airscan driver strictly requires a network connection or a functional ipp-usb bridge. Because ipp-usb crashes the Canon hardware, airscan cannot be used over USB.

The Solution: Connect the printer to the local Wi-Fi, completely bypassing the host's physical USB stack, and query the printer's native web server over the network.

Complete Deployment Guide

Prerequisites

RHEL Host: Running Podman.

Network Routing: The host and printer are on separate VLANs (Host on .50, Printer on .210). Ensure the pfSense firewall has a rule allowing the host to reach the printer's IP on TCP Port 80.

SELinux: Enforcing on the host (the deployment commands handle temporary container labeling).

Step 1: System Host Clean-up (If migrating from USB)

Ensure the host OS is not aggressively hoarding USB protocols or carrying stale SANE configurations:

sudo systemctl unmask ipp-usb
sudo systemctl enable --now ipp-usb
rm -f ~/scanservjs/sane-config/*


Step 2: Create the sane-airscan Configuration

The Scanservjs container lacks an Avahi/mDNS daemon, which causes the sane-airscan driver to crash if it attempts to auto-discover devices on the network. We must disable discovery and hardcode the printer's Wi-Fi IP address.

Create the file ~/scanservjs/sane-config/airscan.conf with the following contents:

[options]
discovery = disable

[devices]
"Canon TS3700 WiFi" = http://192.168.210.183:80/eSCL/


Step 3: Validate Network Path

Verify that the RHEL host can traverse the VLANs and receive an XML response from the printer's web server:

curl -i --connect-timeout 5 http://192.168.210.183:80/eSCL/ScannerCapabilities


An HTTP/1.1 200 OK response with an XML payload indicates successful routing.

Step 4: Deploy Scanservjs

Run the following Podman command to deploy the container.

Important Flags:

--network host: Required for the container to route out to the Wi-Fi network.

--security-opt label=disable: Temporarily relaxes SELinux strict confinement for this specific container instance, allowing it to bind to host network ports.

:z: Automatically applies the container_file_t SELinux context to the mounted host directories so the container can read/write to them.

sudo podman run -d \
  --name scanservjs \
  --network host \
  --security-opt label=disable \
  -v ~/scanservjs/data:/app/data:z \
  -v ~/scanservjs/config:/app/config:z \
  -v ~/scanservjs/sane-config/airscan.conf:/etc/sane.d/airscan.conf:z \
  --restart unless-stopped \
  docker.io/sbs20/scanservjs:latest


Step 5: Verify SANE Discovery

Test the SANE driver's ability to read the configuration and bind to the remote IP:

sudo podman exec -it scanservjs scanimage -L


Expected Output:
device 'airscan:e0:Canon TS3700 WiFi' is a eSCL Canon TS3700 WiFi ip=192.168.210.183

6. Access the UI

Navigate to http://<RHEL-HOST-IP>:8080 in your web browser. The scanner will be available in the device dropdown menu.
