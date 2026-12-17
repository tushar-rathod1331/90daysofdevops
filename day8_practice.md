```markdown
# Day 8: Linux Users, Groups & Permissions Management

## Task 1: Create Users
Create three users with home directories and passwords:
* `tokyo`
* `berlin`
* `professor`

1. **Add users:**
   ```bash
   sudo useradd -m tokyo
   sudo useradd -m berlin
   sudo useradd -m professor
   ```
2. **Verify users in `/etc/passwd`:**
   ```bash
   cat /etc/passwd
   ```
3. **Verify home directories:**
   ```bash
   ls -ld /home/tokyo /home/berlin /home/professor
   ```

---

## Task 2: Create Groups
Create two groups:
* `developers`
* `admins`

```bash
sudo groupadd developers && sudo groupadd admins
```

---

## Task 3: Assign Users to Groups
* `tokyo` → `developers`
* `berlin` → `developers` + `admins` (both)
* `professor` → `admins`

```bash
# Assign tokyo to developers
sudo usermod -aG developers tokyo

# Assign berlin to both developers and admins
sudo usermod -aG developers,admins berlin

# Assign professor to admins
sudo usermod -aG admins professor
```

* **Show all groups added:**
  ```bash
  cat /etc/group
  ```

---

## Task 4: Shared Directory
1. Create directory: `/opt/dev-project`
2. Set group owner to `developers`
3. Set permission to `775` (`rwxrwxr-x`)
4. Test by creating files as `tokyo` and `berlin`

```bash
# Step 1: Create directory
sudo mkdir /opt/dev-project

# Step 2: Set group owner to developers
sudo chown ubuntu:developers /opt/dev-project

# Step 3: Set permission to 775
sudo chmod 775 /opt/dev-project

# Step 4: Create files as tokyo and berlin
sudo -u tokyo touch /opt/dev-project/tokyo.txt
sudo -u berlin touch /opt/dev-project/berlin.txt
```

---

## Task 5: Team Workspace
1. Create user `nairobi` with home directory
2. Create group `project-team`
3. Add `nairobi` and `tokyo` to `project-team`
4. Create `/opt/team-workspace` directory
5. Set group to `project-team` and permission to `775`
6. Test by creating a file as `nairobi`

### Solution
```bash
# 1. Create user nairobi with home directory
sudo useradd -m nairobi

# 2. Create group project-team
sudo groupadd project-team

# 3. Add nairobi and tokyo to project-team
sudo usermod -aG project-team tokyo
sudo usermod -aG project-team nairobi

# 4. Create /opt/team-workspace directory
sudo mkdir /opt/team-workspace

# 5. Set group to project-team and permission to 775
sudo chgrp project-team /opt/team-workspace
sudo chmod 775 /opt/team-workspace

# 6. Test by creating file as nairobi
sudo -u nairobi touch /opt/team-workspace/nairobi.txt
```

---

## Documentation

### Users & Groups Created
* **Users:** `tokyo`, `berlin`, `professor`, `nairobi`
* **Groups:** `developers`, `admins`, `project-team`

### Group Assignments
* **`developers`:** `tokyo`, `berlin`
* **`admins`:** `berlin`, `professor`
* **`project-team`:** `nairobi`, `tokyo`

### Directories Created (with Permissions)
1. **`/opt/dev-project`**
   * Permissions: `drwxrwxr-x` (`775`)
2. **`/opt/team-workspace`**
   * Permissions: `drwxrwxr-x` (`775`)

### Commands Used
1. `sudo useradd <username>`
2. `sudo groupadd <groupname>`
3. `sudo chown <user>:<group> <directory>`
4. `sudo usermod -aG <groupname> <username>`
5. `sudo chmod <permission> <directory>`
6. `sudo mkdir /opt/<directory>`
7. `sudo -u <username> touch /opt/<directory>/<file.txt>`

### What I Learned
1. Manage users and groups
2. Manage permissions
3. Manage directories and files
```
