## Video Guide
https://www.youtube.com/watch?v=u_NH83XWAAU

## Stock firmware
In case at any time you want to return to stock firmware (whether you have an issue with your device, or want to go back to stock for other reasons), you can do so from the following links:
- https://github.com/TheGammaSqueeze/Anbernic_RG557_Unbricker
- https://github.com/TheGammaSqueeze/Anbernic_RG477M_Unbricker
- https://github.com/TheGammaSqueeze/Anbernic_RG477V_Unbricker

## Prerequisites

> ⚠️ Windows Only: This guide only works on Windows.

You will need:
- 7-Zip installed: https://www.7-zip.org/
- A Windows PC and a USB-C cable
- The GammaOS release files for your device (download all parts from the relevant GitHub release page)
  - Example:
    - RG477V_GammaOS_Next_v1.2.1.7z.001
    - RG477V_GammaOS_Next_v1.2.1.7z.002
    - RG477V_GammaOS_Next_v1.2.1.7z.003
    - (and so on, download every part that exists for the release)
- The SP Flash Tool package included in the release folder:
  - SP_Flash_Tool_V6.2404_Win.zip
- The release password (you will be prompted during extraction)
  - Password is available on Patreon for early access
  - Password becomes public 60 days after the release

---

## Important Storage Disclaimer (Read This First)

> ⚠️ These devices may have two storage variants: 128GB and 256GB.
> You MUST follow the steps for your exact storage size.
> Selecting the wrong flash XML can brick the device.

Before doing anything in SP Flash Tool:
- Boot into stock Android (if possible)
- Go to Android Settings -> Storage
- Confirm whether your device is 128GB or 256GB
- Keep this noted, you will select the correct flash_128GB.xml or flash_256GB.xml later

---

## 1. Download and Extract the Release

1. Create a new folder on your PC for the release, then download all release parts into that single folder.
2. Extract using 7-Zip:
   - Right click the .7z.001 file only
   - Choose 7-Zip -> Extract to "RGxxx_GammaOS_Next_vX.Y.Z\"
   - Do not attempt to extract .002/.003 separately, 7-Zip will automatically use them
3. Enter the password when prompted (Patreon, or public after 60 days).

After extraction, you should see a folder structure similar to this (example):
- RG477V_GammaOS_Next_Full_v1.2.1/
- RG477V_GammaOS_Next_Lite_v1.2.1/
- SP_Flash_Tool_V6.2404_Win.zip

Example (for reference only):
- RG477V_GammaOS_Next_v1.2.1/
  - RG477V_GammaOS_Next_Full_v1.2.1/
  - RG477V_GammaOS_Next_Lite_v1.2.1/
  - SP_Flash_Tool_V6.2404_Win.zip

---

## 2. Extract SP Flash Tool and Install Drivers

1. Extract SP_Flash_Tool_V6.2404_Win.zip into a new folder (same method as above).
2. Open:
   - SP_Flash_Tool_V6.2404_Win/Driver/
3. Install the included MediaTek drivers (VCOM).
   - If Windows blocks driver install, you may need to reboot into driver signature enforcement disabled.
4. Once drivers are installed, launch:
   - SP_Flash_Tool_V6.2404_Win/SPFlashToolV6.exe

---

## 3. Load the Correct Flash XML (Full or Lite, 128GB or 256GB)

1. Decide which build you want:
   - Full build folder: RGxxx_GammaOS_Next_Full_vX.Y.Z/
   - Lite build folder: RGxxx_GammaOS_Next_Lite_vX.Y.Z/

2. In SP Flash Tool:
   - In the top left, under BROM Connection settings, tick:
     - Auto Reboot
<img width="370" height="330" alt="image" src="https://github.com/user-attachments/assets/d89d9b08-608f-4ab7-ad79-1991e942d297" />

3. Click Choose next to Download-XML, then browse to:
   - RGxxx_GammaOS_Next_Full_vX.Y.Z/download_agent/
     or
   - RGxxx_GammaOS_Next_Lite_vX.Y.Z/download_agent/

<img width="1105" height="719" alt="image" src="https://github.com/user-attachments/assets/149c7000-92e7-4108-b62b-5285b399a830" />
<img width="787" height="269" alt="image" src="https://github.com/user-attachments/assets/92d9ddef-ac7a-4c64-b913-0687f839355f" />



