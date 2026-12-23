
# Day 9: File Permissions & File Operations Challenge

## 1. Task: Create Files
1. Create an empty file `devops.txt` using `touch`:
   ```bash
   touch devops.txt
   ```
2. Create `notes.txt` with some content using `cat` or `echo`:
   ```bash
   echo "Linux DevOps practice notes" > notes.txt
   ```
3. Create `script.sh` using `vim` with content `echo "Hello DevOps"`:
   ```bash
   vim script.sh
   ```
   Inside `script.sh`:
   ```bash
   echo "Hello DevOps"
   ```

* **Verify permissions with `ls -l`:**
  ```bash
  ls -l
  ```
  * `devops.txt` : `-rw-rw-r--`
  * `notes.txt`  : `-rw-rw-r--`
  * `script.sh`  : `-rw-rw-r--`

* <img width="419" height="305" alt="Screenshot 2026-12-20 195051" src="https://github.com/user-attachments/assets/765ab0bd-76e5-4c01-b2f0-7f330eb4f185" />


---

## 2. Task: Read Files
1. Read `notes.txt` using `cat`:
   ```bash
   cat notes.txt
   ```
2. View `script.sh` in `vim` read-only mode:
   ```bash
   vim -R script.sh
   ```
3. Display the first 5 lines of `/etc/passwd` using `head`:
   ```bash
   head -n 5 /etc/passwd
   ```
4. Display the last 5 lines of `/etc/passwd` using `tail`:
   ```bash
   tail -n 5 /etc/passwd
   ```
   <img width="595" height="318" alt="Screenshot 2026-12-20 195609" src="https://github.com/user-attachments/assets/f240b7f7-ae67-41b5-922f-f0e7cee8bb8e" />


---

## 3. Task: Understand Permissions
* **Format:** `rwxrwxrwx` (`owner` - `group` - `other`)
* **Values:** `r` = read (`4`), `w` = write (`2`), `x` = execute (`1`)

* **Check your files:**
  ```bash
  ls -l devops.txt notes.txt script.sh
  ```

### Who can Read / Write / Execute?
1. **`devops.txt`:**
   * Owner: Read and write
   * Group: Read and write
   * Other user: Only read
2. **`notes.txt`:**
   * Owner: Read and write
   * Group: Read and write
   * Other user: Only read
3. **`script.sh`:**
   * Owner: Only read and write
   * Group: Only read and write
   * Other user: Only read

---

## 4. Task: Modify Permissions
1. **Make `script.sh` executable and run it with `./script.sh`:**
   ```bash
   chmod u+x script.sh
   ./script.sh
   ```
2. **Set `devops.txt` to read-only (remove write for all):**
   ```bash
   chmod 555 devops.txt
   ```
3. **Set `notes.txt` to `640` (owner: `rw`, group: `r`, other: none):**
   ```bash
   chmod 640 notes.txt
   ```
4. **Create directory `project1` with permission `755`:**
   ```bash
   mkdir project1
   chmod 755 project1
   ```
   <img width="402" height="181" alt="Screenshot 2026-12-23 211558" src="https://github.com/user-attachments/assets/298deb67-6b1c-48c0-9d4f-03ed59e84956" />


---

## 5. Task: Test Permissions
1. **Try writing to a read-only file — what happens?**
   * A read-only file can only be read; you cannot write to or execute it.
2. **Try executing a file without execute permission:**
   * It gives a `Permission denied` error.

---

## Documentation

### Files Created
1. `devops.txt`
2. `notes.txt`
3. `script.sh`

### Permission Changes
* **Before:**
  1. `devops.txt` : `-rw-rw-r--`
  2. `notes.txt`  : `-rw-rw-r--`
  3. `script.sh`  : `-rw-rw-r--`

* **After:**
  1. `devops.txt` : `-r-xr-xr-x`
  2. `notes.txt`  : `-rw-r-----`
  3. `script.sh`  : `-rwxrw-r--`

### Commands Used
* `touch` — For creating a file
* `vim` — Write into a file
* `chmod` — Modify file permissions
* `chmod +x` — Add execute permission for all users
* `chmod u+x` — Add execute permission for owner only
* `ls -l` — Show file permissions and details
```
````[cite: 23, 24, 25, 26]
