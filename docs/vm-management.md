## VM Management
### Script Usage
The `run-vm.sh` script manages installing and running the virtual machine. The first time it is run, it will download an Ubuntu server ISO, create a new virtual storage file, and mount the ISO to initialize the Ubuntu install process. Follow the instructions to setup the VM. Once this initial setup process is complete, shutdown the VM and restart it using the typical startup procedure as outlined below.

> [!TIP]
> The setup process will go much faster if the mac is connected to ethernet during the initial startup, since this aligns with the default networking config. If not there will be long delays in bootup as linux waits for non-existant networking hardware to become available.

Script usage:
* Passing `-h`, `--help`, or no CLI args displays a help message and avoids running any other actions.
* The `--status` flag reports whether a VM is currently running.
* The `--term` flag starts the VM inside the current terminal session. This is useful for modifying networking configs in the VM, which would otherwise cause SSH sessions to disconnect.
* The `--startd` flag starts the VM in a separate process which gets disconnected from the current terminal session (daemon mode). The only way to interact with the VM in this case is to SSH in.
* The `--stopd` flag attempts to stop a running daemonized VM and automatically commits overlay changes to the base image.
* The `--restartd` flag runs the actions from `--stopd` and `--startd` in sequence.
* The `--wifi` flag configures the VM with internet access by sharing the Mac's wifi. This should only be used by macbook users as it is a bit flakey and requires port forwarding for ingoing network traffic.
* The `--fkilld` flag kills any detected VM processes. Only use this in the case of serious issues.
* The `--clean` flag cleans up any abandoned overlays by commiting them to the base storage.
* The `--overlay commit|reuse|discard` option answers the "uncommitted overlay from a previous session" question in advance (with `--startd`, `--restartd` or `--term`). Without a terminal (ssh commands, orchestrator) the script stops with an error instead of asking, so pass it there.
* In daemon and launchd mode the VM's serial console is a socket, `/tmp/qemu-serial.sock`. Connect with `sudo socat -,raw,echo=0 UNIX-CONNECT:/tmp/qemu-serial.sock` (exit with Ctrl-C) to log in and fix networking without SSH, like `--term` but while the VM keeps running in the background. orchestrator's VM panel has a button for it.
* The `--backup` flag makes a copy of the current base disk file which can be restored later if necessary.
* The `--restore` flag restores a backup disk file.

Additionally, the script has internal variables that may need to be changed depending on the setup:
* `ISO_URL` : The URL for the target latest Ubuntu ISO
* `BASE_DISK_FILE` : The base-layer storage disk file name
* `OVERLAY_DISK_FILE` : The overlay storage disk file name
* `DISK_SIZE` : Maximum size of the virtual storage disk
* `CPUS` : Number of cores to allocate to the VM (always leave at least one core to be dedicated to MacOS)
* `RAM` : How much memory to allocate to the VM
* `ETH_IFACE` : Interface name of the target ethernet port to be used by the VM
* `MAC_BRIDGE`, `MAC_HOST`, `MAC_WIFI` : MAC addresses of the VM's bridged Ethernet, host-only and (with `--wifi`) shared Wi-Fi adapters. The defaults are the same for every VM, so give each VM its own in its `machine.conf` when two could share a network
* `USB_WHITELIST` : Add vendor ID and product ID of (non-storage) USB devices that should be passed to the VM. Only devices plugged in when the VM starts are passed. A device unplugged while the VM runs comes back to it when plugged in again; when two or more devices share an ID (e.g. two CANables), each is tied to its USB port, so plug it back into the same port.

The `CPUS`, `RAM`, `ETH_IFACE`, `MAC_BRIDGE`, `MAC_HOST`, `MAC_WIFI`, `USB_WHITELIST` and `LAUNCHD_OVERLAY` variables may be specified in an external `machine.conf` file (same directory as the script). This file is automatically loaded, if present, and any values specified are used to override the defaults.

> [!TIP]
> Run `system_profiler SPUSBHostDataType` to see all connected USB devices and their vendor/product ids

> [!TIP]
> You may need to start the VM once using attached-terminal mode while logged into the Mac's GUI to spawn an "allow full disk access" popup so that USB devices can be used.

> [!IMPORTANT]
> To maximize power-fault safety, the script sets up the VM so that the base filesystem is read-only when running and any changes made to the VM are written to a separate, "overlay" file. The script then automatically handles commiting changes made in the overlay to the base filesystem every time the VM is shut down. To ensure no changes are lost, always shut down the VM using the script, and not from inside the VM!

**Summary (typical usage):**
* One-time setup
    ```bash
    ./run-vm.sh
    ```
* VM Startup
    ```bash
    ./run-vm.sh --startd
    ```
* VM Shutdown
    ```bash
    ./run-vm.sh --stopd
    ```

### Script files and tests
`run-vm.sh` holds the configuration, the options and what each one does; the functions it uses are in `lib/`, which must stay next to it:

| File | What it holds |
|---|---|
| `lib/common.sh` | Running commands as root, who owns the disk files, whether the VM is running |
| `lib/overlay.sh` | The base disk and its overlay: creating, reusing, committing (one commit at a time), backup and restore |
| `lib/saved.sh` | Saved sessions: saving, pruning, recovering and deleting them, and keeping them intact when another overlay is committed |
| `lib/qemu.sh` | QEMU's arguments: the machine, the installer ISO, USB devices and networking |
| `lib/modes.sh` | Running the VM (terminal, daemon, launchd) and stopping it (power button, force kill) |

