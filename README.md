# Building-Your-Cybersecurity-Home-Lab-using-Red-Hat-Enterprise-Linux-RHEL
Building Your Cybersecurity Home Lab Using Red Hat Enterprise Linux (RHEL)
We'll rebuild the lab around the architecture we previously established: Red Hat Enterprise Linux as your primary operating system, with Kali Linux and Parrot Security running as virtual machines.

The goal is to create a professional cybersecurity environment where you can practice Linux administration, networking, penetration testing, vulnerability assessment, security monitoring, and incident response.
1. Your computer specifications


Dell Latitude 7230
Suitable for this lab
Your existing hardware


Component	Specification
Processor	Intel Core i7-1255U
RAM	32 GB
Storage	1 TB SSD
Current OS	Windows 11
Planned OS	Red Hat Enterprise Linux
Your 32 GB of RAM and 1 TB SSD give you a good foundation for running multiple cybersecurity virtual machines.
2. Planned lab architecture
Dell Latitude 7230

Physical computer

Red Hat Enterprise Linux 10
Primary operating system / Host

Linux administration • Virtualization • Security monitoring

KVM / QEMU / libvirt



Kali Linux

Penetration testing
Virtual machine 1




Parrot Security

Security testing
Virtual machine 2




Why this architecture?
- RHEL provides your professional Linux administration environment.
- Kali provides penetration-testing tools.
- Parrot provides another security-testing environment.
- KVM/QEMU provides virtualization directly within Linux.
This also gives you experience with enterprise Linux technologies rather than relying exclusively on security-focused distributions.
3. Prepare your Dell Latitude 7230
Before installing RHEL, check your computer's firmware settings.
Step 1: Enter BIOS/UEFI
1. Shut down the Dell.
2. Power it on and repeatedly press F2.
3. Locate the virtualization settings.
4. Confirm that Intel Virtualization Technology (VT-x) is enabled.
5. Enable VT-d if available.
6. Save changes and exit.
These settings allow your computer to run virtual machines efficiently.
Step 2: Prepare installation media
You will need:
- An 8 GB or larger USB flash drive (16 GB recommended).
- RHEL 10 installation ISO.
- A USB imaging utility such as Rufus.
Download RHEL from:
Red Hat Developer – RHEL downloadYou can use the free Red Hat Developer Subscription for Individuals, subject to its terms.

Download Rufus:
Rufus official websiteStep 3: Create your bootable USB
1. Insert your USB drive.
2. Open Rufus.
3. Select your USB device.
4. Select the RHEL ISO.
5. Use GPT partition scheme.
6. Select UEFI as the target system.
7. Start the process.
maketecheasier.com


Important: Creating the bootable USB erases the USB drive.
4. Install Red Hat Enterprise Linux




8






1. Insert your bootable USB.
2. Restart the Dell.
3. Press F12 to open the boot menu.
4. Select your USB device.
5. Choose Install Red Hat Enterprise Linux.
Recommended installation configuration
Setting	Selection
Installation destination	Internal 1 TB SSD
Software selection	Workstation
Desktop	GNOME
Network	Enabled
Hostname	cyberlab-rhel
Disk encryption	LUKS enabled
User account	Create administrator account
Root account	Configure securely
I recommend using full-disk encryption with LUKS because your lab may eventually contain security reports, packet captures, credentials for test environments, and other sensitive material.

Warning: Replacing Windows 11 will erase the existing Windows installation and its data. Back up anything you need before proceeding.
5. Update and prepare RHEL
After installation, open Terminal.

First, update the operating system:
sudo dnf update -y


Restart if necessary:
sudo reboot


Check your RHEL version:
cat /etc/redhat-release


Check your processor:
lscpu


Check your available memory:
free -h


Check storage:
lsblk


These commands help you verify that the operating system recognizes your hardware correctly.
6. Install virtualization software
This is where you turn RHEL into a virtualization host.

We will use:
Technology	Purpose
KVM	Hardware-assisted virtualization
QEMU	Virtual machine emulation
libvirt	Virtual machine management
virt-install	Creating virtual machines
virt-viewer	Accessing virtual machine displays
Install the virtualization packages:
sudo dnf install -y \
qemu-kvm \
libvirt \
virt-install \
virt-viewer \
cockpit-machines


Enable virtualization management:
sudo systemctl enable --now libvirtd


Add your account to the libvirt group:
sudo usermod -aG libvirt "$USER"


Log out and back in for the group membership to take effect.

Check whether hardware virtualization is available:
virt-host-validate


Check that libvirt is running:
sudo virsh list --all


Expected result: You should be able to access the virtualization environment and see an empty virtual machine list.
7. Establish your virtual machine storage
Create a dedicated directory for your virtual machines:
sudo mkdir -p /var/lib/libvirt/images


Your virtual machines will use virtual disk images rather than separate physical drives.
Recommended VM specifications


