- Create **fixed** vdi/vhd disk in Virtualbox.

- In order to make the vhd/vdi file bootable in both Legacy BIOS mode and UEFI mode.
You must set VirtualBox to UEFI mode before install OS !!! (Virtualbox System Settings, Extended Features: "Enable EFI"

- Install Linux and configure stuff.

- Shut down the VM. You are done there.

- Open a terminal on host system. Navigate to where the VM is, then use :

- `VBoxManage internalcommands converttoraw filename.vdi filename.img`