---
isCurrent: true
needsUpdating: true
competency:
  - ICTICT213
---

## Step 1: Post-Boot CLI Configuration, Optimisation & Hardware Setup (`Part 2` Assessment Tasks)

Open the **Terminal** (`Ctrl + Alt + T`) to complete the required command-line tasks for **ICTICT213 Part 2**:

### 1.1 Optimise OS Storage & Package Cache (`PC 3.1`)
1. Connect to the **ONE** wifi network as you would on any other device.
2. Record your initial disk space usage before cleanup:
    ```bash
    df -h /
    ```
3. Synchronise the package index, upgrade installed packages, remove orphaned dependencies, and clear cached `.deb` installation files:
    ```bash
    sudo apt update && sudo apt full-upgrade -y
    sudo apt autoremove -y && sudo apt clean
    ```
4. Confirm storage has been cleared by running `df -h /` again and comparing the available space:
    ```bash
    df -h /
    ```

> [!example] 📸 Screenshot 4: Storage Optimisation Before & After (`PC 3.1`) _Capture the terminal output showing `df -h /` before and after running `sudo apt autoremove -y && sudo apt clean`._

### 1.2 Customise CLI Prompt & GUI Appearance via CLI (`PC 2.4`, `3.2`)

1. **Customise the Bash Command Prompt Colour (`PC 3.2`):** Back up `~/.bashrc`, append a custom cyan/green `PS1` prompt colour scheme, and reload your shell:
    ```bash
    cp ~/.bashrc ~/.bashrc.bak
    ```
    
    ```bash
    echo 'export PS1="\[\e[1;36m\]\u@\h\[\e[0m\]:\[\e[1;32m\]\w\[\e[0m\]\$ "' >> ~/.bashrc
    ```
    
    ```bash
    source ~/.bashrc
    ```
    
2. **Customise the Desktop GUI via CLI (`PC 3.2`):** Change the desktop wallpaper via the command line (`pcmanfm`) using an image from `/usr/share/rpd-wallpaper/`:
    ```bash
    ls /usr/share/rpd-wallpaper/
    pcmanfm --set-wallpaper /usr/share/rpd-wallpaper/road.jpg
    ```

> [!example] 📸 Screenshot 5: Customised CLI Prompt & Desktop Wallpaper (`PC 3.2`) _Capture the terminal showing your new coloured command prompt alongside the updated desktop wallpaper applied via CLI._

### 1.3 Install Application Software via CLI (`PC 2.5`)

For the **Robotics & Mechatronics** stream, install **Visual Studio Code** (and Git) directly from the command line:
```bash
sudo apt install -y code git
```

For the **Digital Technology** stream, install **Visual Studio Code** (and Python3) directly from the command line:
```bash
sudo apt install -y code python3
```
##### Use the Visual Studio Code application to install the python extensions.

_(Verification: Run `code --version` and `git --version` in the terminal to confirm installation)._
### 1.4 Configure Hardware Permissions for Arduino Integration (`PC 2.6`, `3.3`)

To allow your user account to communicate with an Arduino microcontroller over USB serial (`/dev/ttyACM0` or `/dev/ttyUSB0`):

1. Add your current user to the `dialout` hardware access group:
    ```bash
    sudo usermod -aG dialout $USER
    ```
2. Plug in your Arduino board via USB and verify kernel driver detection:
    ```bash
    lsusb && ls -l /dev/ttyACM* /dev/ttyUSB* 2>/dev/null
    ```
3. Log out and log back in (or reboot) so the `dialout` group membership takes effect before uploading your Arduino _Blink_ sketch.

> [!example] 📸 Screenshot 6: Software Install & `dialout` Hardware Verification (`PC 2.5`, `2.6`, `3.3`) _Capture the terminal displaying `code --version`, `groups` (confirming `dialout` membership), and `lsusb` showing the connected Arduino device._

## Step 2: Assessor Review & Sign-Off (`PC 3.4`)

Before packing up your workstation:
1. Confirm all 6 screenshots and terminal logs are saved and pushed to your assessment Git repository / uploaded to **Google Classroom** (`bpkifzza`).
2. **Seek Review (`PC 3.4`):** Call your assessor over to inspect your running `Raspberry Pi OS` configuration, demonstrate your CLI customisations, and confirm all assessment actions are complete.
3. Shut down the Raspberry Pi safely before disconnecting power (`sudo shutdown -h now`).