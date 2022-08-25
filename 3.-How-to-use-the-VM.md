First of all, you will need to start the VM and access it via terminal.

1. Type in `multipass shell <name>` (use the actual name of the VM instead of <name>).

2. Now you are inside the VM. If you want to interact with it, you will have to install a desktop environment. When you are inside the VM shell, type in `sudo apt update` and copy and paste this command:
`sudo apt install ubuntu-desktop xrdp`.
3. After the processes are done, set a password by typing in `sudo passwd ubuntu`.
4. To interact with the newly installed GUI, press 'Ctrl+D' to exit the VM, and copy and paste these following commands outside of the VM:
`sudo apt install remmina`
`sudo apt install remmina-plugin-rdp`

The final step in launching the GUI client is to type in this command:
`remmina -c rdp://10.49.93.209`
Be sure to replace `10.49.93.209` with your own VM's IP address. Find it by typing in `multipass list` and looking for an IP address.