`./tests/test-disks.sh` checks the disk handling (commits, saved sessions, recovery, the commit lock) on small made-up disk images in a temporary folder. It never starts a VM or touches the real disks, so it is safe to run while the VM is up. Run it after changing anything in `lib/overlay.sh` or `lib/saved.sh`.

### Script Autostart
* Use the `autostart.sh` script to initalize the VM to be run on system startup by creating a LaunchDaemon:
    ```bash
    sudo ./autostart.sh --install
    ```
* To disable autostart (unload the LaunchDaemon):
    ```bash
    sudo ./autostart.sh --uninstall
    ```

### Power cuts and saved sessions
Changes made in the VM live in its overlay until it's committed into the base disk, which happens when the VM
shuts down cleanly (`--stopd`, or `sudo poweroff` inside it). A power cut or e-stop leaves the overlay behind
uncommitted, possibly with logs worth keeping. Nothing is thrown away:
* Started from Orca or with `--startd`, you choose: **reuse** it (boots that session again, like a computer
  after a power cut), commit it, or discard it.
* At boot with autostart (`--launchd`), it's kept as `ubuntu-aarch64-overlay.saved-<when it was last
  written>.qcow2` and the VM boots the base disk (`LAUNCHD_OVERLAY=reuse` in `machine.conf` boots straight
  back into it instead). The newest `SAVED_OVERLAYS_KEPT` (5) are kept, and commits keep them readable.

To get at a saved session (Orca: the mac's VM → Saved sessions → Recover):
```bash
./run-vm.sh --list-saved
./run-vm.sh --recover ubuntu-aarch64-overlay.saved-20261126-231450.qcow2
./run-vm.sh --startd --overlay reuse      # boots that session: copy what you need
./run-vm.sh --stopd                       # a recovered session isn't committed on stop
./run-vm.sh --clean                       # only if this session should become the base disk
```
Then start with `--overlay discard` to go back to the base disk, and `--forget <file>` a saved session you no
longer need.

### Upgrading Ubuntu releases
The disk files are named without a release number (`ubuntu-aarch64-base.qcow2`), since the release can change inside the VM. Disks from older versions of this script (`ubuntu24-aarch64-*.qcow2`) are renamed automatically the next time the script runs with the VM stopped. Pulling this repo doesn't change which Ubuntu release an existing VM runs.

There are two ways to move a VM to a new release:

**In-place upgrade (keeps the existing VM and its configuration)**
1. Back up the base disk: `./run-vm.sh --stopd && ./run-vm.sh --backup`
2. Disable autostart if installed, so a host reboot mid-upgrade doesn't discard the overlay: `sudo ./autostart.sh --uninstall`
3. Start the VM attached to the terminal (the upgrade restarts SSH and networking): `./run-vm.sh --term`
4. Uninstall ROS and colcon packages since these are tied to specific Ubuntu version:
    ```bash
    sudo rm -rf /opt/ros/<DISTRO>
    sudo apt remove ros-*
    sudo apt remove *colcon*
    sudo apt autoremove
    ```
5. Inside the VM, fully update, then upgrade:
    ```bash
    sudo apt update && sudo apt full-upgrade
    sudo reboot
    sudo do-release-upgrade
    ```
    Keep your existing versions of config files when prompted, then re-enable any third-party apt sources the upgrade disabled.
6. Shut down via the script so the overlay is committed, then re-enable autostart. If anything goes wrong, `./run-vm.sh --restore` restores the backup.

**Fresh install (clean VM on the release in `ISO_URL`)**
1. Shut the VM down with `./run-vm.sh --stopd` and disable autostart.
2. Move the existing disk files and ISO out of the repo directory (keep them until the new VM works):
    ```bash
    mkdir -p ~/old-vm && mv ubuntu*-aarch64-*.qcow2 ubuntu-*.iso ~/old-vm/
    ```
3. Run `./run-vm.sh` to install, then follow [VM Bringup](vm-bringup.md) and re-enable autostart.

### Helpful QEMU commands if things are broken:
* Check overlay integrity:
    ```bash
    qemu-img check ubuntu-aarch64-overlay.qcow2
    ```
* Manually commit VM overlay:
    ```bash
    qemu-img commit ubuntu-aarch64-overlay.qcow2
    rm -f ubuntu-aarch64-overlay.qcow2
    ```

### Shrinking VM disk usage:
* Inside the VM, run the following command:
    ```bash
    sudo dd if=/dev/zero of=/var/tmp/zero_file bs=1M status=progress; sudo rm -f /var/tmp/zero_file; sync
    ```
    This is expected to end with "No space left on device". Don't write the file to `/tmp`: on Ubuntu 26.04 it is a RAM-backed tmpfs, so the zeros never reach the disk (and `dd` fails with "Disk quota exceeded").
* Then after shutting down the VM, run the following commands (clean and backup as needed):
    ```bash
    qemu-img convert -O qcow2 ubuntu-aarch64-base.qcow2 compact.qcow2
    mv compact.qcow2 ubuntu-aarch64-base.qcow2
    ```