Kali Linux
VM 1
Resource	Allocation
RAM	6 GB
CPU	2 cores
Storage	100 GB
Network	NAT / isolated


Parrot Security
VM 2
Resource	Allocation
RAM	4 GB
CPU	2 cores
Storage	80 GB
Network	NAT / isolated
This leaves approximately 22 GB of your physical memory available for RHEL and additional lab services when both VMs are running.
8. Download and install Kali Linux
Official download:
Kali Linux downloadsChoose the 64-bit installer ISO.

Once downloaded, create your VM using the graphical virtualization manager or virt-install.

Example:
sudo virt-install \
--name kali-linux \
--memory 6144 \
--vcpus 2 \
--disk size=100,bus=virtio \
--cdrom /path/to/kali-linux.iso \
--os-variant generic \
--network network=default \
--graphics spice


Replace the ISO path with the actual location of your downloaded file.

Follow the Kali installation wizard.
9. Download and install Parrot Security
Official download:
Parrot Security downloadsChoose the Security Edition, 64-bit installer.

Create the second VM:
sudo virt-install \
--name parrot-security \
--memory 4096 \
--vcpus 2 \
--disk size=80,bus=virtio \
--cdrom /path/to/parrot-security.iso \
--os-variant generic \
--network network=default \
--graphics spice


Complete the installation.

You now have three Linux environments:
1. RHEL – Your primary workstation.
2. Kali – Your penetration-testing environment.
3. Parrot – Your secondary security-testing environment.
10. Configure your cybersecurity networking lab
This is one of the most important parts of the project.

You want to practice networking and security testing without exposing your home network or other devices unnecessarily.

I recommend three network configurations:
Network 1
NAT Network

Provides internet access for downloading updates and security tools.

Network 2
Isolated Lab Network

Connects your VMs to one another for controlled penetration testing and network analysis without external connectivity.

Network 3
Private Enterprise Simulation

Eventually supports additional Windows Server, Windows client, and Linux machines to simulate an organizational network.


For now, use NAT for updates and a separate isolated network for security exercises. Avoid bridging vulnerable machines directly to your home LAN.
11. Install your cybersecurity tools
These are the tools I recommend incorporating into your lab.


Wireshark

Network packet analysis, protocols, traffic inspection, and troubleshooting.
Official website



Nmap

Network discovery, port scanning, and service identification.
Official website



Metasploit

Penetration testing and vulnerability validation in authorized lab environments.
Official website



Burp Suite

Web application security testing.
Official website



OpenSCAP

Security configuration assessments and compliance scanning.
Official website



Ansible

Linux administration and infrastructure automation.
Official website


Additional tools to incorporate:
Tool	Primary function
John the Ripper	Password auditing
Gobuster	Web directory discovery
Zeek	Network security monitoring
Podman	Container management
SELinux	Mandatory access control
Firewalld	Host firewall management
Lynis	Linux security auditing
12. Your cybersecurity learning roadmap
Once the lab is operational, I recommend progressing through these areas.
Phase	Subject	Practical exercises
1	Linux administration	Users, groups, permissions, services
2	Networking	TCP/IP, DNS, DHCP, subnetting
3	Network analysis	Wireshark, Nmap, packet inspection
4	System security	SELinux, firewalld, OpenSCAP
5	Penetration testing	Kali, Metasploit, Burp Suite
6	Vulnerability management	Scanning, identifying, documenting vulnerabilities
7	Security monitoring	Zeek, logs, incident investigation
8	Enterprise security	Active Directory, GRC, SIEM concepts
9	Automation	Ansible and Python
13. Your complete lab installation checklist
Installation progress
0/15

[ ] Inspect BIOS/UEFI and enable virtualization
[ ] Download RHEL 10 ISO
[ ] Create bootable USB using Rufus
[ ] Replace Windows 11 with RHEL 10
[ ] Enable LUKS disk encryption
[ ] Update RHEL and verify hardware
[ ] Install KVM, QEMU and libvirt
[ ] Verify virtualization with virt-host-validate
[ ] Create NAT and isolated lab networks
[ ] Download and install Kali Linux VM
[ ] Download and install Parrot Security VM
[ ] Install Wireshark and Nmap
[ ] Configure SELinux and firewalld
[ ] Install OpenSCAP and Ansible
[ ] Create initial VM snapshots
Reset checklist
Where I recommend we start
Rather than trying to complete everything at once, I recommend building this in stages.

Stage 1: Install RHEL and configure the host.

Stage 2: Install virtualization and create Kali and Parrot.

Stage 3: Configure networking and install cybersecurity tools.

Stage 4: Build enterprise security scenarios and practice.

One additional recommendation: eventually add a Windows Server virtual machine so you can practice Active Directory, Group Policy, user management, authentication, and enterprise security monitoring.

That would make this much more than a penetration-testing lab. It would become a broader IT and cybersecurity training environment.
