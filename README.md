# Northern Apex Connect

Official Northern Apex customer app downloads.

- [Download for Windows 11 — x64 EXE](https://github.com/rgbedin2/northern-apex-downloads/releases/latest/download/Northern-Apex-Connect.exe)
- [Download for macOS 15.1 or later — Intel and Apple Silicon DMG](https://github.com/rgbedin2/northern-apex-downloads/releases/latest/download/Northern-Apex-Connect.dmg)

Current development version: **0.2.18**. Use with Northern Apex Operator 0.2.18.

Enter your technician’s five-minute code and select **Start session**. If prompted, review your appointment and sign via the link in your latest booking email. Return to Connect, select **Check signature** and confirm the software authorization before connecting. If your code expires, ask your technician for a new one.

**Test connection** is optional and works without a booking. See the [setup guide](https://northern-apex.com/setup-guide) for help.

Follow the highlighted step in Connect. The animated LIVE badge shows when your technician is connected. Find network and support tools under **Session details**.

Before iDrive 6 HUD map setup, your technician can run a read-only compatibility check. Connect shows separate results for the CarPlay library, BMW Connectivity and the display. If setup is blocked, choose **Save compatibility report…** and review the text file before sharing it. It includes software identifiers, file hashes and check results. The app does not send it to the map developers.

For iDrive 6 HUD maps, stay parked and zoom in and out in Apple Maps when prompted. If the map appears only in the instrument cluster, enable the car’s HUD navigation view. Confirm only when you can see the street map projected on the windshield, zoom works and CarPlay audio sounds normal.

If a step fails, keep Connect open and ENET connected. Your technician can collect support diagnostics; use **Save support ZIP…** to save the report and share it with Northern Apex. Reports contain diagnostic logs and hashes, exclude original-file backups and firmware, and identify unavailable checks. Installation is never repeated automatically.

Automatic ENET setup remains enabled by default. Approve the system administrator prompt if asked; there are no IP addresses to enter. The app restores the previous network settings at session end. Existing suitable manual configurations remain unchanged.

Automatic relay recovery and connection diagnostics remain available. During recovery, keep the app open and wait for your technician to check the E-Sys result. Interrupted coding commands are never repeated automatically.

Connect your BMW to the laptop with an OBD-to-ENET cable, keep the laptop online, and follow the app's session guide.

These are development builds. The Windows app is unsigned. The macOS app uses an ad-hoc signature and requires macOS security approval when first opened.

[View the latest release and checksums](https://github.com/rgbedin2/northern-apex-downloads/releases/latest).
