# Install virtualization software
To use the Trace Labs OSINT Operating System (OS), you will need to use a Virtual Machine (VM). It is suggested that you install the OS in a VM instead of installing it as your computer’s operating system. You can easily create a snapshot before you start your investigations and rollback to it once the CTF event is over.

You can use VirtualBox or VMWare.

If you don’t have a virtualization software, you can download the latest from VirtualBox here: https://www.virtualbox.org/wiki/Downloads

If you have VMWare installed, the instructions on how to import the OVA file is found in the sections below. 

# Download the OVA 
Obtain the OVA from this location https://www.tracelabs.org/trace-labs-osint-vm/ Once downloaded check the hash of the file to ensure that the file you downloaded hasn’t been tampered with. If you have a program that can check file hashes, such as 7-zip this can be done within in Windows Explorer as per the screenshot below:

![](https://user-images.githubusercontent.com/23207476/99901402-6a376100-2d06-11eb-91f2-4573a1ee9c03.jpg)

# Import the OVA file 
into the virtualization software Virtual Box You can find instructions on how to do this here: https://docs.oracle.com/cd/E26217_01/E26796/html/qs-import-vm.html

VMWare Fusion Step 1: Go to File>Import. Choose the OVA file you’ve downloaded.

Step 2: Once you’ve selected the OVA file, click Continue.

![](https://user-images.githubusercontent.com/23207476/99901404-6e637e80-2d06-11eb-88c9-88d6d644c771.png)

Step 3: Save the virtual machine.

![](https://user-images.githubusercontent.com/23207476/99901403-6c99bb00-2d06-11eb-874f-c9f48c06d2e1.png)

Note: If you encounter the message that the import failed because the OVA file did not pass OVF specification conformance or virtual hardware compliance checks, just click Retry.

Step 4: If you want to change the default virtual machine settings, click Customize Settings. Otherwise, just click Finish.

![](https://user-images.githubusercontent.com/23207476/99901405-6f94ab80-2d06-11eb-90e7-d280f4ad2aa6.png)

VMWare Workstation Pro Step 1: Go to File> Open. Select the OVA you have downloaded.

![](https://user-images.githubusercontent.com/23207476/99901407-715e6f00-2d06-11eb-9c3b-1f0c5383020b.png)

Step 2: Choose the OVA file you’ve downloaded.

Note: If you encounter the message that the import failed because the OVA file did not pass OVF specification conformance or virtual hardware compliance checks, just click Retry.

Step 3: Wait for a few minutes for the importing to complete. Once it is completed, you will see it saved in your VMWare Workstation and you can use the green play button to start it.

