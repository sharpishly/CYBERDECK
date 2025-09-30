SkyBox Cyberdeck Roadmap
This roadmap outlines the development phases for the SkyBox Cyberdeck project. Contributions are welcome—see CONTRIBUTORS.md.
Phase 1: Basic Setup (1-2 Weeks)

 Open Sky Box, assess internals (HDD, ports).
 Connect Virgin hub to modem; test WiFi on all devices.
 Install USB hub on laptop; connect phones, camera, HDD.
 Set up Ubuntu software: Plex, ffmpeg, ssh (32-bit).
 Test iPad as secondary display (Duet Display or AirDrop).

Phase 2: Media Center (2-3 Weeks)

 Format Sky Box HDD for NAS (ext4 filesystem).
 Configure Plex/Jellyfin for movie streaming to iPad/phones.
 Integrate LUMIX for photo imports (gphoto2 on Ubuntu).
 Add Bluetooth audio from phones to laptop (PulseAudio).

Phase 3: Surveillance Rig (3-4 Weeks)

 Stream LG phone camera via IP Webcam to laptop.
 Set up LUMIX WiFi for live feed (mjpg-streamer).
 Configure Nokia for SMS alerts (IFTTT or custom script).
 Test VPN on Virgin hub (WireGuard) for secure remote access.

Phase 4: Hacking Toolkit (4-6 Weeks)

 Install 32-bit Kali Linux tools (Wireshark, Nmap).
 Explore Sky Box rooting (JTAG, model-specific exploits).
 Use LG phone for ADB-based proxy or Termux scripting.
 Develop iPad iSH scripts for cross-device automation.

Phase 5: Aesthetic & Portability (Ongoing)

 3D-print iPad bezel for Sky Box lid (Thingiverse designs).
 Add battery pack for hub/laptop (~£20).
 Incorporate RGB LEDs via Arduino (optional).
 Document builds on r/cyberDeck or Hackaday.

Future Ideas

Flash Sky Box with OpenWrt for router mode.
Integrate solar USB charger for off-grid use.
AR overlays with LUMIX photos on iPad.

Check issues for tasks or propose new features!
