---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---
# Installing `Raspberry Pi OS` in a Virtual Machine (`KVM`) on `Ubuntu` (`ICTICT213`)

This guide walks through installing `Raspberry Pi Desktop` (the 64-bit `amd64` edition for PCs) inside `KVM`/`QEMU` using `virt-manager` on an `Ubuntu` host machine, aligned to **ICTICT213 (_Use computer operating systems and hardware_)**.

> [!warning] WHS Safety Checks Before Starting (`PE 2` / `KE 8`)
> Before working at your workstation:
> - Inspect your host computer, monitor, keyboard, mouse, and power cables for any physical damage or frayed leads.
> - Ensure your workstation is ergonomic, dry, and free of hazards before beginning the task.
> - Report any faulty equipment to your assessor immediately before attempting the task.

> [!info] Organisational & Virtual Hardware Specifications (`PC 1.2`, `1.3`, `1.4`)
> - **Host Hardware:** `x86_64` workstation with Intel VT-x or AMD-V enabled, minimum 8 GB RAM, and 25 GB free disk space.
> - **Virtual Hardware (`PC 1.4`):** 2 vCPUs, 2048–4096 MiB RAM, 20.0 GiB `VirtIO` virtual disk (`/dev/vda`), `Virtio` display adapter, and `default` NAT virtual network (`virbr0`).
> - **Operating System (`PC 1.3`):** `Raspberry Pi Desktop` (`Debian`-based `amd64` edition) configured to South Canberra Schools Vocational Training organisational standards (`AU` locale / `Australia/Sydney` timezone, `English (US)` keyboard, unique hostname, non-default local admin user).
> - **Evidence Submission:** Capture all numbered screenshots and terminal outputs for your **Git repository** and **Google Classroom** (`bpkifzza`) assessment portfolio.

## Part 1: Step-by-Step Installation Guide

### Prerequisites (`PC 1.2`, `1.4`)

