
⚡ LabSwift

Fast, zero-internet LAN file transfer built specifically for computer labs and classrooms.
Stop walking around the room with USB flash drives or waiting on slow cloud uploads. LabSwift lets an instructor push assignments, installers, or datasets to 50+ student PCs simultaneously over your local router (WiFi or Ethernet) with zero internet connection.

<p align="center">
  <img src="LabSwift Receive Files Dashboard.png" alt="App interface demo" width="600">
</p>


✨ Why LabSwift?

• 🔌 100% Offline: Works strictly over your local router/switch. Zero bandwidth wasted, zero external servers.
• 🔍 Zero-Config Auto-Discovery: Student PCs appear on the instructor's dashboard the second they boot up (powered by mDNS/Bonjour).
• 🪑 Classroom Layout Mapping: Rename PCs and organize them by Row & Seat so you can send files to a single student, a specific row, or the entire room.
• 🔒 Set-It-and-Forget-It Security: Configure a lab password once during setup. Only the authenticated Admin PC can push files to student machines.
• 🔔 Lock-Screen Notifications: Student clients run silently in the background and trigger Windows notifications even when the screen is locked.
• 🔄 Auto-Resume & Retry: If a student's WiFi flickers mid-transfer, LabSwift automatically reconnects and finishes the job.

🖥️ How It Works (Admin vs. Client)

LabSwift uses a single installer that lets you choose the machine's role during first-time setup:

Role	Who uses it?	What it does
Admin (1 per lab)	Instructor / Lab Tech	Discovers online PCs, organizes rows/seats, browses local/USB drives, and pushes files with real-time green/red delivery tracking.
Client (Student PCs)	Every workstation	Pairs with the Admin password once, runs silently in the background, and saves incoming files directly to a chosen folder.


🚀 Quick Start


1. For Lab Admins (Pre-built Installer)

(Link to your GitHub Releases page here once you upload your .exe)
1. Download LabSwift-Setup-1.0.0.exe from the Releases tab.
2. Run the installer on the instructor PC and select Admin during setup.
3. Run the same installer on student PCs, select Client, and enter your Admin password.

2. For Developers (Run from Source)

Prerequisites: Node.js, pnpm, and Windows.
bash
# Clone the repository
git clone https://github.com
cd labswift

# Install dependencies
pnpm install

# Start in development mode
pnpm --filter @workspace/labswift run dev
Use code with caution.

📦 Building the Windows Installer

To package LabSwift into a standalone .exe installer with auto-start and desktop shortcut options:
1. Install Inno Setup 6 (note: Inno Setup 7 is also available, though your current script targets Inno Setup 6).
2. Place your application icon at assets/icon.ico.
3. Build the Electron binary:cmd
build\build.bat
Use code with caution.
4. Compile the Windows installer:cmd
build\installer.bat
Use code with caution.
Your finished installer (LabSwift-Setup-1.0.0.exe) will appear in the release\ folder.

🗂️ Project Architecture

Show Code
Download diagram SVG

🤝 Contributing

Contributions, bug reports, and feature requests are welcome! Feel free to open an Issue or submit a Pull Request.

📄 License

Distributed under the MIT License. See LICENSE for more information.
