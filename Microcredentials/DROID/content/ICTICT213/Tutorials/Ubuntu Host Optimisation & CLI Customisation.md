---
isCurrent: true
needsUpdating: true
competency: ICTICT213
---
# Practical Lab Worksheet: `Ubuntu` Administration & Drivers (`ICTICT213`)

> [!important] Host Machine Execution
> This tutorial is to be carried out on the **HOST** machine, not in any Virtual Machine, unless otherwise instructed.

> [!warning] WHS Safety Checks Before Starting (`PE 2` / `KE 8`)
> Before working at your workstation:
> - Inspect your host computer, monitor, keyboard, mouse, and power cables for any physical damage or frayed leads.
> - Ensure your workstation is ergonomic, dry, and free of hazards before beginning the task.
> - Report any faulty equipment to your assessor immediately before attempting the task.

> [!info] Organisational & Hardware Specifications (`PC 1.2`, `1.3`, `1.4`)
> - **Host Hardware (`PC 1.4`):** `x86_64` workstation with local SSD/NVMe storage, USB ports, display, keyboard, and mouse.
> - **Operating System (`PC 1.3`):** `Ubuntu` 26.04 LTS configured to South Canberra Schools Vocational Training organisational standards (`AU` locale / `Australia/Sydney` timezone, `English (US)` keyboard, non-default local `sudo`-enabled user).
> - **Evidence Submission (`PC 1.2`):** Record your terminal outputs in the tables provided and capture clear, full-window screenshots (showing your username and custom prompt) for your **Git repository** and **Google Classroom** (`bpkifzza`) assessment portfolio.

### Lab Overview & Summary

In this practical lab, you will perform core operating system administration tasks on **`Ubuntu` 26.04 LTS** aligned to **ICTICT213 (_Use computer operating systems and hardware_)**:
* **Operating System Optimisation (`PC 3.1`):** Measuring disk storage, removing unused package caches, and trimming old `systemd` logs to reclaim drive space.
* **CLI & GUI Customisation (`PC 2.4`, `3.2`):** Using command-line tools (`~/.bashrc` and `gsettings`) to personalise both your terminal prompt/aliases and the GNOME desktop environment.
* **Assessor Review & Sign-Off (`PC 3.4`):** Demonstrating your completed system optimisations and customisations to your assessor.

*(Note: Hardware driver identification, `dialout` permissions, and Arduino **Blink** verification for `PC 2.6` and `3.3` are completed in the companion Arduino setup guide.)*

## Lab Workflow Overview

```mermaid
flowchart LR
    A["Part 1: PC 3.1<br/>Storage & Cache Cleanup<br/>(df, apt, journalctl)"] --> B["Part 2: PC 2.4 & 3.2<br/>CLI & GUI Customisation<br/>(.bashrc & gsettings)"]
    B --> C["Part 3: PC 3.4<br/>Portfolio Checklist &<br/>Assessor Review"]

    style A fill:#1e293b,stroke:#E95420,stroke-width:2px,color:#f8fafc
    style B fill:#1e293b,stroke:#77216F,stroke-width:2px,color:#f8fafc
    style C fill:#1e293b,stroke:#34d399,stroke-width:2px,color:#f8fafc
```

---

## Part 1: Optimise Operating System Using Tools & Utilities (`PC 2.4`, `3.1`)

Over time, cached package archives and old system logs consume valuable disk space. In this task, you will measure available storage, safely reclaim disk space using `Ubuntu`'s package management and journal utilities, and verify the improvement.

### Steps

1. Open the Terminal application (press `Ctrl + Alt + T`) (`PC 2.4`).
2. Inspect your current root filesystem disk usage in human-readable format by running (`PC 3.1`):
   ```bash
   df -h /
   ```
3. Record your **Before Cleanup** storage figures in the table below.
4. Remove orphaned software dependencies and clear cached `.deb` installation files from `/var/cache/apt/archives` (`PC 3.1`):
   ```bash
   sudo apt autoremove -y && sudo apt clean
   ```
5. Trim archived `systemd` system logs older than 7 days to free additional space (`PC 3.1`):
   ```bash
   sudo journalctl --vacuum-time=7d
   ```
6. Re-run `df -h /` and record your **After Cleanup** storage figures below (`PC 3.1`).

