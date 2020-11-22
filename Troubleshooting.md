# The virtual machine is running slowly!
See the following links to increase the amount of resources in the virtual machine so that you can run more applications concurrently.

VMWare: https://kb.vmware.com/s/article/1004059 VirtualBox: https://docs.bitnami.com/virtual-machine/faq/administration/increase-memory/ // I can’t install VMWare or VirtualBox on Windows 10

Windows 10 has a new feature called Credential Guard which stops VMware being installed. You may want to refer to the following Microsoft article. https://support.microsoft.com/en-au/help/3204980/virtualization-applications-do-not-work-together-with-hyper-v-device-g // Intel/AMD Virtualization not enabled in BIOS

You may get an error such as this when trying to power on a virtual machine. If so, it means you need to enable virtualization in your BIOS.

![](https://user-images.githubusercontent.com/23207476/99901416-758a8c80-2d06-11eb-9e23-210582475a78.png)

https://www.howtogeek.com/213795/how-to-enable-intel-vt-x-in-your-computers-bios-or-uefi-firmware/

# The screen is hard to read On high definition monitors the virtual machine may appear to be hard to read. Please refer to this guide:

https://www.kali.org/docs/general-use/hidpi/

// Failed to import appliance. Code: NS_ERROR_INVALID_ARG(0x80070057)

If you encounter a message in VirtualBox that it failed to import appliance, there is not enough space on the disk. Refer to the VM specs and make sure there’s enough hard disk space.