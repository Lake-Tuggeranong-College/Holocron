---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---
# Installing `Pop!_OS` in a Virtual Machine (`KVM`) on `Ubuntu` (`ICTICT213`)

This guide walks through installing `Pop!_OS` (Intel/AMD LTS edition) inside `KVM`/`QEMU` using Virtual Machine Manager (`virt-manager`) on an `Ubuntu` host machine, aligned to **ICTICT213 (_Use computer operating systems and hardware_)**.

> [!warning] WHS Safety Checks Before Starting (`PE 2` / `KE 8`)
> Before working at your workstation:
> - Inspect your host computer, monitor, keyboard, mouse, and power cables for any physical damage or frayed leads.
> - Ensure your workstation is ergonomic, dry, and free of hazards before beginning the task.
> - Report any faulty equipment to your assessor immediately before attempting the task.

> [!info] Organisational & Virtual Hardware Specifications (`PC 1.2`, `1.3`, `1.4`)
> - **Host Hardware:** `x86_64` workstation with Intel VT-x or AMD-V enabled, minimum 8 GB RAM, and 30 GB free disk space.
> - **Virtual Hardware (`PC 1.4`):** 2–4 vCPUs, 4096–8192 MiB RAM, 25–30 GiB `VirtIO` virtual disk (`/dev/vda`), `Virtio` display adapter, and `OVMF` UEFI firmware.
> - **Operating System (`PC 1.3`):** `Pop!_OS` (`x86_64` Intel/AMD LTS edition) configured to South Canberra Schools Vocational Training organisational standards (`AU` locale / `Australia/Sydney` timezone, `English (US)` keyboard, unique hostname, non-default local admin user).
> - **Evidence Submission:** Capture all numbered screenshots and terminal outputs for your **Git repository** and **Google Classroom** (`bpkifzza`) assessment portfolio.

## Part 1: Step-by-Step Installation Guide

### Prerequisites (`PC 1.2`, `1.4`)

