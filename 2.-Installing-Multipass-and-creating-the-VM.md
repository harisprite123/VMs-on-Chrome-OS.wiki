Since you have now installed the Snap Store, it is time to install Multipass itself. Note that Multipass doesn't have a GUI, so you will need to refer to Multipass's website for the commands.

1. Copy and paste this command:
`sudo snap install multipass`
This won't exactly be very fast, since Snap is substantially slower than APT which already uses outdated system methods.

An important part of this is creating the VM itself. There are many possibilities with this, so choose carefully.
2. Copy and paste this command:
`multipass launch jammy --name haris --cpus 4 --disk 16G --mem 2G`
However, change 'haris' to whatever you want to name it, change the number after 'cpus' to an amount of cores you want to assign to the VM, change 16G to however many GBs you want to assign to it, and change 2G to how much memory you want to assign.

Now check if it is working.

3. Type in the terminal `multipass list` to check if the VM is there.

You have successfully created the VM.