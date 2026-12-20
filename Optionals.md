# Flatpak (optional)

Audit is built and tested as a native app. Flathub is optional.

A Flatpak cannot see most of the computer, so it audits less:

- It reads the host's `/etc` and `/usr` (read-only) and most kernel settings.
- Network, open ports, disks, mounts and the microphone show "Couldn't check".
- Flatpak's own filter may stop the kernel read-only lock; the window then says it is off.

Before building:

**Share Your Ideas**
  
<img width="1480" height="888" alt="image" src="https://github.com/user-attachments/assets/ce55f950-2d1f-4863-9504-670d3bc4fca4" />
