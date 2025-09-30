SkyBox Cyberdeck FAQ
Answers to common questions about the SkyBox Cyberdeck project. See README.md for setup and ROADMAP.md for tasks.
General
Q: What is this project?A: A DIY cyberdeck using a Sky Box as an enclosure, integrating a 32-bit Ubuntu laptop, iPad Mini, Nokia/LG phones, Panasonic LUMIX, and Virgin WiFi hub for media, surveillance, or hacking.
Q: Do I need to root the Sky Box?A: No, you can use it as an enclosure. Rooting (e.g., JTAG for DRX models) is optional for advanced hacks like OpenWrt.
Hardware
Q: My Sky Box model has no HDD. What now?A: Use it as an enclosure. Add a USB SSD (~£20) for storage, connected via the USB hub.
Q: Can I use a different router?A: Yes, any WiFi router works. Virgin hub is used for its Ethernet port and reliability.
Q: My Nokia is a feature phone. Is it useless?A: Not at all! Use it for SMS alerts (IFTTT) or Bluetooth remote control.
Software
Q: Why 32-bit software only?A: The Monza Advent laptop runs 32-bit Ubuntu, limiting app compatibility. Use legacy repos (e.g., apt install wireshark for Kali tools).
Q: How do I stream LUMIX to the laptop?A: Enable WiFi on LUMIX, use mjpg-streamer or Lumix app. For USB, try gphoto2 --capture-tethered.
Troubleshooting
Q: Devices won't connect to the Virgin hub.A: Check IP conflicts (use ifconfig on laptop). Set static IPs or reboot hub. Ensure WPA3 is enabled.
Q: iPad Mini screen mirroring fails.A: Install Duet Display or use AirDrop. Ensure USB-C/Lightning cable is MFi-certified.
Q: Sky Box HDD isn't detected.A: Verify USB enclosure compatibility. Format as ext4 (mkfs.ext4 /dev/sdX) on Ubuntu.
Community
Q: Where can I get help?A: Post on r/cyberDeck, AVForums, or our GitHub issues. Share your build for feedback!
Q: Can I add RGB LEDs or other mods?A: Yes! Check ROADMAP.md for aesthetic tasks. Arduino Nano (~£10) works for LEDs.
Submit new questions via GitHub issues.
