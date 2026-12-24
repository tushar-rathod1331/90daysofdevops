
# Day 10: File Ownership Challenge (`chown` & `chgrp`)

## 1. Task: Understanding Ownership
* Run `ls -l` in your home directory.
* Identify the **owner** and **group** columns.
* Check who owns your files.

```text
Format: -rw-r--r-- 1 owner group size date filename
```

### Difference Between Owner and Group
* **Owner:** The one person or account that owns a file or folder (usually the one who created it). They can set rules for who can open, edit, or run it.
* **Group:** A team name for multiple users. Everyone in that group gets the same shared access to the file.

---

## 2. Task: Basic `chown` Operation
1. Create file `devops-file.txt`:
   ```bash
   touch devops-file.txt
   ```
2. Check current owner:
   ```bash
   ls -l devops-file.txt
   ```
3. Change owner to `tokyo` (create user if needed):
   ```bash
   sudo chown tokyo devops-file.txt
   ```
4. Change owner to `berlin`:
   ```bash
   sudo chown berlin devops-file.txt
   ```
5. Verify the changes:
   ```bash
   ls -l devops-file.txt
   ```
<img width="437" height="114" alt="Screenshot 2026-12-24 203440" src="https://github.com/user-attachments/assets/afa6ad6a-79e6-433e-9286-b8f043abbf47" />
<img width="412" height="29" alt="Screenshot 2026-12-24 204743" src="https://github.com/user-attachments/assets/0ecc32fa-2d84-4212-8806-2cbe7e7aaca7" />

---

## 3. Task: Basic `chgrp` Operation
1. Create file `team-notes.txt`:
   ```bash
   touch team-notes.txt
   ```
2. Check current group:
   ```bash
   ls -l team-notes.txt
   ```
3. Create group `heist-team`:
   ```bash
   sudo groupadd heist-team
   ```
4. Change file group to `heist-team`:
   ```bash
   sudo chgrp heist-team team-notes.txt
   ```
5. Verify the changes:
   ```bash
   ls -l team-notes.txt
   ```
   <img width="452" height="73" alt="Screenshot 2026-12-24 205520" src="https://github.com/user-attachments/assets/42762551-b2d8-43f6-9ccb-598f68ce383a" />


---

## 4. Task: Combined Owner & Group Change
Using `chown`, you can change both owner and group together in one command.

1. Create file `project-config.yaml`:
   ```bash
   touch project-config.yaml
   ```
2. Change owner to `professor` **and** group to `heist-team` (one command):
   ```bash
   sudo chown professor:heist-team project-config.yaml
   ```
3. Create directory `app-logs/`:
   ```bash
   mkdir app-logs
   ```
4. Change its owner to `berlin` and group to `heist-team`:
   ```bash
   sudo chown berlin:heist-team app-logs
   ```
<img width="559" height="122" alt="Screenshot 2026-12-24 210244" src="https://github.com/user-attachments/assets/eb91fd34-c342-4228-9dbf-151450bd7641" />

---

## 5. Task: Recursive Ownership
1. Create directory structure:
   ```bash
   mkdir -p heist-project/vault
   mkdir -p heist-project/plans
   touch heist-project/vault/gold.txt
   touch heist-project/plans/strategy.txt
   ```
2. Create group `planners`:
   ```bash
   sudo groupadd planners
   ```
3. Change ownership of the entire `heist-project/` directory recursively (`-R`):
   * Owner: `professor`
   * Group: `planners`
   ```bash
   sudo chown -R professor:planners heist-project/
   ```
4. Verify all files and subdirectories changed:
   ```bash
   ls -lR heist-project/
   ```

---

## 6. Task: Practice Challenge
1. Create users: `tokyo`, `berlin`, `nairobi` (if not already created):
   ```bash
   sudo useradd -m tokyo
   sudo useradd -m berlin
   sudo useradd -m nairobi
   ```
2. Create groups `vault-team` and `tech-team`:
   ```bash
   sudo groupadd vault-team
   sudo groupadd tech-team
   ```
3. Create directory `bank-heist/`:
   ```bash
   mkdir bank-heist
   ```
4. Create 3 files inside:
   ```bash
   touch bank-heist/access-code.txt
   touch bank-heist/blueprints.pdf
   touch bank-heist/escape-plan.txt
   ```
5. Set different ownership for each file:
   * `access-code.txt` → Owner: `tokyo`, Group: `vault-team`
   * `blueprints.pdf` → Owner: `berlin`, Group: `tech-team`
   * `escape-plan.txt` → Owner: `nairobi`, Group: `vault-team`
   ```bash
   sudo chown tokyo:vault-team bank-heist/access-code.txt
   sudo chown berlin:tech-team bank-heist/blueprints.pdf
   sudo chown nairobi:vault-team bank-heist/escape-plan.txt
   ```
<img width="534" height="271" alt="Screenshot 2026-12-24 211748" src="https://github.com/user-attachments/assets/a260f055-d74f-4477-bd46-7edc2c4a05c8" />
<img width="622" height="170" alt="Screenshot 2026-12-24 220451" src="https://github.com/user-attachments/assets/301fb1f7-9202-4d72-b200-69319ac6fd1d" />

