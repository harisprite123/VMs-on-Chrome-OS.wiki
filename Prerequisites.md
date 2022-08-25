First, you will need to enable Linux on Chromebook (obviously).

1. Press the 'Search', 'Launcher', or 'Meta' key on your keyboard to open the launcher menu and open the 'Settings' app.
2. Click 'Advanced' and then 'Developers'. In that menu, you should find 'Linux development environment' in the first option. If you don't find this option, update your Chromebook and try again. If you still don't see the option, please message me and I will try to help.
3. Click 'Turn on' and type in a username, then wait for the installation to finish and the terminal will pop up.

You have enabled Linux (Crostini). Now, you will have to install the Snap Store. However, if you follow Ubuntu's official instructions, this will not work for Chrome OS. You will have to install some small packages first to make this work.

4. In the Terminal, copy and paste this command:
`sudo apt install libsquashfuse0 squashfuse fuse`
Then type 'y' and press 'Enter' to confirm the download.

Now you can install Snap from Debian's official repositories.

5. Copy and paste this command:
`sudo apt install snapd`
6. Reboot your system to refresh the packages so that they can function properly.

Since you have now installed the Snap Store, it is time to install Multipass itself. Note that Multipass doesn't have a GUI, so you will need to refer to Multipass's website for the commands.

7. Copy and paste this command:
`sudo snap install multipass`
This won't exactly be very fast, since Snap is substantially slower than APT which already uses outdated system methods.

An important part of this is creating the VM itself. There are many possibilities with this, so choose carefully.
8. Copy and paste this command:
`multipass launch jammy --name haris --cpus 4 --disk 16G --mem 2G`
However, change 'haris' to whatever you want to name it, change the number after 'cpus' to an amount of cores you want to assign to the VM, change 16G to however many GBs you want to assign to it, and change 2G to how much memory you want to assign.

Now check if it is working.

9. Type in the terminal `multipass list`