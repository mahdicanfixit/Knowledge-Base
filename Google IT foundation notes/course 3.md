# 🖥️ Course 3: Operating Systems & Power User Tools

> Managing Windows and Linux systems through graphical tools and the command line.

## ⌨️ Command-Line Navigation

| Task | Windows PowerShell | Linux Bash |
| --- | --- | --- |
| Show current directory | `Get-Location` or `pwd` | `pwd` |
| List files | `Get-ChildItem` or `dir` | `ls -la` |
| Change directory | `Set-Location path` or `cd path` | `cd path` |
| Create a directory | `mkdir name` | `mkdir name` |
| Copy a file | `Copy-Item source destination` | `cp source destination` |
| Move or rename | `Move-Item source destination` | `mv source destination` |
| Search text | `Select-String pattern file` | `grep "pattern" file` |

> [!WARNING]
> Delete commands can remove data immediately. Confirm the current directory and target path before using `Remove-Item`, `del`, or `rm`, especially with recursive or force options.

## 🔐 Users, Groups, and Permissions

| Concept | Windows | Linux |
| --- | --- | --- |
| Standard account | Regular user account | Regular user |
| Elevated access | Administrator privileges, often approved through UAC | Root privileges, commonly used temporarily with `sudo` |
| File access | NTFS permissions on files and folders | Read, write, and execute permissions for owner, group, and others |
| Ownership | User or group permissions | `chown` changes ownership; `chmod` changes permissions |

For example, `chmod 755 script.sh` gives the owner read, write, and execute permission; group members and others get read and execute permission. Use elevated access only when the task requires it.

## 📦 Software and Package Management

- **Windows:** Installers such as `.msi` or `.exe` are common; `winget` can install and update supported packages from the command line.
- **Debian-based Linux:** `apt` manages packages, for example `sudo apt update` to refresh package lists and `sudo apt install <package>` to install one.
- **Good practice:** Use trusted repositories, review what a command will change, and keep software patched.

## 📂 Filesystems, Processes, and Logs

- **Filesystems:** NTFS and FAT32 are common on Windows; ext4 and Btrfs are common on Linux. Filesystems organize data on storage devices.
- **Storage checks:** `df -h` shows available filesystem space; `du -sh <path>` summarizes space used by a directory.
- **Process monitoring:** Use Task Manager or Resource Monitor on Windows and `top` or `htop` on Linux to find CPU or memory pressure.
- **Logs:** Windows Event Viewer and Linux system logs help reconstruct what happened. Check the relevant time range and event details.

### 🛑 Stopping a Stuck Process

- On Linux, `kill <PID>` normally asks a process to stop. Use `kill -9 <PID>` only as a last resort because it forces termination and does not let the process clean up.
- On Windows, `taskkill /PID <PID>` requests termination; `/F` forces it. Confirm the process and impact before using force.

## 🌐 Remote Access and Virtualization

- **SSH:** Secure remote command-line access, often used to administer Linux servers.
- **RDP:** Remote desktop access, commonly used for Windows systems.
- **Virtual machines:** Run a guest operating system on a host using a hypervisor. A VM snapshot can help return to a prior state, but it is not a substitute for a separate backup.

### 🧪 Suggested Practice: Safe File and Process Checks

Use a disposable directory or test VM. Create a text file, search for a word in it, copy it, and remove only the copy. Then inspect a running process and its resource use. Record the commands and what each output tells you; do not use personal or production data.

## 💡 Mahdi's Hands-On Tips

- **Pipes (`|`):** My favorite way to work—taking the output of one command and shoving it into another (like `cat log.txt | grep "Error"`).
- **Snapshots:** A VM snapshot can help before a risky change, but it is not a backup. Keep important files backed up separately, and double-check paths before running destructive commands such as `sudo rm -rf`.
- **The "Man" Pages:** If you forget a flag in Linux, `man [command]` is your best friend.

## ✅ Key Takeaways

- Use the command and privilege level that match the task; avoid unnecessary elevated access.
- Check paths before changing or deleting files, and use forceful process termination only as a last resort.
- Logs, resource monitors, and careful notes help make troubleshooting repeatable.