4. Select the correct XML based on your storage size:
   - flash_128GB.xml (for 128GB devices)
   - flash_256GB.xml (for 256GB devices)

<img width="1038" height="327" alt="image" src="https://github.com/user-attachments/assets/4117a070-8f42-4ae7-b178-8efd4fccfcd0" />

> If you are unsure about your storage size, stop here and confirm Android Settings -> Storage first.

---

## 4. Format UFS-LUA0 and UFS-LUA1 Only (Manual Format)

> Do not format anything except UFS-LUA0 and UFS-LUA1.

1. In SP Flash Tool, click the Format tab.
2. Choose Manual Format Flash.
3. You will perform two formats total (LUA0 then LUA1), using these exact values:

Manual Format Values (for both 128GB and 256GB):
- Begin Address: 0x0
- Length (hex): 0x400000

Format 1: UFS-LUA0
1. Select Region: UFS-LUA0
2. Enter Begin Address: 0x0
3. Enter Length: 0x400000
4. Click Start
5. Connect the device via USB, and ensure it is shut down (powered off).
6. SP Flash Tool should detect the device and perform the format.
7. Wait for the success confirmation (green tick).

Format 2: UFS-LUA1
1. Without disconnecting the device, change Region to: UFS-LUA1
2. Enter Begin Address: 0x0
3. Enter Length: 0x400000
4. Click Start
5. It should pick up the device immediately and format LUA1.
6. Wait for the success confirmation (green tick).

That is all that is needed for format.
- Do not format UFS-LUA2
- Do not format any other region

<img width="1123" height="730" alt="image" src="https://github.com/user-attachments/assets/663b2c51-4f8c-4eb2-b54d-879afa2cb8a2" />

## NOTE: At any point does the SP Flash tool stop responding, follow the FAQ and retry the same step again: https://github.com/TheGammaSqueeze/GammaOSNext/wiki/GammaOS-Installation-Guide-for-Anbernic-RG557,-RG477M,-and-RG477V-(SP-Flash-Tool,-Full-and-Lite-Builds)#faq

---

## 5. Flash GammaOS (Download Tab)

1. Click the Download tab.
2. Ensure all partitions are ticked.

3. Confirm the super image is set correctly:
   - If "super" is not ticked, tick it.
   - If the file path for "super" is blank, double click the blank file path field and select:
     - For Full:
       - RGxxx_GammaOS_Next_Full_vX.Y.Z/super_full.img
     - For Lite:
       - RGxxx_GammaOS_Next_Lite_vX.Y.Z/super_lite.img

<img width="1117" height="1020" alt="image" src="https://github.com/user-attachments/assets/692d089e-22ed-4586-930d-8373ac892d75" />
<img width="797" height="485" alt="image" src="https://github.com/user-attachments/assets/d1cbb6a5-60ca-4a1e-9840-30c6a13c4d45" />


4. Click the Download button.
5. If prompted or it shows Waiting for device:
   - Connect the USB cable to the powered off device
   - SP Flash Tool should detect and begin flashing

Flashing time:
- This can take up to 10 minutes depending on your USB port and PC.

When complete:
- You will see a green confirmation tick icon.

## NOTE: At any point does the SP Flash tool stop responding, follow the FAQ and retry the same step again: https://github.com/TheGammaSqueeze/GammaOSNext/wiki/GammaOS-Installation-Guide-for-Anbernic-RG557,-RG477M,-and-RG477V-(SP-Flash-Tool,-Full-and-Lite-Builds)#faq

---

## 6. Re-Flash Preloaders (Advanced Mode -> Write Memory)

Now you must write the preloaders again using Write Memory.

1. Enable Advanced Mode:
   - Press Ctrl + Alt + V in SP Flash Tool

2. Open Write Memory:
   - Window (top menu) -> Write Memory

<img width="547" height="275" alt="image" src="https://github.com/user-attachments/assets/ec340b1b-3f40-4a20-ba1d-3eb4cd530458" />


3. Write preloader_b.bin to UFS-LUA1:
   - Tick Auto Reboot (if present in this window)
   - Select UFS Area: UFS-LUA1
   - Begin Address: 0x0
   - Choose file:
     - RGxxx_GammaOS_Next_(Full or Lite)_vX.Y.Z/preloader_b.bin
   - Click Write Memory
   - Wait for success confirmation (green tick)

