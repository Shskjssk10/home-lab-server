# Section 3: VPN Installation

## Table of Contents
1. [Objectives](#objectives)
2. [Create Virtual Machine](#1-create-virtual-machine)
<!-- 3. [Installing 3x-ui](#2-installing-proxmox)
    - [3.1 What is Proxmox](#31-what-is-proxmox)
    - [3.2 Configure Bootable USB Stick](#32-configure-bootable-usb-stick)
    - [3.3 Booting Proxmox VE](#33-booting-proxmox-ve)
4. [Setting up Cloudflare tunnel](#4-setting-up-proxmox-environment)
    - [4.1 Updating Repositories](#41-updating-repositories)
    - [4.2 Remove the Repository Subscription Notice](#42-remove-the-repository-subscription-notice)
    - [4.3 Configuring Authorised Access to Server](#43-configuring-authorised-access-to-server) -->

## 1. Objectives
- [ ] Download ISO and start up virtual machine
- [ ] Insttalling 3x-ui service and configuring connections
- [ ] Configuring Cloudflare tunnels

## 2. Create Virtual Machine

1. Download Ubuntu Server ISO image from the [Official Ubuntu Website](https://ubuntu.com/download/server#release-notes-tab-lts)

2. On the proxmox GUI, navigate to 'local', then click on 'ISO Images' and then 'Upload' This will be the repository that stores all ISO images that where VMs and CTs will be created from

![Screenshot of ISO Image Repo](../screenshot/section-3/1-iso-image-installation-location-page.png)

3. Select the ISO image previously downloaded and click on 'upload'

![Screenshot of uploading ISO Image](../screenshot/section-3/2-iso-image-installation-edit-details-page.png)

4. The ISO image should be uploaded successfully. This can be verified with the log ending with 'Task OK'

![Screenshot of Successful ISO image upload](../screenshot/section-3/3-iso-image-installation-successful.png)

5. Go back to the node's shell and run the following command

```bash
qm create 100   # VM ID, to edit every time a new one is created
--name vpn-server   
--ostype l26   
--memory 2048 # 2048 -> 2GB / 4096 -> 4GB etc.
--cores 2   
--sockets 1   
--cpu host   
--bios seabios   
--machine pc   
--scsihw virtio-scsi-single   
--scsi0 local-lvm:24,ssd=1,iothread=1   
--ide2 local:iso/[YOUR-IMAGE-NAME].iso,media=cdrom   
--boot order=ide2\;scsi0   
--net0 virtio,bridge=vmbr0   
--agent enabled=1   
--vga std
```

> [!NOTE]
> RAM assigned to a VM is permanently locked to it until the VM is terminated, otherwise no other processes may utilise the allocated RAM to the VM. 

6. Run the VM

```bash
qm start 100
```

7. Follow the Ubuntu Installation Guide and enter login credentials accordingly