### Storage Measurement Record (`PC 3.1`)

| Measurement Stage | Total Size | Used Space | Available Space |
| :--- | :--- | :--- | :--- |
| **Before Cleanup** (`df -h /`) | | | |
| **After Cleanup** (`df -h /`) | | | |

> [!example] Portfolio Screenshot Evidence `PC 3.1`
> Capture a terminal screenshot displaying your initial `df -h /` output, the execution of `apt autoremove`, `apt clean`, and `journalctl --vacuum-time=7d`, and your final `df -h /` output.

---

## Part 2: Customise GUI & CLI Using Command Line Techniques (`PC 2.4`, `3.2`)

System administrators routinely configure both the Command Line Interface (CLI) and Graphical User Interface (GUI) from the terminal rather than clicking through menus manually. Complete both sections below using terminal commands only.

### Step 2A: Customise the Bash Command Line Interface (`~/.bashrc`) (`PC 2.4`, `3.2`)

1. Create a backup copy of your default Bash configuration file before editing:
   ```bash
   cp ~/.bashrc ~/.bashrc.bak
   ```
2. Append a custom command alias (`sysinfo`) and a green/blue colourised prompt to your `~/.bashrc` file, then reload the shell configuration:
   ```bash
   echo "alias sysinfo='uname -sr && uptime -p && free -h'" >> ~/.bashrc
   echo 'export PS1="\[\e[1;32m\]\u@\h\[\e[0m\]:\[\e[1;34m\]\w\[\e[0m\]\$ "' >> ~/.bashrc
   source ~/.bashrc
   ```
3. Test your new alias by typing `sysinfo` in the terminal and pressing `Enter`.

### Step 2B: Customise the `Ubuntu` 26.04 GNOME Desktop via `gsettings` (`PC 3.2`)

Use the GNOME settings CLI utility (`gsettings`) to modify the desktop colour scheme, dock position, icon size, and top-bar clock directly from the terminal:

```bash
# Switch Ubuntu 26.04 desktop to Dark Mode
gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'

# Move the Ubuntu Dock to the bottom and set icon size to 36
gsettings set org.gnome.shell.extensions.dash-to-dock dock-position 'BOTTOM'
gsettings set org.gnome.shell.extensions.dash-to-dock dash-max-icon-size 36

# Display weekday and seconds on the top bar clock
gsettings set org.gnome.desktop.interface clock-show-weekday true
gsettings set org.gnome.desktop.interface clock-show-seconds true
```

> [!example] Portfolio Screenshot Evidence `PC 3.2`
> Capture a screenshot showing both your terminal window (with the custom prompt, `sysinfo` output, and `gsettings` commands) and the updated `Ubuntu` 26.04 desktop (Dark Mode enabled, Dock at bottom, weekday/seconds visible on top bar).

---

## Part 3: Final Portfolio Submission & Assessor Review (`PC 1.2`, `3.4`)

Tick each item below before submitting your completed lab portfolio for assessment:

- [ ] **`PC 3.1`:** Completed storage table and screenshot showing `df -h /` before and after running `apt autoremove`, `apt clean`, and `journalctl --vacuum-time=7d`.
- [ ] **`PC 3.2`:** Screenshot showing custom Bash prompt/alias (`~/.bashrc`) and GNOME desktop changes applied via `gsettings`.
- [ ] **Portfolio Upload (`PC 1.2`):** All screenshots and completed worksheet pushed to your **Git repository** and uploaded to **Google Classroom** (`bpkifzza`).
- [ ] **Seek Review (`PC 3.4`):** Call your assessor over to inspect your `Ubuntu` 26.04 desktop and terminal customisations, verify storage cleanup outputs, and confirm all actions are complete.

---

### Summary & Key Takeaways

* **OS Maintenance (`apt` & `journalctl` — `PC 3.1`):** Regularly clearing cached `.deb` archives (`apt clean`), unused dependencies (`apt autoremove`), and old system logs (`journalctl --vacuum-time`) keeps `Ubuntu` responsive and prevents storage bottlenecks.
* **Scriptable Configuration (`~/.bashrc` & `gsettings` — `PC 3.2`):** Modifying shell profiles and desktop settings via CLI commands allows administrators to automate and reproduce consistent environments faster than manual GUI changes.

---