4. Write preloader_a.bin to UFS-LUA0:
   - Select UFS Area: UFS-LUA0
   - Begin Address: 0x0
   - Choose file:
     - RGxxx_GammaOS_Next_(Full or Lite)_vX.Y.Z/preloader_a.bin
   - Click Write Memory
   - Wait for success confirmation (green tick)
<img width="1190" height="470" alt="image" src="https://github.com/user-attachments/assets/56306a0a-46f5-4fd5-8fba-6ec8489bf361" />

## NOTE: At any point does the SP Flash tool stop responding, follow the FAQ and retry the same step again: https://github.com/TheGammaSqueeze/GammaOSNext/wiki/GammaOS-Installation-Guide-for-Anbernic-RG557,-RG477M,-and-RG477V-(SP-Flash-Tool,-Full-and-Lite-Builds)#faq

---

## 7. Final Boot

- The install is now complete.
- The device will reboot and boot into GammaOS.
- First boot may take longer than normal.
- Android will complete initial setup.

---

## UPDATE 24/12/2025
**If you are experiencing random crashes, please install the updated thermal_safety_protection.zip Magisk module below. Copy the file to your internal storage on your device, then open the Magisk app (cancel any prompts about updating/additional setup). Open the Modules tab, and choose the Install from storage option. Select the thermal_safety_protection.zip file, and reboot the device.**

[thermal_safety_protection.zip](https://github.com/user-attachments/files/24333466/thermal_safety_protection.zip)

## UPDATE 05/01/2026
**This is an updated version of the thermal safety protection module that replaces the previous one. It is EXPERIMENTAL, and should increase the thresholds for thermal throttling again, but tries to stop any forced reboots from occurring due to high temperatures. Please let me know if you have any crashes or reboots with this module**
[thermal_safety_protection2.zip](https://github.com/user-attachments/files/24425081/thermal_safety_protection2.zip)

## FAQ

Q) Why is this process so complicated?
A) Anbernic shipped these devices without unlockable bootloaders. GammaOS installation uses two bypasses:
- One to flash the system images using SP Flash Tool
- One to enable running code that would normally be blocked by the locked bootloader

Q) My device is not responding when I press Download, Write Memory, or Start format. SP Flash Tool says Waiting for device.
A) Use this recovery sequence:
1. Disconnect USB.
2. Click the Stop button in SP Flash Tool.
3. Hold Power + Volume Down for at least 60 seconds.
4. Keep holding Power + Volume Down and connect the USB cable.
5. In SP Flash Tool, press the relevant action again (Start, Download, or Write Memory).
6. If it still does not detect:
   - While USB is connected, hold Power + Volume Down again and do not let go until flashing starts
   - Detection can take 30 seconds or more, be patient

Q) Do I need to format UFS-LUA2?
A) No. For GammaOS install in this guide, you only format:
- UFS-LUA0 (0x0 length 0x400000)
- UFS-LUA1 (0x0 length 0x400000)

---

### Quick Reference

| Step | Action |
|:---:|:--|
| 1 | Download all .7z parts into one folder. Extract using 7-Zip by extracting the .001 file only (password required). |
| 2 | Extract SP Flash Tool ZIP. Install MediaTek drivers from SP_Flash_Tool_V6.2404_Win/Driver/. |
| 3 | Validate storage size in Android Settings -> Storage (128GB or 256GB). |
| 4 | SP Flash Tool -> tick Auto Reboot -> Choose Download-XML -> select flash_128GB.xml or flash_256GB.xml from the chosen Full/Lite download_agent folder. |
| 5 | Format tab -> Manual Format Flash -> format UFS-LUA0 then UFS-LUA1 only (begin 0x0, length 0x400000). |
| 6 | Download tab -> ensure partitions are ticked -> set super_full.img or super_lite.img if needed -> click Download. |
| 7 | Advanced Mode (Ctrl+Alt+V) -> Window -> Write Memory -> write preloader_b.bin to UFS-LUA1 @ 0x0, then preloader_a.bin to UFS-LUA0 @ 0x0. |
| 8 | Reboot completes -> boot into GammaOS. |
