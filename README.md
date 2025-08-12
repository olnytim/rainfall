# Rainfall (42 School Project)

This repository contains the solution for the "rainfall" project from 42 School.

## The Challenge: Running x86_64 on Apple Silicon

The project is designed to run on an `x86_64` architecture. This presents a significant challenge when trying to run it on Apple Silicon Macs, which use an ARM-based architecture, due to the incompatibility between them.

## The Solution: A Remote QEMU Environment on DigitalOcean

To overcome this, I set up a remote development environment using a DigitalOcean droplet. This allowed me to run the `x86_64` image in a native environment using QEMU and access it remotely.

This guide details the steps to get the virtual machine running.

## About the Rainfall Project

You are absolutely right, and thank you for the correction. My previous description was for a different project.

The **Rainfall** project is a series of binary exploitation challenges designed to teach about software security and vulnerabilities in an i386 system. It's a "Capture The Flag" (CTF) style project where the goal is to escalate privileges level by level.

The core task for each level is:

1.  **Log In:** Connect to the provided virtual machine via SSH (`ssh level0@<IP> -p 4242`).
2.  **Find a Vulnerability:** Analyze the provided binary for the current level to find a security flaw.
3.  **Exploit It:** Write an exploit to leverage the vulnerability.
4.  **Escalate Privileges:** Use the exploit to read the password for the next level, which is stored in a `.pass` file in the next user's home directory (e.g., `/home/user/level1/.pass`).
5.  **Advance:** Use the retrieved password to log in as the next user and move to the next challenge.

This project is a deep dive into how programs work at a low level and how common programming mistakes can be exploited.

## Project Structure and Deliverables

For each level you solve, you must document your solution in a specific directory structure within this repository.

For each `levelX` (from `level0` to `level9` and bonuses), you must have a directory containing:

*   `walkthrough`: A text file explaining the steps you took to find and exploit the vulnerability.
*   `source`: The source code of your exploit (e.g., in C, Python, or as a shell command).
*   `flag`: A file containing the password you retrieved for the next level.
*   `Ressources/`: A directory for any additional files or notes that helped you solve the challenge.

**Example structure:**

```
.
├── level0
│   ├── flag
│   ├── source
│   ├── walkthrough
│   └── Ressources
│       └── ...
├── level1
│   ├── ...
└── ...
```

### Step 1: Prepare the Environment

1.  **Create a DigitalOcean Droplet:** Start with a standard Ubuntu droplet.
2.  **Install QEMU:** Connect to your droplet via SSH and install QEMU.
    ```bash
    sudo apt update
    sudo apt install qemu-system-x86 qemu-utils
    ```
3.  **Upload the ISO:** Upload your `Rainfall.iso` file to the droplet (e.g., into the `/root/` directory).

### Step 2: Create a Virtual Disk

If you don't have a disk image yet, create one. This command creates a 10GB qcow2 disk image.

```bash
qemu-img create -f qcow2 rainfall-disk.qcow2 10G
```

### Step 3: Install the OS via VNC

This command starts the VM, boots from the ISO, and exposes a VNC server on port 5900.

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -M q35,accel=kvm \
  -cpu host -smp 2 -m 2048 \
  -vga std \
  -drive file=rainfall-disk.qcow2,if=virtio,format=qcow2,media=disk \
  -cdrom /root/Rainfall.iso \
  -boot once=d \
  -display none -vnc 0.0.0.0:0
```

**To connect to the VM and install the OS:**

1.  **Create an SSH Tunnel:** For a secure connection, open a new terminal on your local machine and run this command. It forwards the droplet's port 5900 to your local port 5900.
    ```bash
    ssh -L 5900:localhost:5900 root@<YOUR_DROPLET_IP>
    ```
2.  **Connect with a VNC Client:** Use any VNC client (like VNC Viewer) and connect to `localhost:5900`.
3.  **Install the System:**
    *   Install the OS onto the `/dev/vda` (VirtIO) disk.
    *   Install the GRUB bootloader to the Master Boot Record (MBR).

### Step 4: Run the VM After Installation

Once the installation is complete, stop the QEMU process on your droplet (Ctrl+C).

Restart the VM without the ISO file, booting from the hard disk (`-boot once=c`).

```bash
qemu-system-x86_64 \
  -enable-kvm \
  -M q35,accel=kvm \
  -cpu host -smp 2 -m 2048 \
  -vga std \
  -drive file=rainfall-disk.qcow2,if=virtio,format=qcow2,media=disk \
  -boot once=c \
  -display none -vnc 0.0.0.0:0
```

You can now reconnect using the same SSH tunnel and VNC client to use your installed system.
