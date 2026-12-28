
# Day 11: Review & Revision

## 1. Mindset & Plan
* **Task:** Revisit your Day 1 learning plan — are your goals still right? Any tweaks?
* **Reflection:** No tweaks; sticking with the same plan.

---

## 2. Process & Service
* **Task:** Rerun 2 commands from Day 04/05 (e.g., `ps`, `systemctl status`, `journalctl -u <service>`); jot down what you observed today.

* **`ps aux`:** The `ps` (process status) command displays information about currently running processes in Linux, including their ID (`PID`), CPU, and memory usage.
  ```bash
  ps aux
  ```
* **`systemctl status`:** Running `systemctl status` without any service name shows the overall health state of the entire `systemd` system, along with a hierarchical tree (`cgroup`) of all currently active services and user sessions.
  ```bash
  systemctl status
  ```
* **`journalctl -u <service>`:** Shows logs about the specified service.
  ```bash
  journalctl -u <service>
  ```

---

## 3. File Skills
* **Task:** Practice 3 quick operations from Day 6–10 (e.g., `echo >>`, `chmod`, `chown`, `ls -l`, `cp`, `mkdir`).

* **`echo >>`:** Using `echo "text" >> filename` appends (adds) text to the end of an existing file without deleting its current content (and creates the file if it doesn't already exist).
  ```bash
  echo "text" >> filename
  ```
```
