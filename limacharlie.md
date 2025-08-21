
# Installation Guide

## Step 1: Windows 10 Setup in Virtual Machine
**Requirement:** Install **Windows 10** in a Virtual Machine (VM).

**Tools (choose one):**
1. **VirtualBox (Free, Open-Source)**
   - [Download VirtualBox](https://www.virtualbox.org/wiki/Downloads)
2. **VMware Workstation Player (Free for personal use)**
   - [Download VMware Workstation Player](https://www.vmware.com/products/workstation-player.html)
3. **Hyper-V (Built into Windows Pro/Enterprise)**
   - [Hyper-V Setup Guide](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/)

**Windows 10 ISO:**
- [Download Windows 10](https://www.microsoft.com/software-download/windows10)

---

## Step 2: Create Account in LimaCharlie
**Requirement:** Create a free account on [LimaCharlie](https://limacharlie.io/) – a modern Security Operations Platform.

**Steps:**
1. Go to [https://limacharlie.io/](https://limacharlie.io/)
2. Click on **Sign Up**.
3. Enter your **email address** and create an account.
4. Verify your email (confirmation link).
5. Log in to the LimaCharlie Console.

**Reference Links:**
- [LimaCharlie Homepage](https://limacharlie.io/)
- [LimaCharlie Documentation](https://docs.limacharlie.io/)

---

## Step 3: Generate Installation Key & Deploy Windows Agent
**Requirement:** Connect our Windows 10 VM to LimaCharlie by generating an installation key and installing the agent.

**Steps:**
1. In the LimaCharlie Console, go to **Installation Keys** → **Create New Key** → Copy the generated key.
2. Log in to the **Windows 10 VM** and save the key in Notepad.
3. In LimaCharlie, go to **Sensors** → **Create New Sensor** → Select **Windows**.
4. Download the **Windows agent installer (.exe/.msi)** inside the VM.
5. Open **PowerShell as Administrator** → Navigate to the folder with the installer:
   ```powershell
   cd "C:\Users\<username>\Downloads"
   ```
   Run the installer with the key:
   ```powershell
   .\hcp.exe -i <YOUR_SENSOR_KEY>
   ```
6. Verify in the LimaCharlie Console → **Sensors** that the new Windows 10 sensor appears.

**Reference Links:**
- [Windows Sensor Install Docs](https://docs.limacharlie.io/docs/sensors/windows)
- [Sensor Overview](https://docs.limacharlie.io/docs/sensors/overview)

---

## Step 4: Verify Sensor in LimaCharlie Dashboard
**Requirement:** Ensure the Windows 10 VM sensor is properly registered and sending telemetry to LimaCharlie.

**Steps:**
1. Go to the **LimaCharlie Console**.
2. Navigate to the **Sensors** section.
3. Locate the sensor list.
4. Confirm your **Windows 10 VM system name** appears and status is **Online**.

**Reference Links:**
- [Sensor Management in LimaCharlie](https://docs.limacharlie.io/docs/sensors/overview)