![[KVM Shared Setup#Host Prerequisites]]

---

### Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host (`PC 1.4`, `2.4`, `2.5`)

![[KVM Shared Setup#Step 1: Verify Virtualisation Support and Install `KVM` on the `Ubuntu` Host]]

---

### Step 2: Download the `Pop!_OS` Intel/AMD LTS ISO (`PC 1.3`)

1. Open your browser and visit System76's official `Pop!_OS` download page (`https://system76.com/download-pop/`).
![[vmISODownloadPopOS.png]]
2. Download the standard **Pop!_OS LTS** (`x86_64` Intel/AMD) `.iso` image. *(Do not choose the NVIDIA ISO, as the virtual machine uses a virtualised `Virtio` display adapter rather than a physical NVIDIA GPU.)*

![[vmPopOSDownloaded.png]]

---

### Step 3: Create and Configure the Virtual Machine with UEFI (`PC 1.3`, `1.4`, `2.2`)

![[KVM Shared Setup#Launch Virt-Manager and Select Local Media]]

4. Click **Browse...** -> **Browse Local**, select your `pop-os` `.iso` file, and allow `virt-manager` to grant search permissions if prompted.
5. Uncheck **Automatically detect from the installation media/source**, type **Ubuntu** in the OS search field, and select **Ubuntu 24.04 LTS** (or the closest available `Ubuntu` LTS entry). Click **Forward**.
6. Allocate virtual hardware resources (`PC 1.4`) and click **Forward**:
   * **Memory:** `4096` MiB (4 GB) minimum; `8192` MiB (8 GB) recommended.
   * **CPUs:** `2` or `4` cores.
7. Select **Create a disk image for the virtual machine**, set the storage capacity to **25.0 GiB** (or **30.0 GiB**), and click **Forward**.
8. On the final summary screen, name the VM `Pop-OS`, check **Customize configuration before install**, and click **Finish**:
   * **Enable UEFI Firmware (`PC 2.2`, `2.3` — Required for `Pop!_OS`):** In the **Overview** tab, change **Firmware** from `BIOS` to **`UEFI x86_64: /usr/share/OVMF/OVMF_CODE_4M.fd`** (or `OVMF_CODE.fd` without Secure Boot).
   * **Configure Graphics (`PC 1.4`, `2.6`):** In the **Video** tab, set **Model** to **Virtio**.
   * Click **Apply**, then click **Begin Installation** in the top-left corner.

![[vmConfigureUEFI.png]]

---

### Step 4: Install `Pop!_OS` onto the Virtual Disk (`PC 2.2`, `2.3`)

1. When the VM boots past the TianoCore UEFI splash screen (`PC 2.3`), allow it to load into the live `Pop!_OS` environment and launch the **Install Pop!_OS** wizard.

![[vmPopOSInstalling.png]]

2. Step through the graphical installer (`PC 2.2`, `2.4`):
   * **Language & Keyboard:** Select **Australia**, **Australian English**, and **`English (US)`** keyboard layout (organisational standard).
   * **Installation Type:** Select **Clean Install**.
   * **Select Drive:** Choose the virtual `VirtIO Block Device` (`/dev/vda`) and click **Erase and Install**.
   * **User Account & Encryption:** Create a non-default local `sudo`-enabled user account and password matching your school username. On the drive encryption screen, choose **Don't Encrypt** for better virtual disk performance.
   ![[vmPopDontEncrypt.png]]

![[vmPopOSInstallCopying.png]]

3. Wait for the installation to complete, then click **Restart Device**.
4. **Eject the installation ISO:**

![[KVM Shared Setup#Eject the Installation ISO]]

---

### Step 5: Complete First-Boot Setup and Install Guest Drivers/Agents (`PC 2.2`, `2.4`, `2.5`, `2.6`, `3.3`)

1. On first boot into your installed `Pop!_OS` system, log in and complete the initial desktop setup wizard (`COSMIC` / `GNOME` welcome steps), confirming your timezone is set to **`Australia/Sydney`** (`ACT/NSW` standard).

![[vmPopOSInstallComplete.png]]

2. **Install Virtual Hardware Drivers & Guest Agents (`PC 2.5`, `2.6`, `3.3`):** Open a terminal inside `Pop!_OS` (`Super + T`) and install `qemu-guest-agent` and `spice-vdagent` to enable paravirtualised display scaling, mouse integration, and clipboard sharing, then verify they are active:
   ```bash
   sudo apt update
   sudo apt install -y qemu-guest-agent spice-vdagent
   systemctl status spice-vdagentd qemu-guest-agent --no-pager
   sudo reboot
   ```

![[vmPopResize.gif]]

---

## Part 2: Post-Boot CLI Configuration, Optimisation & Review (`ICTICT213` Tasks)

Open the **Terminal** (`Super + T`) inside `Pop!_OS` to complete the remaining command-line tasks:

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
2. **Customise the Desktop GUI via CLI (`PC 3.2`):** Use `gsettings` (or `COSMIC` config CLI) to switch the desktop theme/wallpaper from the terminal:
   ```bash
   gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'
   ```

### 3. Install Application Software via CLI (`PC 2.5`)

Install required development tools directly from the command line:
```bash
sudo apt install -y git python3
```
*(Verify installation with `git --version` and `python3 --version`.)*

### 4. Assessor Review & Sign-Off (`PC 3.4`)

1. Confirm all required screenshots and terminal outputs are saved and uploaded to your **Git repository** and **Google Classroom** (`bpkifzza`).
2. **Seek Review (`PC 3.4`):** Call your assessor over to inspect your running `Pop!_OS` virtual machine, demonstrate your CLI customisations and guest driver functionality, and confirm all actions are complete.
3. Shut down `Pop!_OS` cleanly before closing `virt-manager` (`sudo shutdown -h now`).

---

## Part 3: Technical Theory — How `KVM` Runs `Pop!_OS` (`PC 1.1`, `2.1`, `2.3`)

`Pop!_OS` is derived from `Ubuntu` (`x86_64`), meaning it shares the exact same CPU instruction set architecture as your `Ubuntu` host. However, `Pop!_OS` uses a modern UEFI bootloader architecture (`systemd-boot` and `kernelstub`) rather than legacy BIOS/GRUB (`PC 1.1`, `2.3`), which shapes how the virtual machine must be configured.

### 1. Native `x86_64` Execution via `KVM` (`PC 2.1`)

Because both your `Ubuntu` host and the `Pop!_OS` guest run on the **`x86_64`** architecture, `KVM` does not need to translate CPU instructions.

```mermaid
flowchart TD
    A["Pop!_OS Guest (COSMIC Desktop & Linux Kernel)"] --> B["OVMF UEFI Firmware + Virtual Hardware (vCPU, VirtIO Disk, Virtio GPU)"]
    B --> C["QEMU User-Space Emulator (Peripherals & SPICE Display)"]
    C <--> D["Ubuntu Linux Kernel + KVM Module (kvm.ko / kvm_intel / kvm_amd)"]
    D --> E["Physical Hardware (x86_64 CPU with VT-x/AMD-V, RAM, NVMe SSD)"]
```

* **Near-Native CPU Speed:** `KVM` maps virtual CPU threads (`vCPU`) directly onto physical processor cores using **Intel VT-x** or **AMD-V**, isolating guest memory through kernel page tables (EPT/NPT).
* **Paravirtualised `VirtIO` Devices:** Rather than emulating slow legacy IDE drives or older network cards, `QEMU` exposes paravirtualised `VirtIO` storage (`/dev/vda`) and network (`NIC`) interfaces that communicate directly with `Pop!_OS`'s built-in Linux `virtio` kernel drivers.

### 2. UEFI Firmware (`OVMF`) and `systemd-boot` Isolation (`PC 1.1`, `2.3`)

Unlike standard `Ubuntu` installations that support legacy BIOS booting with GRUB, `Pop!_OS` defaults to **UEFI** booting managed by **`systemd-boot`** and **`kernelstub`**.

> [!note] Why `OVMF` Firmware Is Essential
> Selecting **UEFI x86_64 (`OVMF`)** in `virt-manager` provides a virtualised UEFI environment inside the `.qcow2` disk. Without UEFI enabled, `Pop!_OS` either fails to boot after installation or leaves the virtual disk unbootable.

* **Complete Bootloader Isolation:** When `Pop!_OS` creates its 1 GiB FAT32 EFI System Partition (`/boot/efi`) and root partition (`/`) inside `Pop-OS.qcow2`, those partitions exist solely inside a single file on your `Ubuntu` filesystem. Updating the kernel or bootloader inside `Pop!_OS` cannot affect your host `Ubuntu` system's bootloader.

### 3. Graphics Acceleration (`Virtio` + `SPICE`) (`PC 2.1`, `2.6`, `3.3`)

`Pop!_OS`'s desktop compositor (`COSMIC` / Wayland) relies on hardware-accelerated rendering. Configuring the VM with the **`Virtio`** display adapter and installing **`spice-vdagent`** inside `Pop!_OS` provides a paravirtualised graphics pipeline (`VirGL`) and dynamic display protocol, preventing sluggish frame rates and enabling automatic window resizing and clipboard synchronisation.

---
