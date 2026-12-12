## Introduction
The Linux File System Hierarchy organizes all files and directories in a structured way. Every file and directory starts from the root directory (`/`).

---

## Core Directories

### 1. `/` — Root Directory
* It is the starting point of the Linux file system.
* All files and directories are located under `/`.
* **Command:**
  ```bash
  ls -l /
  ```
* **Example items:** `home`, `var`, `etc`, `tmp`
* **I would use this when:** I want to view the main structure of the Linux system.

### 2. `/home` — User Home Directory
* Stores personal files and folders of normal users.
* Each user has a separate home directory.
* **Command:**
  ```bash
  ls -l /home
  ```
* **Example items:** `ubuntu`, `user`
* **I would use this when:** I want to access or manage user files.

### 3. `/root` — Root User Directory
* It is the home directory of the root administrator.
* Stores files and settings belonging to the root user.
* **Command:**
  ```bash
  ls -l /root
  ```
* **Example items:** `.bashrc`, `.profile`
* **I would use this when:** I need to access root administrator files.

### 4. `/etc` — Configuration Directory
* Contains system-wide configuration files.
* Used to configure services, networking, and system settings.
* **Command:**
  ```bash
  ls -l /etc
  ```
* **Example items:** `hostname`, `hosts`, `ssh`
* **I would use this when:** I want to configure Linux service or system settings.

### 5. `/var/log` — Log Directory
* Stores system and application log files.
* Helps DevOps engineers troubleshoot errors and monitor services.
* **Command:**
  ```bash
  ls -l /var/log
  ```
* **Example items:** `syslog`, `auth.log`, `apt`
* **I would use this when:** I want to investigate errors or check application and system logs.

### 6. `/tmp` — Temporary Directory
* Stores temporary files created by applications and users.
* Files may be automatically deleted after some time or during reboot.
* **Command:**
  ```bash
  ls -l /tmp
  ```
* **Example items:** Temporary files and folders
* **I would use this when:** I want to create temporary files during testing or troubleshooting.

---

## Additional Directories

### 7. `/bin` — Essential Commands
* Contains essential command-line programs.
* Used for basic system operation.
* **Command:**
  ```bash
  ls -l /bin
  ```
* **I would use this when:** I want to run basic Linux commands.

### 8. `/usr/bin` — User Commands
* Contains many executable programs and user commands.
* Includes utilities and application commands.
* **Command:**
  ```bash
  ls -l /usr/bin
  ```
* **Example items:** `git`, `python3`, `vim`
* **I would use this when:** I want to execute installed applications and utilities.

### 9. `/opt` — Optional Applications
* Used for installing optional or third-party software.
* Applications may have their own directories inside `/opt`.
* **Command:**
  ```bash
  ls -l /opt
  ```
* **Example items:** Third-party application folders
* **I would use this when:** I want to install or manage additional software.

```markdown
# Linux Troubleshooting: Scenario-Based Practice

## Example Scenario: Check if Service is Running
**Question:** How do you check if the `nginx` service is running?

### Solution (Step by Step)
1. **Check service status:**
   ```bash
   systemctl status nginx
   ```
   * **Why this command?** To see whether the service is `active`, `failed`, or `stopped`.
2. **If the service is not found, list all services:**
   ```bash
   systemctl list-units --type=service
   ```
   * **Why this command?** To see what services exist on the system.
3. **Check if the service is enabled on boot:**
   ```bash
   systemctl is-enabled nginx
   ```

---

## Scenario 1: Service Not Starting
**Question:** A web application service called `myapp` failed to start after a server reboot. What command would you run to diagnose the issue?

### Solution
1. **First check if the service is running or failed:**
   ```bash
   sudo systemctl status myapp
   ```
2. **If the `myapp` service says `dead` (inactive), start the service:**
   ```bash
   sudo systemctl start myapp
   ```
3. **Check service logs and verify if it is enabled to start on boot:**
   ```bash
   sudo journalctl -u myapp
   sudo systemctl is-enabled myapp
   ```

---

## Scenario 2: High CPU Usage
**Question:** Your manager reports that the application server is slow. You SSH into the server. What command would you run to identify which process is using high CPU?

### Solution
1. **Use a command that shows live CPU usage:**
   ```bash
   top
   # or
   htop
   ```
2. **Show top 10 processes with high CPU usage:**
   ```bash
   ps aux --sort=-%cpu | head -n 10
   ```
3. **Kill the process:**
   ```bash
   kill <PID>
   # or force kill if unresponsive
   kill -9 <PID>
   ```

---

## Scenario 3: Finding Service Logs
**Question:** A developer asks: *"Where are the logs for the `docker` service?"* The service is managed by `systemd`. What command would you use?

### Solution
1. **Check service status first:**
   ```bash
   systemctl status docker
   ```
2. **View the last 50 lines of logs:**
   ```bash
   journalctl -u docker -n 50
   ```
3. **Follow logs in real-time:**
   ```bash
   journalctl -u docker -f
   ```

---

## Scenario 4: File Permission Issue
**Question:** A script at `/home/user/backup.sh` is not executing. When you run `./backup.sh`, you get `"Permission denied"`.

### Solution
1. **Check the current permissions:**
   ```bash
   ls -l /home/user/backup.sh
   ```
   * **Look for:** `-rw-r--r--` (notice there is no `x`, meaning it is not executable).
2. **Add execute permission:**
   ```bash
   chmod +x /home/user/backup.sh
   ```
3. **Verify it worked:**
   ```bash
   ls -l /home/user/backup.sh
   ```
   * **Look for:** `-rwxr-xr-x` (notice `x` is present, meaning it is now executable).
4. **Try running it:**
   ```bash
   ./backup.sh
   ```


