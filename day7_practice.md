```markdown<img width="839" height="378" alt="Screenshot 2026-12-15 212133" src="https://github.com/user-attachments/assets/27c71e8e-69e9-44fe-b0ff-4f613047a8fe" />


## Part 1: Launch Cloud Instance & SSH Access

* **Step 1:** Create a cloud instance.
* **Step 2:** Connect to SSH in Command Prompt.

### Required Commands to Connect SSH in Windows Command Prompt
```cmd
icacls "rathodra-key.pem" /reset
icacls "rathodra-key.pem" /grant:r "%USERNAME%":R
icacls "rathodra-key.pem" /inheritance:r
```
<img width="839" height="378" alt="Screenshot 2026-12-15 212133" src="https://github.com/user-attachments/assets/2816c0d2-32e3-4c14-98a5-31235e20a897" />

---

## Part 2: Install Nginx

* **Step 1:** Install Nginx
  ```bash
  sudo apt-get install nginx
  ```
* **Step 2:** Check Nginx service status
  ```bash
  sudo systemctl status nginx
  ```
<img width="839" height="378" alt="Screenshot 2026-12-15 212133" src="https://github.com/user-attachments/assets/12a426f4-9520-4d26-808c-ef97f60f6346" />
<img width="922" height="377" alt="Screenshot 2026-12-15 213247" src="https://github.com/user-attachments/assets/dbc7d2b1-0dfb-4257-aa09-a8fc0f4aa1d9" />

---

## Part 3: Security Group Configuration

* **Test Web Access:** Open a browser and visit:
  ```text
  http://<your-instance-ip>
  ```
* You should see the **Nginx welcome page**.
* 
```