![[KVM Shared Setup#Host Prerequisites]]

---

### Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host (`PC 1.4`, `2.4`, `2.5`)

![[KVM Shared Setup#Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host]]

---

### Step 2: Download the `x86_64` `Raspberry Pi Desktop` ISO (`PC 1.1`, `1.3`)

Standard `Raspberry Pi OS` images are compiled for ARM processors and will not boot natively in `KVM` on an `x86_64` computer. You must download the PC/Mac `x86_64` ISO image.

1. Open your browser and navigate to the official Raspberry Pi operating system downloads page (`https://www.raspberrypi.com/software/operating-systems/`).
2. Scroll to **Raspberry Pi Desktop** (the `Debian`-based `amd64` edition for PC and Mac) and download the `.iso` file.

![[vmRpiOSDownloaded.png]]

---

### Step 3: Create and Configure the Virtual Machine (`PC 1.3`, `1.4`, `2.2`)

![[KVM Shared Setup#Launch Virt-Manager and Select Local Media]]

4. Click **Browse...** -> **Browse Local**, select your `Raspberry Pi Desktop` `.iso` file, and allow `virt-manager` to grant search permissions if prompted.
5. Uncheck **Automatically detect from the installation media/source**, type **Debian** in the OS search box, and select **Debian 13 (Trixie)** (or **Debian 12 (Bookworm)**). Click **Forward**.
6. Assign virtual hardware resources (`PC 1.4`) and click **Forward**:
   * **Memory:** `2048` MiB (2 GB) minimum; `4096` MiB (4 GB) recommended.
   * **CPUs:** `2` cores.
7. Select **Create a disk image for the virtual machine**, set the size to **20.0 GiB**, and click **Forward**.
8. On the final screen, name the VM `Raspberry-Pi-OS`, verify **Network selection** is set to **Virtual network 'default': NAT**, check **Customize configuration before install**, and click **Finish**:
   * **Configure Graphics (`PC 1.4`, `2.6`):** Select **Video** in the left sidebar and set **Model** to **Virtio**.
   * Click **Apply**, then click **Begin Installation** in the top-left corner.

---

### Step 4: Install `Raspberry Pi Desktop` onto the Virtual Disk (`PC 2.2`, `2.3`)

1. When the VM boots from the ISO (`PC 2.3`), use the arrow keys at the boot menu to select **Run with persistence** (or **Install**).
2. Boot the live desktop, launch **Install Raspberry Pi OS** from the desktop, and press `Enter`.

![[vmRpiDesktop.png]]

3. Follow the on-screen installer prompts (`PC 2.2`, `2.4`):
   * **Language:** Choose `English` and `Australian English` (or `British English`).
   * **Region:** Set to **Australia** and **Sydney** (`Australia/Sydney` timezone — organisational standard).
   * **Keyboard:** Set the keyboard language to **English (US)** and Default (standard Australian QWERTY layout).
   * **Partitioning:** Choose **Guided - use entire disk** (or **Erase disk** in the Calamares installer), select the virtual `vda` disk (`VirtIO Block Device`), and write changes to disk.
   ![[vmRpiEraseDisk.png]]
   * **Confirm Installation:** Create a non-default local `sudo`-enabled user account and password matching your school username, then confirm the installation configuration and press **Install**.

![[vmRpiConfirmInstall.png]]

4. When the installation completes, restart the virtual machine.
5. **Eject the installation ISO:**

![[KVM Shared Setup#Eject the Installation ISO]]

---

### Step 5: Complete First-Boot Setup and Install Guest Drivers/Agents (`PC 2.2`, `2.4`, `2.5`, `2.6`, `3.3`)

1. On first boot into the installed desktop, log in with your newly created account to load the standard **PiXtrix / LXDE** desktop environment.

![[vmRpiInstallComplete.png]]

2. **Install Virtual Hardware Drivers & Guest Agents (`PC 2.5`, `2.6`, `3.3`):**

![[KVM Shared Setup#Install Guest Agents for Display Scaling and Clipboard Sharing]]

3. Verify that the guest drivers and services are actively running:
   ```bash
   systemctl status spice-vdagentd qemu-guest-agent --no-pager
   ```

![[vmRpiResize.gif]]

---

## Part 2: Post-Boot CLI Configuration, Optimisation & Review (`ICTICT213` Tasks)

Open the **Terminal** (`Ctrl + Alt + T`) inside `Raspberry Pi Desktop` to complete the remaining command-line tasks:

### 1. Optimise OS Storage & Package Cache (`PC 3.1`)

1. Record your initial disk space usage before cleanup:
   ```bash
   df -h /
   ```
2. Synchronise the package index, upgrade installed packages, remove orphaned dependencies, and clear cached `.deb` installation files:
   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo apt autoremove -y && sudo apt clean
   ```
3. Confirm storage has been cleared by running `df -h /` again and comparing available space:
   ```bash
   df -h /
   ```

### 2. Customise CLI Prompt & GUI Appearance via CLI (`PC 2.4`, `3.2`)

1. **Customise the Bash Command Prompt Colour (`PC 3.2`):** Back up `~/.bashrc`, append a custom cyan/green `PS1` prompt colour scheme, and reload your shell:
   ```bash
   cp ~/.bashrc ~/.bashrc.bak
   echo 'export PS1="\[\e[1;36m\]\u@\h\[\e[0m\]:\[\e[1;32m\]\w\[\e[0m\]\$ "' >> ~/.bashrc
   source ~/.bashrc
   ```
2. **Customise the Desktop GUI via CLI (`PC 3.2`):** Change the desktop wallpaper via the command line (`pcmanfm`) using an image from `/usr/share/rpd-wallpaper/`:
   ```bash
   ls /usr/share/rpd-wallpaper/
   pcmanfm --set-wallpaper /usr/share/rpd-wallpaper/road.jpg
   ```

### 3. Install Application Software via CLI (`PC 2.5`)

Install required development tools directly from the command line:
```bash
sudo apt install -y git python3
```
*(Verify installation with `git --version` and `python3 --version`.)*

### 4. Assessor Review & Sign-Off (`PC 3.4`)

1. Confirm all required screenshots and terminal outputs are saved and uploaded to your **Git repository** and **Google Classroom** (`bpkifzza`).
2. **Seek Review (`PC 3.4`):** Call your assessor over to inspect your running `Raspberry Pi Desktop` virtual machine, demonstrate your CLI customisations and guest driver functionality, and confirm all actions are complete.
3. Shut down `Raspberry Pi Desktop` cleanly before closing `virt-manager` (`sudo shutdown -h now`).

---

## Part 3: Technical Theory — How `KVM` Runs `Raspberry Pi Desktop` (`PC 1.1`, `2.1`, `2.3`, `2.6`, `3.3`)

Running `Raspberry Pi OS` on an `Ubuntu` computer involves crossing two distinct technical boundaries: **Type-1 kernel-level virtualisation** and **CPU instruction set architecture (ISA)**.

### 1. Type-1 Hypervisor Architecture (`KVM` + `QEMU` + `libvirt`) (`PC 2.1`, `2.3`)

Unlike Type-2 hypervisors (such as VirtualBox) that run as user-space applications on top of the host operating system, `KVM` (Kernel-based Virtual Machine) turns the `Ubuntu` Linux kernel itself into a **Type-1 (bare-metal) hypervisor**.

```mermaid
flowchart TD
    A["Raspberry Pi Desktop (Guest OS & Applications)"] --> B["Virtual Hardware (vCPU, VirtIO Disk, NAT NIC, SPICE Display)"]
    B --> C["QEMU User-Space Emulator (Peripherals & I/O)"]
    C <--> D["Ubuntu Linux Kernel + KVM Module (kvm.ko / kvm_intel / kvm_amd)"]
    D --> E["Physical Hardware (x86_64 CPU with VT-x/AMD-V, RAM, NVMe SSD)"]
```

* **`KVM` (`kvm.ko`):** Uses hardware-assisted virtualisation extensions (**Intel VT-x** or **AMD-V**) to run guest `x86_64` CPU instructions directly on your physical processor cores at near-native speed.
* **`QEMU`:** Emulates virtual peripherals—such as `VirtIO` storage controllers, network cards, USB hubs, and `Virtio` graphics—for the guest OS.
* **`libvirt` & `virt-manager`:** `libvirtd` manages VM lifecycles and virtual networking in the background, while `virt-manager` provides the graphical console.

### 2. Instruction Set Architecture (`ARM64` vs. `x86_64`) (`PC 1.1`, `2.1`)

Physical Raspberry Pi boards (Pi 3, 4, and 5) use **ARM** processors (`aarch64`), which rely on a Reduced Instruction Set Computing (RISC) design. Most desktop and laptop computers running `Ubuntu` use **`x86_64`** processors (Intel or AMD), which use a Complex Instruction Set Computing (CISC) design.

> [!note] Why Standard Raspberry Pi Images Fail in Hardware Virtualisation
> `KVM` passes `x86_64` machine code directly to your host CPU rather than translating foreign CPU instructions. Booting a standard `ARM64` `Raspberry Pi OS` image in a standard `x86_64` `KVM` virtual machine fails immediately because your physical CPU cannot natively decode ARM instructions.

`Raspberry Pi Desktop` solves this by packaging the official Raspberry Pi desktop environment and utilities on top of standard 64-bit `Debian` (`amd64`), allowing `KVM` to execute it natively without slow full-CPU emulation.

### 3. Virtual Storage, Networking, and Paravirtualised Drivers (`PC 2.1`, `2.6`, `3.3`)

* **`.qcow2` (QEMU Copy-On-Write) Disk Image:** The 20 GiB virtual disk appears inside the guest as a high-speed paravirtualised block device (`/dev/vda`). Thin provisioning ensures the `.qcow2` file on your `Ubuntu` SSD only consumes space as files are written inside the VM.
* **Virtual `default` NAT Network:** `libvirt` creates a virtual bridge (`virbr0`) that acts as a NAT router. Outbound network traffic from `Raspberry Pi Desktop` is translated through your `Ubuntu` host's IP address, providing immediate internet access without requiring a separate IP lease on your local network.
* **Guest Agents (`spice-vdagent` & `qemu-guest-agent`):** Installing `spice-vdagent` enables seamless mouse pointer integration, bidirectional clipboard sharing, and automatic display resolution scaling whenever you resize the `virt-manager` window.

---
