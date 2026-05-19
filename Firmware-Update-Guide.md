# Firmware Update Guide

This guide explains how to update the firmware on your **Engage Pro Elite** using the WiFi Portal.

A demonstration of upgrading firmware can be seen here -> [Firmware Upgrade](https://youtu.be/eQHuoc8gr5o?t=157)
---

## ⚠️ Before You Begin

Please read this carefully:

- Ensure the device has a **stable power connection**
- Do NOT power off during the update
- Only use official firmware from this Engage repository

👉 [Download Firmware](https://github.com/EngageCosplay/Engage-Pro-Elite-Firmware/blob/main/Engage_PRO_ELITE_2_2_7.ino.bin)

---

## 📥 Step 1 – Download Firmware

1. Go to the firmware releases page
2. Download the latest `.bin` file

Example: engage_pro_elite_v2.2.4.bin


---

## 📡 Step 2 – Enter WiFi Portal Mode

1. Power off the device  
2. Hold **Button 8**  
3. Power on while holding Button 8  
4. Release once the device starts  

---

## 📶 Connect to the Device

1. On your phone or computer, open WiFi settings
2. The device will now create its own WiFi network. Something similar to this.
<img width="300" height="350" alt="IMG_1235" src="https://github.com/user-attachments/assets/8e910dba-a5d4-4e08-9bb0-faa0f0357fa9" />

3. Enter password: engage1234

---

## 🌐 Open the Portal

Once connected, open a browser and go to: http://192.168.4.1

<img width="390" height="822" alt="image" src="https://github.com/user-attachments/assets/fe12f94d-ed65-4938-8fa9-9081d0715c3b" />


⚠️ If your device warns about no internet connection, stay connected.

---

## ⬆️ Step 5 – Upload Firmware

1. Navigate to **Firmware Update**

<img width="888" height="823" alt="Screenshot 2026-04-20 121430" src="https://github.com/user-attachments/assets/9617d853-2eb1-4547-9683-97230cc0f917" />

2. Select the `.bin` file
3. Start the upload

<img width="845" height="634" alt="Screenshot 2026-04-20 134415" src="https://github.com/user-attachments/assets/42708405-fb43-4235-85fd-b1c9abd39a0b" />

---

## ⏳ Step 6 – Installation

- The file will upload to the device
- Firmware will install automatically
- The device will reboot when complete

<img width="855" height="307" alt="Screenshot 2026-04-20 134428" src="https://github.com/user-attachments/assets/98a445b7-242b-4597-abdc-e385d7bc6fb6" />


⚠️ Do NOT disconnect power during this process

---

## ✅ Step 7 – Confirm Update

After reboot:

- Login to Portal to confirm Firmware version

<img width="608" height="276" alt="image" src="https://github.com/user-attachments/assets/e1bba0bd-3a0e-4bab-aeed-f5c09776d291" />

- Device should start normally
- Test button inputs
- Confirm audio playback works as expected



---

## ❌ Common Issues

### Portal Not Loading
- Not connected to device WiFi
- Mobile data interfering
- Incorrect IP address

---

### Upload Fails
- File corrupted or incomplete
- Retry upload
- Reboot device and try again

---

### Device Not Responding After Update
- Power cycle the device
- Retry the update process

---

## 🔁 Recovery Tip

If something goes wrong:

- Re-enter WiFi Portal Mode (Button 8 at boot)
- Downgrade back to previous version.  Option is available on the Firmware Update page on the portal.

<img width="894" height="386" alt="Screenshot 2026-04-20 134527" src="https://github.com/user-attachments/assets/c022cf66-8cb3-499f-a95c-f8ecc00589e4" />

---

## ⚠️ Important Notes

- Only install firmware intended for Engage Pro Elite
- Do not interrupt the update process
- Always use official firmware releases

---

## 🛠 Need Help?

👉 [[WiFi Portal Mode]]
👉 [[Troubleshooting Guide]]  
👉 [[How to Report an Issue]]