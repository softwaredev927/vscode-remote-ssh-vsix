To debug an Ubuntu server project from Windows, you must first establish an SSH connection through VS Code and then install the necessary language-specific extensions on the remote server itself. 
Visual Studio Code
Visual Studio Code
 +1
1. Establish the Remote Connection 
Install Extension: On your Windows machine, install the Remote - SSH extension from the Marketplace.
Connect to Host:
Press F1 or Ctrl+Shift+P to open the Command Palette.
Select Remote-SSH: Connect to Host....
Enter your connection string: username@server-ip-or-hostname.
A new VS Code window will open. If prompted, enter your password or select your SSH key.
Open Project: Once connected (indicated by a green bar in the bottom-left corner), go to File > Open Folder and select your project directory on the Ubuntu server. 
Visual Studio Code
Visual Studio Code
 +5
2. Install Debugging Tools on the Remote 
VS Code extensions for debugging (like Python, C/C++, or Node.js) must be installed on the remote host, not just locally on Windows. 
Visual Studio Code
Visual Studio Code
 +1
Open the Extensions view (Ctrl+Shift+X) while connected to the remote.
Search for the language extension you need (e.g., C/C++ or Python).
Click Install on SSH: [HostName]. 
GitHub
GitHub
 +1
3. Configure and Run the Debugger 
Once the tools are installed on Ubuntu, debugging works exactly as it does locally. 
Read the Docs
Read the Docs
Create Launch Config: Go to the Run and Debug view and click create a launch.json file if one doesn't exist.
Set Breakpoints: Click in the margin (gutter) next to your code line numbers on the remote file.
Start Debugging: Press F5. The application will launch on the Ubuntu server, and VS Code on Windows will catch the breakpoints. 
Visual Studio Code
Visual Studio Code
 +4
