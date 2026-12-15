---
isCurrent: true
needsUpdating: true
competency:
  - ICTICT213
---

# How to Flash `Raspberry Pi OS` and Configure Your Pi (`ICTICT213`)

This guide covers preparing a microSD card using **Raspberry Pi Imager**, performing the initial boot on a **Raspberry Pi 4** or **Raspberry Pi 400**, and completing the mandatory **ICTICT213 (**_**Use computer operating systems and hardware**_**)** configuration, optimisation, and hardware integration requirements for the **Robotics & Mechatronics** stream.

> [!warning] WHS Safety Checks Before Starting (`PE 2` / `KE 8`) Before handling hardware or applying power:
> 
> - Inspect the Raspberry Pi board, microSD card, micro-HDMI lead, and **USB-C Power Supply** (5.1V / 3.0A) for physical damage, frayed cables, or bent pins.
>     
> - Ensure your workstation is dry and clear of conductive metal debris that could short-circuit the exposed GPIO pins on the Raspberry Pi 4.
>     
> - Report any faulty equipment to your assessor immediately before attempting the task.
>     

> [!info] Organisational & Hardware Specifications (`PC 1.2`, `1.3`, `1.4`)
> 
> - **Target Hardware:** `Raspberry Pi 4 Model B` or `Raspberry Pi 400` (ARM64 `aarch64` BCM2711 SoC) + USB Mouse, Keyboard, and HDMI Monitor.
>     
> - **Storage Media:** Minimum 16 GB microSD card (32 GB Class 10 / UHS-1 recommended) + USB/built-in card reader.
>     
> - **Operating System:** `Raspberry Pi OS` (64-bit, `Debian` 13 _Trixie_ base) configured to South Canberra Schools Vocational Training organisational standards (`AU` locale, unique hostname, SSH enabled, non-default local admin user).
>     
> - **Evidence Submission:** Capture all numbered screenshots (`📸`) and terminal outputs for your **Git repository** and **Google Classroom** (`bpkifzza`) assessment portfolio.
>     

## Step 1: Install Raspberry Pi Imager (Host OS Specific)

Complete the installation step for your host workstation before continuing to Step 2:

- **`Windows`:** Follow [[Raspberry Pi Imager Installation on Windows]]
- **`macOS`:** Follow [[Raspberry Pi Imager Installation on macOS]]
- **`Ubuntu` Linux:** Follow [[Raspberry Pi Imager Installation on Ubuntu]]

## Step 2: Configure and Write the OS Image (`PC 1.3`, `2.2`)

**Raspberry Pi Imager** uses a multi-stage wizard to download a verified operating system image and inject a `cloud-init` configuration file onto the boot partition. This automates user creation, regional settings, and network provisioning before the first boot.

1. Insert your microSD card into your host computer's card reader.
2. Open **Raspberry Pi Imager**.
3. **Choose Device:** Click **Choose Device** and select either **Raspberry Pi 4** or **Raspberry Pi 400**.
4. **Choose OS:** Click **Choose OS** and select **`Raspberry Pi OS` (64-bit)** (based on `Debian` 13 _Trixie_).
> [!tip] Browser & Software Note Standard 64-bit `Raspberry Pi OS` images omit a web browser by default to reduce system footprint. If you prefer a browser pre-installed, select **`Raspberry Pi OS` (Other)** > **`Raspberry Pi OS` Full (64-bit)**.
5. **Choose Storage:** Click **Choose Storage** and select your microSD card from the list.
> [!danger] Data Loss Warning Writing an OS image performs a raw block-level overwrite, destroying the existing partition table and all data on the target drive. Double-check the drive size and name before proceeding.

> [!example] 📸 Screenshot 1: Imager Main Wizard (`PC 1.3`) _Capture the Raspberry Pi Imager window showing Device (`Raspberry Pi 4` or `Raspberry Pi 400`), Operating System (`Raspberry Pi OS (64-bit)`), and Storage (SD Card capacity) populated before clicking Next._

6. **OS Customisation (Organisational Requirements — `PC 2.2`):** When prompted to apply OS customisation settings, click **Edit Settings** and configure the following tabs:
    - **General Tab:**
        - **Hostname:** Set a unique network identifier matching your student ID (e.g., `pi-student01`).
		- **Locale Settings:** Set Time zone to **`Australia/Sydney`** (ACT/NSW standard) and Keyboard layout to **`us`** (standard Australian QWERTY layout).
        - **Username & Password:** Create a local `sudo`-enabled user (e.g., your school username). _Do not leave default credentials unconfigured._
        - **Wireless LAN:** When you get to this point, press **Skip Customisation** button.
7. **Write and Verify:**
    - Click **Write**, then click **I understand** to write to the SD card.
    - Enter your host computer's administrator password when prompted by the privileged writer helper.
    - Wait for both the **Writing** phase and the **Verifying** phase (SHA-256 checksum validation) to reach 100%.
_Verification:_ A confirmation dialogue appears stating the image has been written and verified, and your host OS automatically unmounts the card. Remove the microSD card safely.

## Step 3: Hardware Assembly and First Boot (`PC 1.4`, `2.2`, `2.3`)

1. **Insert Storage:** With power **disconnected**, slide the microSD card into the spring-loaded slot on the underside of the Raspberry Pi 4 (or the rear slot on the Raspberry Pi 400) with the metal contacts facing the board.
2. **Connect Peripherals (`KE 9`):**
    - Plug the micro-HDMI cable into the **HDMI0** port (the port closest to the USB-C power input).
    - Connect your USB mouse and keyboard to the USB 2.0 (black) or USB 3.0 (blue) ports.
3. **Apply Power:** Plug the USB-C power supply into the **PWR IN** port.

_Verification:_ The red power LED turns on solid, and the green activity (`ACT`) LED flashes irregularly as the kernel loads. On your monitor, observe the bootloader GPU test splash screen, automatic root filesystem resize reboot, and initial load into the **PiXtrix** desktop environment.

1. **First boot:** When the OS loads up it will ask you to set a few things up. Click Next
2. **Set Country:** Set country to **Australia**. Language to **Australian English**. Timezone to **ACT**. Tick the box next to **Use English Language** and **Use US Keyboard**
3. **Create User:** Create a user with the same name and password that you used previously when creating the Rasp Pi OS image.
4. **Connect to Internet:** Skip this section
5. **Install Browser:** Tick the box next to **Install Chromium**
6. **Update:** Skip this section

> [!example] 📸 Screenshot 3: First Boot Desktop & Hardware Verification (`PC 2.2`, `2.4`) _Capture the `Raspberry Pi OS` desktop after first boot showing the top menu bar, local time (`Australia/Sydney`), and active network connection._

## Step 5: Assessor Review & Sign-Off (`PC 3.4`)

Before packing up your workstation:
1. Confirm all 6 screenshots and terminal logs are saved and pushed to your assessment Git repository / uploaded to **Google Classroom** (`bpkifzza`).
2. **Seek Review (`PC 3.4`):** Call your assessor over to inspect your running `Raspberry Pi OS` configuration, demonstrate your CLI customisations, and confirm all assessment actions are complete.
3. Shut down the Raspberry Pi safely before disconnecting power (`sudo shutdown -h now`).


---

Continue onto [[Raspberry Pi OS Optimisation & CLI Customisation]]
