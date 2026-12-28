
# Day 12: Linux Volume Management (LVM)

## 1. Task: Check Current Storage
```bash
lsblk
pvs
vgs
lvs
df -h
```
<img width="689" height="342" alt="Screenshot 2026-12-28 195805" src="https://github.com/user-attachments/assets/91a7466b-4c72-4061-9b83-3616709723e9" />

---

## 2. Task: Create Physical Volume (PV)
```bash
pvcreate /dev/nvme3n1
```
<img width="569" height="221" alt="Screenshot 2026-12-28 200830" src="https://github.com/user-attachments/assets/9c5790e5-c8d3-4e2d-899b-2d9e440eb930" />

---

## 3. Task: Create Volume Group (VG)
```bash
vgcreate devops_vg /dev/nvme3n1
```
<img width="441" height="23" alt="Screenshot 2026-12-28 201116" src="https://github.com/user-attachments/assets/9fcb57ad-cb79-4200-afbc-132d412924bd" />

---

## 4. Task: Create Logical Volume (LV)
```bash
lvcreate -L 500M -n app-data devops_vg
```
<img width="677" height="83" alt="Screenshot 2026-12-28 201430" src="https://github.com/user-attachments/assets/17110abe-7673-4db8-85a8-fd62fa8e33cb" />

---

## 5. Task: Format and Mount
```bash
mkfs.ext4 /dev/devops_vg/app-data
mkdir -p /mnt/app-data
mount /dev/devops_vg/app-data /mnt/app-data
df -h /mnt/app-data
```
<img width="520" height="259" alt="Screenshot 2026-12-28 201907" src="https://github.com/user-attachments/assets/058718e0-a003-4966-a8b0-fb79341c00da" />
---

## 6. Task: Extend the Volume
```bash
lvextend -L +200M /dev/devops_vg/app-data
resize2fs /dev/devops_vg/app-data
df -h /mnt/app-data
```
<img width="797" height="69" alt="Screenshot 2026-12-28 202704" src="https://github.com/user-attachments/assets/f0717e21-801b-4072-bfea-3acc86e2ed11" />

<img width="509" height="45" alt="Screenshot 2026-12-28 202844" src="https://github.com/user-attachments/assets/b698b7ef-251d-4bad-b362-f055aae57e3d" />

# LVM: Logical, Group & Physical Volumes & AWS EBS on EC2

## 1. Volume: Logical, Groups & Physical (LVM)

1. **Create Physical Volumes (PV):**
   ```bash
   pvcreate /dev/data /dev/data
   ```
   *(Note: Use the actual distinct disk device paths, e.g., `/dev/data1 /dev/data2`.)*

2. **Create Volume Group (VG):**
   ```bash
   vgcreate tushar_vg /dev/data /dev/data
   ```

3. **Create Logical Volume (LV):**
   ```bash
   lvcreate -L 10G -n tushar_lv tushar_vg
   ```

### Mount the Logical Volume
1. **Create mount directory:**
   ```bash
   mkdir /mnt/tushar_lv_mount
   ```
2. **Format the logical volume:**
   ```bash
   mkfs.ext4 /dev/tushar_vg/tushar_lv
   ```
3. **Mount the logical volume:**
   ```bash
   mount /dev/tushar_vg/tushar_lv /mnt/tushar_lv_mount
   ```

---

## 2. Managing AWS EBS on EC2 Instance

1. **Create mount directory:**
   ```bash
   mkdir /mnt/tushar_disk_mount
   ```
2. **Format the disk:**
   ```bash
   mkfs -t ext4 /dev/data
   ```
3. **Mount the disk:**
   ```bash
   mount /dev/data /mnt/tushar_disk_mount
   ```

---

## 3. Dynamic Storage Management (LVM)

```text
[   Logical Volume (LV)   ]
[   Volume Group (VG)     ]  <-- 22G Total
[ PV1: 10G ]   [ PV2: 12G ]  <-- Physical Volumes
```

### Extend Logical Volume in LVM
```bash
lvextend -L +5G /dev/tushar_vg/tushar_lv
```
```
