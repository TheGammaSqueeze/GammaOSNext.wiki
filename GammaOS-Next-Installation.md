## Anbernic RG556 / RG-CUBE / RG406H / RG406V / RG476H / RG Slide
<details>
<summary>Installation Video Guide</summary>

- [GammaOS Next on Anbernic RG406V: Installation Guide](https://www.youtube.com/watch?v=t1NIcY_LKMg)
 by [eightiesjapan](https://www.youtube.com/@eightiesjapan)
- [GammaOS Next is here for the Anbernic RG556, RG406H, RG406V and RG Cube!](https://www.youtube.com/watch?v=X3bgZf3mhzU) by [Joey's Retro Handhelds](https://www.youtube.com/@JoeysRetroHandhelds)
- [GammaOS Next - Installation Guide for Anbernic T820 Devices](https://www.youtube.com/watch?v=4Ry6ly0BOs4)

</details>

<details>
<summary>Prerequisites (Windows Only)</summary>

> **Note:** Unlocking the bootloader will factory-reset (wipe) your device.  
> **Note:** Installing GammaOS will wipe your device if your bootloader is already unlocked.  
> **Note:** If you are already running GammaOS Next and previously followed this guide, your bootloader is already unlocked and your USB drivers are installed. In that case, you can skip **Step 1** and **Step 2** and go straight to **Step 3** and the upgrade section.

1. **Patreon Password**  
   - If you’re a Patreon supporter, obtain the GammaOS Next password from the Patreon post itself (https://www.patreon.com/GammaOS). The release is locked behind that password until it goes public in 60 days.

2. **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You’ll need it to combine and extract the `.7z.001/.002/.003` files.

3. **UnisocTools**  
   - Download the UnisocTools.7z flashing toolkit from the release page (https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-T820).  
   - Extract the UnisocTools folder from the archive; you’ll find subfolders for drivers, bootloader unlock, and the flashing utility (`ResearchDownload.exe`).

4. **Install Latest, 2005, 2008 and 2010 Microsoft Visual C++ Redistributable version**
   - https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version
   - Install both x86 and x64.

</details>

<details>
<summary>Step 1: Install USB Drivers</summary>

> If you are already on GammaOS Next and have flashed your device previously using this guide, your drivers should already be installed. You can skip this step.

1. Open the UnisocTools folder and navigate to the **UnisocDrivers** subfolder.  
2. Run the driver installer (e.g., `DPInst64.exe` or whichever installer is provided) to install UniSoc/Spreadtrum USB drivers.  
   - On Windows 11, the Windows 10 driver package works fine.  
   - After installation, you should see UniSoc-related drivers listed in Device Manager once a device is connected in bootloader mode.

</details>

<details>
<summary>Step 2: Unlock the Bootloader</summary>

> If you are already on GammaOS Next, your bootloader is already unlocked. You can skip this step and go straight to **Step 3** and then the upgrade section.

1. Power off your Anbernic device completely, ensure there is no USB cable connected.  
2. In the extracted UnisocTools/UnlockBootloader folder, open the **UnlockBootloader.bat** script.  
3. **Hold down the Back button** on the device (for RG556/RG-CUBE/RG406V/RG406H, the Back button is in the same location regardless of model, on the RG Slide, this is the button on the RIGHT side of the screen).  
4. While still holding Back, connect the USB cable to your PC.  
5. The Unlock Bootloader tool will send the necessary commands; the device screen will show text indicating the bootloader is being unlocked. You can now let go of the Back button.  
6. Wait until you see a confirmation message on the device (e.g., “INFO: LOCK FLAG IS: UNLOCK!!!”). Now disconnect the USB cable and ensure the device is powered off.

</details>

<details>
<summary>Step 3: Prepare the Firmware Archive</summary>

1. Download the GammaOS Next split archive files (e.g.:  
   - `RG_406H_GammaOS_Next_Full_v1.7z.001`  
   - `RG_406H_GammaOS_Next_Full_v1.7z.002`  
   - `RG_406H_GammaOS_Next_Full_v1.7z.003`  
   ) from the GitHub release.  
2. Right-click on the `.7z.001` file and choose “7-Zip → Extract Here”. Enter the Patreon password when prompted.  
3. 7-Zip will automatically combine and extract all parts, producing a `.pac` file.

</details>

<details>
<summary>Step 4 (Fresh Install from Stock only): Flash the Firmware</summary>

Use this method if you are coming from stock firmware or any non-GammaOS ROM. This will fully wipe the device.

1. In the UnisocTools/SPRD_Download_Tool folder, locate and run `ResearchDownload.exe` (or the equivalent “SPD Flash Tool”).  
2. In the Flash Tool window, click **Load Packet** (or the folder icon).  
3. Browse to the folder you just extracted and select the `.pac` file for your device model (e.g., `RG_406H_GammaOS_Next_Full_v1.pac`).  
4. The tool will parse the file and display information like device name (e.g., “RG406H”) and firmware version. Confirm it matches.  
5. Ensure your device is still powered off (after bootloader unlock, it should remain off).  
6. Click the **Play/Start** button in `ResearchDownload.exe`.  
7. **Hold down the Back button** on the device, and while holding it, connect the USB cable to your PC. The flash tool will detect the device in “Download” mode.  
8. The flashing process will begin—this takes around 5 minutes. You’ll see a progress bar; do not disconnect or power on during this step.  
9. Once flashing completes, the tool will show a “Passed” or “OK” or “Reset” status. The device will automatically reboot and perform an internal format (factory reset). Disconnect your USB cable after this point.  
10. Let the device finish formatting and then reboot. It will boot into GammaOS Next on its first launch, which can take up to 2–3 minutes as it initializes.

</details>

<details>
<summary>Step 4 (Upgrading an existing GammaOS Install only): Updating an Existing GammaOS Next Installation</summary>

Use this method if you already have GammaOS Next installed and want to update to a newer GammaOS Next version while keeping your data where possible.

> **Important:**  
> - Only update **Lite → Lite** and **Full → Full**.  
> - Do not switch variant (e.g., Lite → Full or Full → Lite) using this update method. For that, perform a full flash as described in **Step 4 (Fresh Install from Stock only)**.

1. Prepare the new GammaOS Next version as in **Step 3: Prepare the Firmware Archive** and extract the `.pac` file for your device. Make sure you pick the same variant you are currently running (Lite or Full).  
2. Open `ResearchDownload.exe` from the `UnisocTools/SPRD_Download_Tool` folder.  
3. Click **Load Packet** and select the new `.pac` file for your device model and variant. Confirm that the device name and version look correct.  
4. Instead of pressing the **Play/Start** button, click the **Settings** icon (two cogwheels) at the top of the Research Download window.  
5. In the **Download settings** popup, on the **Main Page** tab:  
   - Uncheck **Select All Files**.  
6. In the file list, ensure that **only** the following FileIDs are checked:  
   - `FDL1`  
   - `FDL2`  
   - `Super`  
   All other entries should be unchecked.  
7. Click **OK** to return to the main Research Download window.  
8. Make sure your device is powered off.  
9. Click the **Play/Start** button in `ResearchDownload.exe`.  
10. **Hold down the Back button** on the device, and while holding it, connect the USB cable to your PC. The tool will detect the device in “Download” mode and begin flashing.  
11. Wait for the process to complete. This update is usually quicker than a full flash, but do not disconnect the device until you see a “Passed”, “OK”, or “Reset” status.  
12. The device will reboot into the updated GammaOS Next build. First boot after an update can still take a couple of minutes while Android optimizes apps.  
13. While in the Android system, to make the new quick settings tiles appear, pull down the full quick settings/notification drawer from the top, press the Pencil icon, and press the Reset option.

If the device behaves unexpectedly after an update (e.g., repeated crashes or boot loops), you can fall back to the full-flash method in **Step 4 (Fresh Install from Stock only)** to perform a clean install.

</details>

<details>
<summary>Step 5: Initial Setup</summary>

1. **First Boot** takes a bit longer—be patient while Android sets up file systems and initial configurations.  
2. If you installed the **Full (with Google Services)** build, follow the on-screen prompts to sign into your Google account or skip it.  
3. After Google setup (or skipping), GammaOS Next will run a brief configuration phase, installing key apps (RetroArch, Flycast, Daijisho, etc.).  
4. Once that completes, you’ll land on the GammaOS Next home screen. Congratulations—your device is now running the new firmware!

</details>

<details>
<summary>Troubleshooting Tips</summary>

- If the flash tool fails to detect your device, verify:  
  - USB drivers were installed correctly.  
  - The Back button is held down firmly during connection.  
  - USB cable and port are functional.  
- If the device doesn’t boot into GammaOS Next after flashing:  
  - Double-check that you used the correct `.pac` for your model (e.g., RG406H vs. RG406V).  
  - Ensure the device filesystem was formatted (it may reboot and re-format automatically).  
  - Try unlocking the bootloader again and re-flash.  
- For any errors or unexpected behavior, post details (error messages, device model) on the GammaOS Next GitHub Issues page.

You’re all set—enjoy exploring GammaOS Next on your Anbernic T820 device! If you encounter any issues or have feedback, let me know on Discord or GitHub.

</details>

<details>
<summary>Stock Firmware (Optional)</summary>

Video guide, including FIXING OTA: https://youtu.be/AqGeh6AWo3s?t=482

Flashed using the same instructions as GammaOS Next (use SPD Factory tool instead):

- RG 556: https://drive.google.com/file/d/1hYuUPBTHAghZXXVt5urnAhJP-_vofg3K/view?usp=sharing
- RG Cube: https://drive.google.com/file/d/1DBl9ZwvyqUdjMmetA2ekYWKS1uUcmI0b/view?usp=sharing
- RG 406v: https://drive.google.com/file/d/10ivdlP5CsVInWOa66RpjjCxLI38Lo1-2/view?usp=sharing
- RG 406h: https://drive.google.com/file/d/1UVdcEFBBagm4Dmj28w8tyiQuGFyVhXAk/view?usp=sharing
- RG Slide: https://drive.google.com/file/d/1cyom-UX0uiVYRq8MovFcDb8nRYm_68nb/view?usp=sharing
- RG 476H: https://drive.google.com/file/d/1IKqne9SkjVwHpeS-LMyrDfELTW7vb4N_/view?usp=sharing

To fix OTAs after flashing stock again:  
- https://github.com/TheGammaSqueeze/Bootloader_Unlock_Anbernic_T820/commit/e5f7dfc160c819460d095a83baec8bf81689af1b

SPO Factory tool: https://spdflashtool.com/factory-tool/spd-factory-tool-r27-24-2301

</details>

<details>
<summary>Linux Install</summary>

A big thank you to beebono for working this out: https://github.com/beebono/GammaOS-Linux-Tools
Currently untested by me, but others have reported success.

</details>


## KTPocket KT-R1

<details>
<summary>Installation Video Guide</summary>

- _No video guide available at this time._
</details>

<details>
<summary>Prerequisites</summary>

- **Grab your release**
   - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-KTR1

- **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You’ll need it to combine and extract the `.7z.001/.002/.003` files.
   - Extract the release, open the 7z.001 file and extract all files into a folder. Enter a password when prompted.

- **ADB & Fastboot tools**  
  - Install ADB/Fastboot on your PC:
    - **Windows:** use the Universal ADB Driver installer in `MTK_USB_DRIVER/ADB-and-Fastboot++_v1.1.1.msi`.  
    - **macOS:**  
      ```bash
      brew update
      brew install android-platform-tools
      ```  
    - **Linux:** distro-specific; e.g. Arch via `android-sdk-platform-tools` from AUR or Garuda with  
      ```bash
      sudo pacman -Syu android-sdk-platform-tools
      ```

- **USB drivers (Windows only)**  
  1. Install Mediatek drivers: run `Mediatek_Driver_Auto-Installer_5.1632.00.exe` from the `MTK_USB_DRIVER` folder. 
  2. Install UniSoc drivers: run `DPInst64.exe` from the `MTK_USB_DRIVER/UnisocDrivers/Win*` folder. 

- **On the KT-R1 itself**  
  - Enable **USB debugging** and **OEM unlocking** in Developer Options (Settings → About → tap Build Number seven times → back to Settings → Developer options).
</details>

<details>
<summary>Step 1: Unlock the Bootloader</summary>

1. Connect your KT-R1 via USB.  
2. In a terminal, run:
   ```bash
   adb reboot bootloader
   fastboot flashing unlock
   ```  
3. When prompted on the device, press **Volume Up** within 3 seconds to confirm.  
4. Wait for the unlock to complete (you’ll see confirmation in the terminal).
</details>

<details>
<summary>Step 2: Flash the Firmware</summary>

1. Close any other ADB/fastboot windows.  
2. Open a terminal (or double-click the `.bat`) in the extracted GammaOS folder.  
3. Run the Flash script:
   - **Windows:** double-click `FlashPartitions.bat`  
   - **macOS/Linux:**  
     ```bash
     sh FlashPartitions.sh
     ```  
   (this can take up to 10 minutes)  
4. Next, factory-reset user data (SKIP THIS IF YOU ARE UPGRADING FROM GAMMAOS V1.5.1):
   - **Windows:** double-click `EraseUserData.bat`  
   - **macOS/Linux:**  
     ```bash
     sh EraseUserData.sh
     ```  
5. When it finishes, press the **Power** button once to reboot.
</details>


<details>
<summary>Troubleshooting Tips</summary>

- **Flashing fails to start/detect**  
  - Re-install USB drivers and confirm `fastboot devices` shows your KT-R1.  
- **Device gets stuck in bootloader**  
  - Re-run unlock (Step 2) and then flash again (Step 4).  
- **Other errors**  
  - Provide full logs on the GitHub Issues page or in the KTPocket Discord.
</details>

<details>
<summary>Stock Firmware (Optional)</summary>

1. Download the stock KT-R1 firmware ZIP:  
   https://drive.google.com/file/d/1SD--Ns0wbqkyk8FqrhD4hCi8Jgj3Sspy/view?usp=sharing  
2. Extract it and install Mediatek drivers as above.  
3. Run **SPFlashToolV6.exe** from the `SP_Flash_Tool_V6` folder.  
4. Under **Download-XML**, point to:  
   `G98_230726/download_agent/flash.xml`  
5. Set “Download” and ensure **Auto Reboot** is ticked.  
6. Click **Download**, then plug in your KT-R1 while holding **Power**.  
7. When complete, it will reboot into stock OS.
</details>


## ZPG A1 Unicorn

<details>
<summary>Installation Video Guide</summary>

- _No video guide available at this time._
</details>

<details>
<summary>Prerequisites</summary>

- **Grab your release**
   - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-ZPGA1UNICORN

- **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You’ll need it to combine and extract the `.7z.001/.002/.003` files.
   - Extract the release, open the 7z.001 file and extract all files into a folder. Enter a password when prompted.

- **ADB & Fastboot tools**  
  - Install ADB/Fastboot on your PC:
    - **Windows:** use the Universal ADB Driver installer in `MTK_USB_DRIVER/ADB-and-Fastboot++_v1.1.1.msi`.  
    - **macOS:**  
      ```bash
      brew update
      brew install android-platform-tools
      ```  
    - **Linux:** distro-specific; e.g. Arch via `android-sdk-platform-tools` from AUR or Garuda with  
      ```bash
      sudo pacman -Syu android-sdk-platform-tools
      ```

- **USB drivers (Windows only)**  
  1. Install Mediatek drivers: run `Mediatek_Driver_Auto-Installer_5.1632.00.exe` from the `MTK_USB_DRIVER` folder. 
  2. Install UniSoc drivers: run `DPInst64.exe` from the `MTK_USB_DRIVER/UnisocDrivers/Win*` folder. 

- **On the ZPG A1 Unicorn itself**  
  - Enable **USB debugging** and **OEM unlocking** in Developer Options (Settings → About → tap Build Number seven times → back to Settings → Developer options).
</details>

<details>
<summary>Step 1: Unlock the Bootloader</summary>

1. Connect your KT-R1 via USB.  
2. In a terminal, run:
   ```bash
   adb reboot bootloader
   fastboot flashing unlock
   ```  
3. When prompted on the device, press **Volume Up** within 3 seconds to confirm.  
4. Wait for the unlock to complete (you’ll see confirmation in the terminal).
</details>

<details>
<summary>Step 2: Flash the Firmware</summary>

1. Close any other ADB/fastboot windows.  
2. Open a terminal (or double-click the `.bat`) in the extracted GammaOS folder.  
3. Run the Flash script:
   - **Windows:** double-click `FlashPartitions.bat`  
   - **macOS/Linux:**  
     ```bash
     sh FlashPartitions.sh
     ```  
   (this can take up to 10 minutes)  
4. Next, factory-reset user data:
   - **Windows:** double-click `EraseUserData.bat`  
   - **macOS/Linux:**  
     ```bash
     sh EraseUserData.sh
     ```  
5. When it finishes, press the **Power** button once to reboot.
</details>


<details>
<summary>Troubleshooting Tips</summary>

- **Flashing fails to start/detect**  
  - Re-install USB drivers and confirm `fastboot devices` shows your ZPG A1 Unicorn.  
- **Device gets stuck in bootloader**  
  - Re-run unlock (Step 2) and then flash again (Step 4).  
- **Other errors**  
  - Provide full logs on the GitHub Issues page or in the KTPocket Discord.
</details>

<details>
<summary>Stock Firmware (Optional)</summary>

1. Download the stock ZPG A1 Unicorn firmware files:  
   https://drive.google.com/drive/folders/1gVfCqoLNVQFKZEB29yDjyjpdMLcndN5C
2. Extract it and install Mediatek drivers as above.  
3. Run **SPFlashToolV6.exe** from the `SP_Flash_Tool_V6` folder.  
4. Under **Download-XML**, point to:  
   `H46-V2.0-XY6789ZA.12848.T0.66.V2.9-userdebug-2024.07.11-14.46(test7/download_agent/flash.xml`  
5. Set “Download” and ensure **Auto Reboot** is ticked.  
6. Click **Download**, then plug in your ZPG A1 Unicorn while holding **Power**.  
7. When complete, it will reboot into stock OS.
</details>

## GameMT E6 Max

<details>
<summary>Installation Video Guide</summary>

- _No video guide available at this time._
</details>

<details>
<summary>Prerequisites (Windows Only)</summary>

- **Grab your release**  
  - Download the GammaOS Next archive for E6 Max from the GitHub release page.

- **7-Zip (or similar)**  
  - Install 7-Zip (or another archive tool) to extract the split `.7z.001/.002/...` files.
  - Extract the contents into a single folder.

- **Tools Folder**  
  - In the extracted archive, open the **tools** folder and install **every** application it contains (PhoenixSuit, USB drivers, ADB-Fastboot, etc.).  
  - 👉 Installing these in advance is crucial before any flashing or unlocking steps.
</details>

<details>
<summary>Step 1: Enable Developer Options & USB Debugging</summary>

1. On the E6 Max, go to **Settings → About phone** → tap **Build Number** seven times to unlock Developer Options.  
2. Back in **Settings → Developer options**, enable **USB debugging** and **OEM unlocking**.
</details>

<details>
<summary>Step 2: Unlock the Bootloader</summary>

> **Warning:** If you skip this step, flashing will brick your device.

1. Connect the E6 Max to your PC via USB.  
2. Open a command prompt in your ADB/Fastboot folder and run:
   ```bash
   adb reboot bootloader
   fastboot oem unlock
   fastboot reboot
   ```
3. Once it reboots back into stock Android, proceed to the next step.
</details>

<details>
<summary>Step 3: Flash GammaOS Next with PhoenixSuit</summary>

1. Launch **PhoenixSuit** (installed from the tools folder).  
2. Click the **Firmware** tab.  
3. Browse and select the **GammaOS Next `.img`** file for E6 Max.  
4. Ensure **“Wipe data”** (or similar) is **checked**.  
5. Press **Upgrade**.  
6. The device will reboot and PhoenixSuit will flash GammaOS Next automatically.

**NOTE: If you flashed the Full version of GammaOS Next, there is a bug in Google Services that will disable the wifi on first setup. Do not connect to wifi on first setup to avoid this issue. I still recommend using the Lite version for this device. **

</details>

<details>
<summary>Troubleshooting & Unbricking</summary>

- **Bootloader must be unlocked first** or the E6 Max will not accept the flash and will brick.  
- **To unbrick**, download the factory firmware from:  
  https://github.com/TheGammaSqueeze/GammaOSNext/releases/download/v.1.0.0-GAMEMTE6MAX/a527_android13_pro2_card0_secure_E6_V2.1P.img 
  then flash it the same way (use PhoenixSuit → Firmware → select stock `.img` → Upgrade).  
- All other flashing steps mirror the GammaOS Next instructions above.
- If truly bricked, hold down the power button to power down the device. Load up PhoenixSuit with the stock image, then while holding both volume buttons down on the device, plug in the USB. Once USB is plugged in, immediately keep tapping the power button with the volume buttons held down. Flashing process will begin. 
</details>

## Retroid Pocket 4 Pro

<details>
<summary>Installation Video Guide</summary>

- _No video guide available at this time._
</details>

<details>
<summary>Prerequisites</summary>

- **Grab your release**
   - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-RETROIDPOCKET4PRO

- **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You’ll need it to combine and extract the `.7z.001/.002/.003` files.
   - Extract the release, open the 7z.001 file and extract all files into a folder. Enter a password when prompted.

- **ADB & Fastboot tools**  
  - Install ADB/Fastboot on your PC:
    - **Windows:** use the Universal ADB Driver installer in `MTK_USB_DRIVER/ADB-and-Fastboot++_v1.1.1.msi`.  

- **USB drivers (Windows only)**  
  1. Install Mediatek drivers: run `Mediatek_Driver_Auto-Installer_5.1632.00.exe` from the `MTK_USB_DRIVER` folder. 
  2. Install UniSoc drivers: run `DPInst64.exe` from the `MTK_USB_DRIVER/UnisocDrivers/Win*` folder. 

- **On the Retroid Pocket 4 Pro**  
  - Enable **USB debugging** and **OEM unlocking** in Developer Options (Settings → About → tap Build Number seven times → back to Settings → Developer options).
</details>

<details>
<summary>Step 1: Unlock the Bootloader</summary>

1. Connect your Retroid Pocket 4 Pro via USB.  
2. In a terminal, run:
   ```bash
   adb reboot bootloader
   fastboot flashing unlock
   ```  
3. When prompted on the device, press **Volume Up** within 3 seconds to confirm.  
4. Wait for the unlock to complete (you’ll see confirmation in the terminal).
</details>

<details>
<summary>Step 2: Flash the Firmware</summary>

1. Close any other ADB/fastboot windows.  
2. Open a terminal (or double-click the `.bat`) in the extracted GammaOS folder.  
3. Run the Flash script:
   - **Windows:** double-click `FlashPartitions.bat`  
   (this can take up to 10 minutes)  
4. Next, factory-reset user data:
   - **Windows:** double-click `EraseUserData.bat`  

5. When it finishes, press the **Power** button once to reboot.
</details>


<details>
<summary>Troubleshooting Tips</summary>

- **Flashing fails to start/detect**  
  - Re-install USB drivers and confirm `fastboot devices` shows your RP4 Pro.  
- **Device gets stuck in bootloader**  
  - Re-run unlock (Step 2) and then flash again (Step 4).  
- **Other errors**  
  - Provide full logs on the GitHub Issues page.
</details>

<details>
<summary>Stock Firmware (Optional)</summary>
Grab it from here and follow the instructions: https://drive.google.com/drive/folders/1a3IEytHEBHXsptg0ZW3Ry6A2YOisiAke
</details>

## AYANEO Pocket Micro

<details>
<summary>Installation Video Guide</summary>

- _No video guide available at this time._
</details>

<details>
<summary>Prerequisites</summary>

- **Grab your release**
   - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-AYANEOPOCKETMICRO

- **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You’ll need it to combine and extract the `.7z.001/.002/.003` files.
   - Extract the release, open the 7z.001 file and extract all files into a folder. Enter a password when prompted.

- **ADB & Fastboot tools**  
  - Install ADB/Fastboot on your PC:
    - **Windows:** use the Universal ADB Driver installer in `MTK_USB_DRIVER/ADB-and-Fastboot++_v1.1.1.msi`.  

- **USB drivers (Windows only)**  
  1. Install Mediatek drivers: run `Mediatek_Driver_Auto-Installer_5.1632.00.exe` from the `MTK_USB_DRIVER` folder. 
  2. Install UniSoc drivers: run `DPInst64.exe` from the `MTK_USB_DRIVER/UnisocDrivers/Win*` folder. 

- **On the AYANEO Pocket Micro**  
  - Enable **USB debugging** and **OEM unlocking** in Developer Options (Settings → About → tap Build Number seven times → back to Settings → Developer options).
</details>

<details>
<summary>Step 1: Unlock the Bootloader</summary>

1. Connect your AYANEO Pocket Micro via USB.  
2. In a terminal, run:
   ```bash
   adb reboot bootloader
   fastboot flashing unlock
   ```  
3. When prompted on the device, press **Volume Up** within 3 seconds to confirm.  
4. Wait for the unlock to complete (you’ll see confirmation in the terminal).
</details>

<details>
<summary>Step 2: Flash the Firmware</summary>

1. Close any other ADB/fastboot windows.  
2. Open a terminal (or double-click the `.bat`) in the extracted GammaOS folder.  
3. Run the Flash script:
   - **Windows:** double-click `FlashPartitions.bat`  
   (this can take up to 10 minutes)  
4. Next, factory-reset user data:
   - **Windows:** double-click `EraseUserData.bat`  

5. When it finishes, press the **Power** button once to reboot.
</details>


<details>
<summary>Troubleshooting Tips</summary>

- **Flashing fails to start/detect**  
  - Re-install USB drivers and confirm `fastboot devices` shows your device.  
- **Device gets stuck in bootloader**  
  - Re-run unlock (Step 2) and then flash again (Step 4).  
- **Other errors**  
  - Provide full logs on the GitHub Issues page.
</details>

<details>
<summary>Stock Firmware (Optional)</summary>
Grab it from here and follow the instructions: https://drive.google.com/file/d/1KPpVTWkue0KbxrzvCuRpUPOFeTn5LWHI/view
</details>

## Retroid Pocket Classic

> ### ⚠️ Hardware Compatibility Notice ⚠️
>
> **Retroid silently revised the Pocket Classic hardware in March 2026.** Units manufactured **after March 2026** are **no longer compatible** with GammaOS Next and will **boot loop on the Retroid logo** if flashed.
>
> - Units manufactured **before March 2026**: fully compatible, flash as normal.
> - Units manufactured **March 2026 and later**: **do not flash this release** - your device will boot loop and require reflashing stock firmware to recover.
>
> Check the sticker on the box or the back of the device for the manufacturing date before proceeding.

<details>
<summary>Installation Video Guide</summary>

- [GammaOS Next: Retroid Pocket Classic Install Guide ](https://www.youtube.com/watch?v=iD6kY9TB-7U)
- Special thanks to https://www.youtube.com/@TeamRetrogue for the guide!
</details>

<details>
<summary>Prerequisites</summary>

- **Grab your release**
   - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.0.0-RETROIDPOCKETCLASSIC

- **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You’ll need it to combine and extract the `.7z.001/.002/.003` files.
   - Extract the release, open the 7z.001 file and extract all files into a folder. Enter a password when prompted.

- **ADB & Fastboot tools**  
  - Install ADB/Fastboot on your PC:
    - **Windows:** use the Universal ADB Driver installer from here: https://github.com/K3V1991/ADB-and-FastbootPlusPlus/releases.  
    - **Windows:** Also install this USB driver https://developer.android.com/studio/run/win-usb

- **On the Retroid Pocket Classic**  
  - Enable **USB debugging** and **OEM unlocking** in Developer Options (Settings → About → tap Build Number seven times → back to Settings → Developer options).
</details>

<details>
<summary>Step 1: Flash the Firmware</summary>

1. Open a terminal (or double-click the `.bat`) in the extracted GammaOS folder.  
2. Run the Flash script:
   - **Windows:** double-click `FlashPartitions.bat`  
   (this can take up to 10 minutes)  
3. Next, factory-reset user data:
   - **Windows:** double-click `EraseUserData.bat`  

4. When it finishes, press the **Power** button once to reboot.
</details>


<details>
<summary>Troubleshooting Tips</summary>

- **Flashing fails to start/detect**  
  - Re-install USB drivers and confirm `fastboot devices` shows your device.
- **Other errors**  
  - Provide full logs on the GitHub Issues page.
</details>

<details>
<summary>Stock Firmware (Optional)</summary>
Grab it from here and follow the instructions: https://drive.google.com/drive/folders/1e5wLbHlx5L4WwkDnL-xESMOWZ1RtOwXC
</details>

## Retroid Pocket Duo Lite

> ### Private beta
>
> GammaOS Next 1.5.0 for the Duo Lite is in a **private beta**. The packages are handed out to beta testers by the GammaOS team and are not on the public releases page yet. This is the first GammaOS release for the device, so there is no upgrade path from an older GammaOS: every install is a clean install and the flash script erases the device at the end.

> **Read this first.** Installing wipes everything on the device: apps, saves, photos, files. Back up anything you want to keep. Keep the device charged above 50 percent and do not unplug it while a script is running. The whole install is done from your computer with one script and takes about fifteen minutes. No bootloader unlock is needed on this device.

<details>
<summary>Prerequisites</summary>

- **Grab your release**
   - The beta ships the Lite edition only: `RPDuoLite_GammaOSNext_Lite_v1.5.0_beta`, GammaOS Next without Google apps or the Play Store. Install apps from APK files or an app store of your choice.

- **7-Zip**
   - Install 7-Zip (or another archive tool) to extract `RPDuoLite_GammaOSNext_Lite_v1.5.0_beta.7z`: right-click the file, 7-Zip, Extract Here. You get a folder with `FlashPartitions.bat` / `FlashPartitions.sh`, `EraseUserData.bat` / `EraseUserData.sh` and a `flash` folder with the partition images. Keep the folder structure as it is; the scripts look for the images in the `flash` folder next to them.

- **ADB & Fastboot tools**
  - **Windows:** install ADB & Fastboot++ from https://github.com/K3V1991/ADB-and-FastbootPlusPlus/releases/download/v1.1.1/ADB-and-Fastboot++_v1.1.1.msi (it also installs the USB driver the scripts need).
  - **macOS:** `brew install android-platform-tools`
  - **Linux:** your distribution's android platform tools package.

- **On the Retroid Pocket Duo Lite**
  - Enable **USB debugging** in Developer Options (Settings → About device → tap Build number seven times → back to Settings → System → Developer options). Connect the device, tick **Always allow** on the USB debugging prompt and tap Allow.
  - **No bootloader unlock is needed** on this device. Skip any unlock steps you know from other GammaOS installs; the scripts flash everything from fastbootd.
</details>

<details>
<summary>Step 1: Flash the Firmware</summary>

1. Close any other ADB or fastboot windows.
2. Run the Flash script from the extracted folder:
   - **Windows:** double-click `FlashPartitions.bat`
   - **macOS / Linux:** `bash FlashPartitions.sh`
3. The script lists the connected device and asks you to confirm. It then reboots the Duo Lite into fastbootd, a flashing mode where both screens show a plain text menu, and flashes the partitions one after another. The system image is the long one, about three minutes; the whole script takes about ten.
   - On the device the screens go black, then show the fastbootd text menu. Leave it alone; the script drives everything.
   - A few lines in the script window saying a partition could not be deleted are expected: those partitions do not exist on this device.
4. As its last step the script arms a data wipe: on the next start the device erases its own data in recovery, which removes the stock firmware's data that GammaOS cannot use. The device stays in fastbootd; the script does not reboot it.
</details>

<details>
<summary>Step 2: Reboot the device</summary>

1. When the script says the installation is complete, pick **Reboot system now** in the menu on the device: move with the volume keys and confirm with Power. From the computer, `fastboot reboot` does the same.
2. The device boots into recovery, erases itself (about half a minute), reboots again on its own and starts GammaOS.

You do not need the `EraseUserData` script for the install; the flash script already erased the device. Keep it for later: it resets a GammaOS install back to its first boot.
</details>

<details>
<summary>First Boot</summary>

- The very first boot may restart itself once a few seconds in: the bottom screen's display firmware is updated and the device reboots to bring the panel up cleanly. This is expected.
- The GammaOS logo then shows on the top screen while a notice appears on the bottom screen. Read it and touch the bottom screen to continue.
- GammaOS Nano walks you through a short setup: language and time zone first, then Wi-Fi. The Wi-Fi step waits for the first boot to finish in the background, which takes a couple of minutes on a fresh install; the wizard says so and continues on its own.
- When setup finishes, Nano's home appears on the top screen with its menu on the bottom screen. Copy your games into the `ROMs` folders Nano creates, or over the network from Nano's settings. Open **Applications** on the home to start any installed app, and use **Boot Android** in Nano's settings for the regular Android desktop.
</details>

<details>
<summary>Troubleshooting Tips</summary>

- **The script says no device found**
  - Check USB debugging is on and that you accepted the prompt on the device. Try another cable or port, and on Windows make sure ADB & Fastboot++ finished installing (it installs the driver). `adb devices` should list the device.
- **The device is in fastbootd but the script cannot see it**
  - Windows needs a driver for the fastboot interface: in Device Manager, update the driver of the Android device with the warning sign and point it at the ADB & Fastboot++ installation (or let Windows search). `fastboot devices` should then list it.
- **The script stopped half way**
  - Run it again from the start; every step is safe to repeat. A device sitting in fastbootd is detected and the script continues from there.
- **Black screen or boot loop after flashing**
  - Run `EraseUserData`: the device erases itself in recovery and reboots. If it still loops, run `FlashPartitions` once more.
- **Stuck in fastbootd**
  - Hold Power for about ten seconds, or run `fastboot reboot`.
- **Other errors**
  - Provide the `log.txt` the scripts write next to themselves on the GitHub Issues page.
</details>

<details>
<summary>Stock Firmware (Optional)</summary>

A stock restore package, `RPDuoLite_Stock_Backup_QFIL_20261004.7z`, is provided next to the GammaOS download. It is a backup of a Duo Lite's original firmware in QFIL form: it rewrites every partition from a Windows PC, brings back the original Retroid software and also recovers a device that no longer boots. It wipes the device completely.

1. **Install the tools:** QFIL comes with Qualcomm's QPST suite; install it together with the Qualcomm USB driver (the device shows up as **Qualcomm HS-USB QDLoader 9008**).
2. **Unpack the package** with 7-Zip. The folder holds `prog_firehose_ddr.elf`, `rawprogram0.xml`, `patch0.xml` and the partition images.
3. **Enter EDL mode:**
   - From a running GammaOS with USB debugging on: `adb reboot edl`
   - A device that does not boot: power it off, hold **Volume Up + Volume Down** together and, still holding them, plug in the USB cable. Keep holding until Windows shows the QDLoader 9008 device.
4. **Open QFIL:** Select Port and pick the QDLoader 9008 entry. Choose **Flat Build**. Under Select Programmer browse to `prog_firehose_ddr.elf`. Click Load XML and select `rawprogram0.xml`, then `patch0.xml`.
5. **Configuration, FireHose Configuration:** Device Type `emmc`, Validation Mode `0 - No Validation`, Reset After Download ticked. Leave the rest at default.
6. **Press Download.** The flash takes a few minutes and the device reboots into the stock Retroid software. GammaOS can be installed again at any time.
</details>

## MANGMI Air X

<details>
<summary>Installation Video Guide</summary>

- https://youtu.be/zAZT35hS7rs
</details>

<details>
<summary>Prerequisites (Windows Only)</summary>

- **Grab your release**  
  - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.2.0-MANGMIAIRX  
  Full and Lite builds are available.  
  - **Full** includes Google Apps and Play Services.  
  - **Lite** is leaner, faster, and contains no Google services.  
  - Users already on **GammaOS Next v.1.1.0** can optionally perform an in-place upgrade to **v.1.1.1** using the upgrade XML to keep their data.

- **7-Zip**  
  - Install 7-Zip (or another archive tool capable of extracting split archives).  
  - Extract the release by opening the `.7z.001` file. Enter the Patreon password when prompted.  
  - Extraction will produce the firmware folder containing the QFIL-compatible files (`prog_firehose_ddr.elf`, `rawprogram_unsparse0.xml`, `rawprogram_unsparse0_upgrade.xml`, `patch0.xml`, etc.).

- **Qualcomm USB Drivers**  
  - Install the Qualcomm USB drivers:  
    https://github.com/TheGammaSqueeze/GammaOSNext/releases/download/v.1.1.1-MANGMIAIRX/Qualcomm_USB_Driver_v1.0.10061.1.zip

- **QPST (includes QFIL)**  
  - Install QPST from the package below. QFIL is included in this bundle:  
    https://github.com/TheGammaSqueeze/GammaOSNext/releases/download/v.1.1.1-MANGMIAIRX/qpst.win.2.7_installer_00495.1.zip

> **Note:** A **clean install** of GammaOS Next or stock firmware will wipe all user data. Back up your files before proceeding.  
> The only exception is the **optional in-place upgrade** from GammaOS Next using `rawprogram_unsparse0_upgrade.xml`, which is designed to keep your data.

</details>

<details>
<summary>Step 1: Prepare the Device and Enter EDL Mode</summary>

1. **Power off the Mangmi Air X completely.**  
   Ensure no USB cables are connected.

2. **Enter EDL mode:**  
   - Hold **Volume Down + Volume Up together**.  
   - While continuing to hold both buttons, **insert the USB cable**.  
   - Keep holding until the device enumerates in Windows as  
     **Qualcomm HS-USB QDLoader 9008**.

3. If it does not appear as a QDLoader device, repeat the process ensuring:  
   - Device was off  
   - Buttons were held before cable insertion  
   - Drivers are installed properly  

</details>

<details>
<summary>Step 2: Launch QFIL and Load the Firmware</summary>

1. Open **QFIL** from the QPST installation folder.

2. Click **Select Port**.  
   - Choose the entry that shows **Qualcomm HS-USB QDLoader 9008**.  
   - If no port appears, return to Step 1 and confirm the device is in EDL mode.

3. Ensure **Flat Build** is selected.

4. In **Select Programmer**, click **Browse** and choose:  
   - `prog_firehose_ddr.elf` inside the extracted firmware folder.

5. In **Select Flat Build**, click the Load XML button. QFIL will automatically prompt you for two XML files:

   - If you are performing a **new install** (coming from stock, another ROM, or if you want a completely clean GammaOS Next install):  
     - First select: `rawprogram_unsparse0.xml`  
     - Then select: `patch0.xml`  
     This path will **wipe all data** and is the recommended option when you are not already on GammaOS Next.

   - If you are already on **GammaOS Next** and want to **upgrade without losing data** (optional upgrade):  
     - First select: `rawprogram_unsparse0_upgrade.xml`  
     - Then select: `patch0.xml`  
     This path is designed to **preserve your existing data** while upgrading the system.  
     Do **not** use `rawprogram_unsparse0_upgrade.xml` if you are not already on GammaOS Next.
     **Make sure to remove any PIN/Password/Lock screen gestures before performing any upgrades.**

6. Open **Configuration → FireHose Configuration** and set:  
   - **Device Type:** `emmc`  
   - **Validation Mode:** `0 - No Validation`  
   - **Reset After Download:** checked  
   - Leave other values at default.

Your QFIL settings should match the reference screenshots.
<img width="799" height="441" alt="image" src="https://github.com/user-attachments/assets/9c6d9699-697e-40f8-8792-addfdeeed8d6" />
<img width="494" height="89" alt="image" src="https://github.com/user-attachments/assets/366e3ee1-a2bc-478b-a249-331b9460fc8e" />
<img width="751" height="395" alt="image" src="https://github.com/user-attachments/assets/0fb718aa-352f-4213-9fd9-35e0ec14e43a" />

</details>

<details>
<summary>Step 3: Flash the Firmware</summary>

1. Confirm the correct **QDLoader 9008** port is still selected in QFIL.  
2. Click **Download**.  
3. QFIL will immediately begin flashing once the device is detected.  
4. Wait for **Download Succeeded**.  
5. The device will reboot automatically. First boot may take several minutes.

These steps are identical for both GammaOS Next and stock firmware, as well as for the optional in-place upgrade for existing GammaOS installs.

</details>

<details>
<summary>Troubleshooting Tips</summary>

- **No QDLoader port appears:**  
  - Reinstall Qualcomm drivers  
  - Use a different USB cable or port  
  - Hold both volume buttons before inserting the cable  
  - Ensure the device is completely powered off

- **Flashing fails or errors shown:**  
  - Restart the PC  
  - Reinstall drivers  
  - Verify the correct files (`prog_firehose_ddr.elf`, rawprogram XML, patch XML)  
  - Ensure you selected the correct XML for your scenario:
    - `rawprogram_unsparse0.xml` for **new installs**  
    - `rawprogram_unsparse0_upgrade.xml` only for **upgrading from GammaOS Next v.1.1.0**

- **Device stuck on boot:**  
  - Reflash the firmware  
  - Ensure you used the correct Full or Lite build

- **Device shows 32GB instead of 64GB internal storage:**  
  - After flashing or upgrading, check your internal storage in Android settings.  
  - If it reports ~32GB instead of ~64GB, your partition layout is not fully expanded.  
  - In this case, perform a **new install** by reflashing using `rawprogram_unsparse0.xml` (clean install).  
  - This will wipe your data, so back up beforehand.

If issues persist, open a GitHub Issue and include screenshots or QFIL logs.

</details>

<details>
<summary>Stock Firmware (Optional)</summary>

Stock firmware (no password required):  
https://mangmi.com/pages/download

Flash using the same QFIL procedure described above.

</details>

## Anbernic RG405M / RG405V / RG505

<details>
<summary>Installation Video Guide</summary>

- _No video guide available at this time._  
  Existing videos for GammaOS v1.5.1 (Android 12) are not applicable to GammaOS Next (Android 14).

</details>

<details>
<summary>Prerequisites</summary>

> **Note:** This is a **fresh install only**. There is **no upgrade path** from GammaOS v1.5.1 (Android 12) or stock.  
> **Note:** Installing GammaOS Next will wipe your device, regardless of whether the bootloader is already unlocked.

1. **Patreon Password**  
   - If you’re a Patreon supporter, obtain the GammaOS Next password from the Patreon post itself (https://www.patreon.com/GammaOS). The release is locked behind that password until it goes public.

2. **GammaOS Next Release (T618)**  
   - Grab your release here:  
     - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.1.0-ANBERNICT618  
   - Choose the correct build for your device and edition:
     - **RG405M Full**  
       - RG405M_GammaOSNext_Full_v1.1.7z.001  
       - RG405M_GammaOSNext_Full_v1.1.7z.002  
       - RG405M_GammaOSNext_Full_v1.1.7z.003  
       - RG405M_GammaOSNext_Full_v1.1.7z.004  
       - RG405M_GammaOSNext_Full_v1.1.7z.005  
       - RG405M_GammaOSNext_Full_v1.1.7z.006  
     - **RG405M Lite**  
       - RG405M_GammaOSNext_Lite_v1.1.7z.001  
       - RG405M_GammaOSNext_Lite_v1.1.7z.002  
       - RG405M_GammaOSNext_Lite_v1.1.7z.003  
       - RG405M_GammaOSNext_Lite_v1.1.7z.004  
       - RG405M_GammaOSNext_Lite_v1.1.7z.005  
     - **RG405V Full**  
       - RG405V_GammaOSNext_Full_v1.1.7z.001  
       - RG405V_GammaOSNext_Full_v1.1.7z.002  
       - RG405V_GammaOSNext_Full_v1.1.7z.003  
       - RG405V_GammaOSNext_Full_v1.1.7z.004  
       - RG405V_GammaOSNext_Full_v1.1.7z.005  
       - RG405V_GammaOSNext_Full_v1.1.7z.006  
     - **RG405V Lite**  
       - RG405V_GammaOSNext_Lite_v1.1.7z.001  
       - RG405V_GammaOSNext_Lite_v1.1.7z.002  
       - RG405V_GammaOSNext_Lite_v1.1.7z.003  
       - RG405V_GammaOSNext_Lite_v1.1.7z.004  
       - RG405V_GammaOSNext_Lite_v1.1.7z.005  
     - **RG505 Full**  
       - RG505_GammaOSNext_Full_v1.1.7z.001  
       - RG505_GammaOSNext_Full_v1.1.7z.002  
       - RG505_GammaOSNext_Full_v1.1.7z.003  
       - RG505_GammaOSNext_Full_v1.1.7z.004  
       - RG505_GammaOSNext_Full_v1.1.7z.005  
       - RG505_GammaOSNext_Full_v1.1.7z.006  
     - **RG505 Lite**  
       - RG505_GammaOSNext_Lite_v1.1.7z.001  
       - RG505_GammaOSNext_Lite_v1.1.7z.002  
       - RG505_GammaOSNext_Lite_v1.1.7z.003  
       - RG505_GammaOSNext_Lite_v1.1.7z.004  
       - RG505_GammaOSNext_Lite_v1.1.7z.005  
   - Full includes Google Apps. Lite is recommended for maximum performance and battery life.

3. **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You’ll need it to combine and extract the `.7z.001/.002/.003/...` files.

4. **ADB & Fastboot tools**  
   - **Windows:** use the Universal ADB Driver installer:  
     https://github.com/K3V1991/ADB-and-FastbootPlusPlus/releases  
     After installing, reboot your PC.  
   - **macOS:** install via Homebrew (android-platform-tools).  
   - **Linux:** install platform-tools via your distribution (for example, android-sdk-platform-tools).

5. **Unisoc USB Drivers (Windows only)**  
   - Install the Unisoc USB drivers contained in the release (`UnisocDrivers/DPInst64.exe`).

6. **On the device (RG405M / RG405V / RG505)**  
   - Enable **USB debugging** in Developer Options.  
   - Remove any microSD card before proceeding to avoid issues entering fastboot/fastbootd.

</details>

<details>
<summary>Step 1: Install USB Drivers (Windows Only)</summary>

1. Open the `UnisocDrivers` folder provided with your GammaOS Next release.  
2. Run `DPInst64.exe` (or the appropriate installer for your OS version).  
3. After installation, when you connect the device in fastboot or fastbootd mode, Windows Device Manager should show the correct Unisoc/Android interface without warning icons.

</details>

<details>
<summary>Step 2: Unlock the Bootloader (Skip if already unlocked)</summary>

> **Important:** Unlocking the bootloader will factory-reset (wipe) your device.  
> **Skip this step** if you already see the message  
> “INFO: LOCK FLAG IS : UNLOCK!!!” briefly when the device boots. In that case, your bootloader is already unlocked.

1. Connect your device to the PC while booted into Android.  
2. In a terminal or command prompt, run `adb reboot bootloader`.  
   - The device will reboot and display fastboot mode next to the Anbernic logo.

**Option A: Chrome-based unlock (recommended for most users)**  

3. Open Google Chrome and visit:  
   https://thegammasqueeze.github.io/subut-rehost/  
4. Click Connect, then select the fastboot device and confirm.  
5. Click Unlock.  
6. On the device prompt:  
   - Do not press Volume Down.  
   - Press the Home / Back button to confirm unlock.  
7. Wait for the “Unlock bootloader success!” message on the device.  
8. Close the Chrome page.  
9. In your terminal/command prompt, run `fastboot reboot fastboot` to reboot directly into fastbootd.

**Option B: Python unisoc-unlock (Linux/macOS or advanced users)**  

3. Install the tool with `pip3 install unisoc-unlock`.  
4. From fastboot mode, run `python3 -m unisoc_unlock`.  
5. Confirm on the device using the Home / Back button (not Volume Down).  
6. After “Unlock bootloader success!”, run `fastboot reboot fastboot` to enter fastbootd.

You should now see fastbootd at the top of the screen on the device.

</details>

<details>
<summary>Step 3: Prepare the Firmware Archive</summary>

1. Go to the release page:  
   - https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v.1.1.0-ANBERNICT618  
2. Download all split parts for your exact model and edition (for example, all RG405M_GammaOSNext_Full_v1.1.7z.00X files if you have an RG405M Full build).  
3. Place all the `.7z.00X` files for your chosen build in the same folder.  
4. Right-click the `.7z.001` file and choose “7-Zip → Extract Here”.  
5. Enter the Patreon password when prompted.  
6. 7-Zip will automatically combine all parts, producing a GammaOS Next firmware folder containing the flashing scripts (FlashPartitions.bat, FlashPartitions.sh, EraseUserData.bat, EraseUserData.sh, etc.).

</details>

<details>
<summary>Step 4: Flash the Firmware (Fresh Install Only)</summary>

> This step will completely erase your existing installation (stock, GammaOS v1.5.1, or any other ROM).  
> There is no in-place upgrade from GammaOS v1.5.1 to GammaOS Next.

1. Ensure your device is in fastbootd mode and connected via USB. Use the command `fastboot reboot fastboot` or `adb reboot fastboot` to get into this mode. You will know you are in the right mode when your device shows `fastbootd` in large red text in screen.
2. Close any other terminal or command prompt windows that might be using ADB/Fastboot.  
3. Navigate to the extracted GammaOS Next firmware folder.  
4. Run the Flash script:
   - Windows: double-click FlashPartitions.bat  
   - macOS/Linux: open a terminal in the folder and run `sh FlashPartitions.sh`  
5. The script will detect the device, confirm connection, and then program all required partitions.  
6. Flashing can take up to 10 minutes. Do not disconnect the cable or power off the device.

When the script reports completion, leave the device connected for the next step.

</details>

<details>
<summary>Step 5: Erase User Data (Mandatory)</summary>

A full data wipe is required to ensure compatibility with the new Android 14 base and partition layout.

1. In the same GammaOS Next firmware folder, run the erase script:
   - Windows: double-click EraseUserData.bat  
   - macOS/Linux: run `sh EraseUserData.sh`  
2. This will factory-reset the device and prepare it for GammaOS Next.  
3. The process can take several minutes; the script will indicate when it is complete.

Once this step is finished, you can safely disconnect the USB cable.

</details>

<details>
<summary>Step 6: Initial Boot and Setup</summary>

1. Press the Power button once to reboot the device.  
2. The first boot into GammaOS Next can take 1–3 minutes and may appear to hang at the Anbernic logo; this is normal while Android optimizes the system.  
3. After boot completes:
   - If you installed the Full build, follow the standard Android setup flow (you may sign into Google or skip).  
   - The system will then run the GammaOS provisioning scripts (installing Daijisho, RetroArch, and other key components).  
4. When provisioning is done, you will land on the GammaOS Next home screen.

Your Anbernic T618 device is now running GammaOS Next.

</details>

<details>
<summary>Troubleshooting Tips</summary>

- Device not detected by fastboot/fastbootd  
  - Reinstall ADB/Fastboot and Unisoc drivers (Windows).  
  - Use `fastboot devices` to check connectivity.  
  - Try a different USB cable and port.

- Flash script fails or hangs  
  - Ensure no other fastboot instances are active.  
  - Confirm you removed conflicting fastboot.exe outside the ADB++ path.  
  - Re-extract the firmware archive in a new folder and run the scripts again.

- Device stuck on boot logo after flashing  
  - Re-run EraseUserData.bat or `sh EraseUserData.sh`.  
  - Confirm you flashed the correct T618 build (correct device and edition).  
  - If still stuck, consider restoring stock using the unbricker and then flashing GammaOS Next again.

- Bootloader appears locked again  
  - Unlocking should persist across stock and custom firmware flashes. If you no longer see “INFO: LOCK FLAG IS : UNLOCK!!!” on boot, repeat the bootloader unlock procedure.

For persistent issues, open a GitHub Issue with your device model, exact build name, and logs/output from the flash scripts.

</details>

<details>
<summary>Stock Firmware / Unbricking (Optional)</summary>

If your device fails to boot or you want to return to stock:

- RG405M unbricker: https://www.patreon.com/posts/anbernic-rg405m-81427437  
- RG405V unbricker: https://drive.google.com/file/d/1idODOwE197mRHwMHDU_Y7bnAiWiackbN/view  
- RG505 unbricker: https://drive.google.com/file/d/1WNildo8TZDW6L4tzY9SDEjL3NhPGg_gG/view  

Use the provided unbricker tools (via UpgradeDownload.exe or equivalent) to restore stock.  
Once back on stock with a known-good partition layout and unlocked bootloader, you can repeat the GammaOS Next flashing procedure from Step 2 onwards.

</details>

## Anbernic RG DS

The Anbernic RG DS runs GammaOS from its internal storage. A microSD card is only used to install it: you write an update card with the Rockchip SD Tool, boot the device from it once, and the device flashes itself. The card is free to reuse afterwards.

<details>
<summary>Prerequisites</summary>

1. **Password**
   - If you are a Patreon supporter, the password is posted in the supporter channel on Discord (link your Patreon or Ko-fi account to your Discord profile). The release is locked behind that password until it goes public at a later date, when the password is posted on Patreon (https://www.patreon.com/GammaOS).

2. **GammaOS release (RG DS)**
   - Download both parts of the build you want from the latest RG DS release:
     https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.4.4-ANBERNICRGDS
   - **Core** (recommended): `RG_DS_GammaOS_Core_v1.4.4.7z.001` and `.002`
   - **Lite**: `RG_DS_GammaOS_Lite_v1.4.4.7z.001` and `.002`
   - **Full** (Google apps): `RG_DS_GammaOS_Full_v1.4.4.7z.001` and `.002`
   - **NO_OC_UV** (stock clocks and voltages, for units that crash or will not boot on the standard build): each build also comes as `RG_DS_GammaOS_<Core|Lite|Full>_v1.4.4_NO_OC_UV.7z.001` and `.002`
   - All three boot into GammaOS Nano. Core has a lightweight Android underneath and is the best choice for this device. Lite carries the standard Android build without Google apps, and Full the standard Android build with Google apps, which is noticeably slower.

3. **7-Zip**
   - Install 7-Zip (or another archiver that handles split 7z archives).

4. **Rockchip SD Tool v1.3.0 or newer** (Windows, Linux and macOS)
   - https://github.com/TheGammaSqueeze/rockchip_sd_tool/releases
   - Download the build for your system. It writes the card, reads every block back and verifies the card at the end, so a bad card is reported instead of leaving you with a card that silently fails. On macOS the app is not notarized, so open it the first time with right-click, Open.

5. **A microSD card of 8 GB or more** and a reliable card reader. The card is erased by the tool. Any card will do for this; it only carries the installer.

</details>

<details>
<summary>Fresh install (wipes the device)</summary>

> This replaces whatever is on the internal storage (Anbernic's stock firmware or an older GammaOS) and erases all user data on the device.
> Do NOT write the `.img` with DD, Win32DiskImager, balenaEtcher, Rufus or Raspberry Pi Imager. Those make a card the device cannot use. Only the Rockchip SD Tool writes a working update card.

1. **Extract the image**: extract `RG_DS_GammaOS_Core_v1.4.4.7z.001` (or the Lite or Full `.001`) with the `.002` part in the same folder, using the password. You get a single `.img` file, for example `RG_DS_GammaOS_Core_v1.4.4.img`.
2. **Launch the Rockchip SD Tool** (on Windows it asks for administrator rights; on Linux and macOS it asks for your password when it writes).
3. **Choose image** and select the `.img` you extracted.
4. **Choose storage** and pick your microSD card.
5. In the write mode list choose **Firmware update card**.
6. Click **Write** and wait for the verification to finish. Eject the card.
7. **Power the RG DS off**, insert the card, and power on. The device boots from the card into recovery and installs GammaOS onto its internal storage. Leave it alone until it finishes; it takes a few minutes.
8. When the device has powered off or rebooted on its own, **remove the card**. The first boot takes a few minutes while the system sets itself up.

</details>

<details>
<summary>Updating an existing GammaOS install</summary>

If the device already runs GammaOS, you can move to the new version without losing your games, saves and settings. Three routes, in order of preference.

### 1. Update card that keeps your data (recommended)

Write the same update card as a fresh install, but choose **Update card, keep user data** in the write mode list (Rockchip SD Tool **v1.3.0 or newer**). Boot the device from it once as above. Every partition of the new firmware is installed, including the bootloader and recovery, and the device comes back up with its user data in place.

Use the build you are already on (Core to Core, Full to Full). Switching between builds needs a fresh install.

### 2. Over the air

On the device, open **Quick Menu > Settings > System Update > Update via Internet**. The device checks for a newer build, downloads it and installs it in place. If you already have the OTA zip for your build, you can copy it to the **root of the device's internal storage** instead and choose **Update via Storage Media** in the same menu.

The update is installed by the updater of the version you are on. The updater in v1.4.1 could fail part way through writing the bootloader and recovery, which this package carries, so if you are on v1.4.1 the update card route above is the safer one. From v1.4.4 on, every write is checked and a failed update stops instead of leaving a device that does not boot.

### 3. If the device no longer boots

Write a plain **Firmware update card** (the fresh install route). It wipes user data, but it recovers a device that an interrupted update left unable to start.

</details>

<details>
<summary>Installing v1.4.1 or older (including the public v1.4.0 release)</summary>

> The steps above are for v1.4.4 and newer. Releases up to and including v1.4.1 ship a self-flashing SD card image instead, which is written with an ordinary imaging tool, not the Rockchip SD Tool.
> This is a **fresh install**: it replaces whatever is on the internal storage and erases all user data on the device.

**What you need**
- The release, for example the public v1.4.0: https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.4.0-ANBERNICRGDS. Download every part (`.7z.001`, `.002` and `.003`). The password is in the release notes once a release is public.
- 7-Zip (or another archiver that handles split 7z archives).
- An imaging tool: **balenaEtcher** or **Raspberry Pi Imager** (Windows, macOS and Linux), **Rufus** (Windows) or `dd` (macOS and Linux).
- A microSD card of 8 GB or more. It is erased, and only carries the installer.

**Steps**
1. Put all the parts in the same folder, right-click the `.7z.001` and extract it with the password. You get a single `.img` file.
2. Write the `.img` to the microSD card with your imaging tool. Do not just copy the file onto the card.
3. Eject the card, power the RG DS off, insert the card and power on.
4. The device flashes its internal storage from the card on its own. Leave it alone until it finishes.
5. When it is done, power off and **remove the card**. The first boot can take 1 to 3 minutes and may sit on the Anbernic logo for a while; this is normal.

**If it does not start flashing**
- Write the image to the card again, or try a different card.
- Make sure you wrote the `.img` to the card with an imaging tool and did not copy it as a file.

Once installed, a supporter can move to the newest release over the air (**Quick Menu > Settings > System Update > Update via Internet**) or with a Rockchip SD Tool update card as described above.

</details>

## Anbernic RG Vita
<details>
<summary>Installation Video Guide</summary>

- No video guide available yet for RG Vita. If one becomes available, it will be linked here.

</details>

<details>
<summary>Prerequisites (Windows Only)</summary>

> **Note:** Installing GammaOS will wipe your device.  
> **Note:** If you are already running GammaOS Next and previously followed this guide, your USB drivers are already installed. In that case, you can skip **Step 1** and go straight to **Step 2**.

1. **GammaOS Next Release (RG Vita)**
   - Download the firmware and tools from the latest release:  
     https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.3.1-ANBERNICRGVITA
   - The archive contains both Lite and Full `.pac` files. Choose the one that suits you:
     - **GammaOS Lite** (recommended) - no Google Services, best performance and battery life.
     - **GammaOS Full** - includes Google Services, useful for Play Store and streaming apps.
   - Download all six parts of the firmware archive:
     - `RG_VITA_GammaOS_v1.3.1.7z.001`
     - `RG_VITA_GammaOS_v1.3.1.7z.002`
     - `RG_VITA_GammaOS_v1.3.1.7z.003`
     - `RG_VITA_GammaOS_v1.3.1.7z.004`
     - `RG_VITA_GammaOS_v1.3.1.7z.005`
     - `RG_VITA_GammaOS_v1.3.1.7z.006`
   - Also download:
     - `UnisocTools_RG_VITA.zip`

2. **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You will need it to combine and extract the `.7z.001` through `.7z.006` files.

3. **Install Latest, 2005, 2008 and 2010 Microsoft Visual C++ Redistributable version**
   - https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version
   - Install both x86 and x64.

</details>

<details>
<summary>Step 1: Install USB Drivers</summary>

> If you are already on GammaOS Next and have flashed your device previously using this guide, your drivers should already be installed. You can skip this step.

1. Extract `UnisocTools_RG_VITA.zip` and open the UnisocTools folder.  
2. Navigate to the **UnisocDrivers** subfolder.  
3. Run the driver installer (e.g., `DPInst64.exe` or whichever installer is provided) to install UniSoc/Spreadtrum USB drivers.  
   - On Windows 11, the Windows 10 driver package works fine.  
   - After installation, you should see UniSoc-related drivers listed in Device Manager once a device is connected in bootloader mode.

</details>

<details>
<summary>Step 2: Prepare the Firmware Archive</summary>

1. Place all six `.7z` parts in the same folder.  
2. Right-click on the `.7z.001` file and choose “7-Zip -> Extract Here”.  
3. After extraction, you will have two `.pac` files:
   - `RG_VITA_GammaOS_Lite_v1.3.1.pac` - Lite edition (no Google Services)
   - `RG_VITA_GammaOS_Full_v1.3.1.pac` - Full edition (with Google Services)
4. Choose the `.pac` file you want to flash.

</details>

<details>
<summary>Step 3: Flash the Firmware</summary>

This will fully wipe the device.

1. In the UnisocTools/SPRD_Download_Tool folder, locate and run `UpgradeDownload.exe`.  
2. In the Flash Tool window, click **Load Packet** (or the folder icon).  
3. Browse to the folder you extracted and select the `.pac` file you want to flash (Lite or Full).  
4. The tool will parse the file and display information like device name and firmware version. Confirm it matches.  
5. Ensure your device is powered off and no USB cable is connected.  
6. Click the **Play/Start** button in `UpgradeDownload.exe`.  
7. **Hold down the Back button AND the Anbernic button next to the Back button**, and while holding both, connect the USB cable to your PC. The flash tool will detect the device in “Download” mode.  
8. The flashing process will begin. You will see a progress bar - do not disconnect or power on during this step.  
9. Once flashing completes, the tool will show a “Passed” or “OK” or “Reset” status. The device will automatically reboot and perform an internal format (factory reset). Disconnect your USB cable after this point.  
10. Let the device finish formatting and then reboot. It will boot into GammaOS Next on its first launch, which can take up to 2-3 minutes as it initializes.

</details>

<details>
<summary>Step 4: Initial Setup</summary>

1. **First Boot** takes a bit longer. Be patient while Android sets up file systems and initial configurations.  
2. Follow the on-screen prompts to complete initial setup.  
3. Once setup completes, you will land on the GammaOS Next home screen. You are all set!

</details>

<details>
<summary>Troubleshooting Tips</summary>

- If the flash tool fails to detect your device, verify:  
  - USB drivers were installed correctly.  
  - The Back button and the Anbernic button are held down firmly during connection.  
  - USB cable and port are functional.  
- If the device does not boot into GammaOS Next after flashing:  
  - Double-check that you used the correct `.pac` file for RG Vita.  
  - Ensure the device filesystem was formatted (it may reboot and re-format automatically).  
  - Try re-flashing.  
- For any errors or unexpected behavior, post details (error messages, device model) on the GammaOS Next GitHub Issues page.

</details>

<details>
<summary>Stock Firmware (Optional)</summary>

Original stock firmware (RG Vita):  
- https://drive.google.com/file/d/1bgenKjxYMUcs4gThPzHY3r0WEq8jFZs9/view?usp=sharing

Flashed using the same instructions as GammaOS Next (use the stock `.pac` instead):  
- Extract the stock firmware archive until you have the `.pac` file.  
- Use `UpgradeDownload.exe` from the UnisocTools package.  
- Use the same button combination for download mode: hold **Back + Anbernic button**, then connect USB.

</details>

## Anbernic RG Rotate
<details>
<summary>Installation Video Guide</summary>

- No video guide available yet for RG Rotate. If one becomes available, it will be linked here.

</details>

<details>
<summary>Prerequisites (Windows Only)</summary>

> **Note:** Installing GammaOS will wipe your device.  
> **Note:** If you are already running GammaOS Next and previously followed this guide, your USB drivers are already installed. In that case, you can skip **Step 1** and go straight to **Step 2**.

1. **GammaOS Next Release (RG Rotate)**
   - Download the firmware and tools from the latest release:  
     https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.4.1-ANBERNICRGROTATE
   - Two builds are available, each as its own split archive. Choose the one that suits you and download **every part** of that archive:
     - **GammaOS Lite** (recommended) - no Google Services, best performance and battery life.
       - `ums512_1h10_rg_rotate_gammaos_1.4.1_lite.7z.001`
       - `ums512_1h10_rg_rotate_gammaos_1.4.1_lite.7z.002`
     - **GammaOS Full** - includes Google Services, useful for Play Store and streaming apps.
       - `ums512_1h10_rg_rotate_gammaos_1.4.1_full.7z.001`
       - `ums512_1h10_rg_rotate_gammaos_1.4.1_full.7z.002`
   - Also download:
     - `UnisocTools_RG_ROTATE.zip`

2. **7-Zip**  
   - Install 7-Zip (or another archive tool capable of extracting split archives). You will need it to combine and extract the `.7z.001` and `.7z.002` files. You will also need the archive password from the release.

3. **Install Latest, 2005, 2008 and 2010 Microsoft Visual C++ Redistributable version**
   - https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-microsoft-visual-c-redistributable-version
   - Install both x86 and x64.

</details>

<details>
<summary>Step 1: Install USB Drivers</summary>

> If you are already on GammaOS Next and have flashed your device previously using this guide, your drivers should already be installed. You can skip this step.

1. Extract `UnisocTools_RG_ROTATE.zip` and open the UnisocTools folder.  
2. Navigate to the **UnisocDrivers** subfolder.  
3. Run the driver installer (e.g., `DPInst64.exe` or whichever installer is provided) to install UniSoc/Spreadtrum USB drivers.  
   - On Windows 11, the Windows 10 driver package works fine.  
   - After installation, you should see UniSoc-related drivers listed in Device Manager once a device is connected in bootloader mode.

</details>

<details>
<summary>Step 2: Prepare the Firmware Archive</summary>

1. Place both parts of your chosen build (`.7z.001` and `.7z.002`) in the same folder.  
2. Right-click on the `.7z.001` file and choose "7-Zip -> Extract Here", entering the archive password from the release when prompted.  
3. After extraction, you will have a single `.pac` file for the build you downloaded:
   - `ums512_1h10_rg_rotate_gammaos_1.4.1_lite.pac` - Lite edition (no Google Services), or
   - `ums512_1h10_rg_rotate_gammaos_1.4.1_full.pac` - Full edition (with Google Services)
4. This is the `.pac` file you will flash.

</details>

<details>
<summary>Step 3: Flash the Firmware</summary>

This will fully wipe the device.

> **Remove all SD cards from the device before flashing.** A patched SPL can otherwise try to boot from an SD card and leave you on a black screen (see the Troubleshooting Tips below).

1. In the UnisocTools/SPRD_Download_Tool folder, locate and run `UpgradeDownload.exe`.  
2. In the Flash Tool window, click **Load Packet** (or the folder icon).  
3. Browse to the folder you extracted and select the `.pac` file you want to flash (Lite or Full).  
4. The tool will parse the file and display information like device name and firmware version. Confirm it matches.  
5. Ensure your device is powered off, no USB cable is connected, and all SD cards are removed.  
6. Click the **Play/Start** button in `UpgradeDownload.exe`.  
7. **Open the RG Rotate to the open (slid-open) position.** Then **hold down the Back button in the middle of the joypad** and, while holding it, connect the USB cable to your PC. The flash tool will detect the device in "Download" mode.  
8. The flashing process will begin. You will see a progress bar - do not disconnect or power on during this step.  
9. Once flashing completes, the tool will show a "Passed" or "OK" or "Reset" status. The device will automatically reboot and perform an internal format (factory reset). Disconnect your USB cable after this point.  
10. Let the device finish formatting and then reboot. It will boot into GammaOS Next on its first launch, which can take up to 2-3 minutes as it initializes.

> **On the very first boot after flashing, the screen may stay blank for up to a minute.** This is completely normal while the device initializes. Just wait and the GammaOS Next boot will appear.

> **If you ever need to restart the flash** (for example if it stalls or errors), hold down the **Back button, Volume Down and Power** together until flashing starts again.

</details>

<details>
<summary>Step 4: Initial Setup</summary>

1. **First Boot** takes a bit longer. Be patient while Android sets up file systems and initial configurations.  
2. Follow the on-screen prompts to complete initial setup.  
3. Once setup completes, you will land on the GammaOS Next home screen. You are all set!

</details>

<details>
<summary>Troubleshooting Tips</summary>

- If the flash tool fails to detect your device, verify:  
  - USB drivers were installed correctly.  
  - The device is opened to the slid-open position and the Back button (in the middle of the joypad) is held down firmly during connection.  
  - USB cable and port are functional.  
- If the flash stalls or errors partway through, restart it by holding the **Back button, Volume Down and Power** together until flashing starts again.  
- If the device shows a black screen on boot or reboot, the patched SPL may be trying to boot from an invalid OS SD card. Remove the SD card and reboot the device by holding **Volume Down and Power** until it restarts.  
- If the device does not boot into GammaOS Next after flashing:  
  - Double-check that you used the correct `.pac` file for RG Rotate.  
  - Ensure the device filesystem was formatted (it may reboot and re-format automatically).  
  - Try re-flashing.  
- For any errors or unexpected behavior, post details (error messages, device model) on the GammaOS Next GitHub Issues page.

</details>

<details>
<summary>Recovery: OTA failed and the device no longer boots (restore the Super partition)</summary>

This is for one specific symptom: **after an OTA update the screen just stays black, and holding Power + Volume Down does not bring it back.** In rare cases the OTA can leave the **Super partition corrupted** (this has not been reproducible on our side). You do not need a full reflash to fix it - you can reflash just the Super partition and the device will boot again, keeping the rest of your install intact.

You will use the same firmware from the RG Rotate release, just flashed a different way.

1. **Get the firmware and tools** from the latest RG Rotate release:  
   https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.4.1-ANBERNICRGROTATE
   - Download and extract your build's split archive to get the `.pac` file (the same Lite or Full `.pac` as a normal install - it is the `.pac` from this release).
   - Download and extract `UnisocTools_RG_ROTATE.zip`.
2. In the UnisocTools/SPRD_Download_Tool folder, run **`ResearchDownload.exe`** - **not** `UpgradeDownload.exe` this time. If your copy does not include ResearchDownload, download the SPD Research Tool here: https://spdflashtool.com/research-tool/spd-research-tool-r27-25-4601/
3. Click **Load Packet** and select your `.pac` file. Confirm it loads (the title bar shows the RG Rotate packet and version).

   ![Open ResearchDownload settings](images/rotate-recovery/01_researchdownload_settings.png)

4. Click the **Settings** button (the gear). On the **Main Page** tab, **untick "Select All Files"**.

   ![Untick Select All Files](images/rotate-recovery/02_untick_select_all_files.png)

5. Scroll down the file list and tick **only `Super`**, then click **OK**.

   ![Tick Super only, then OK](images/rotate-recovery/03_tick_super_only.png)

6. Click the **Play** button (the arrow) to arm the tool.

   ![Press Play](images/rotate-recovery/04_press_play.png)

7. Now plug the RG Rotate into your PC while **holding Volume Down + Power + the Back button** (the Back button in the middle of the joypad). The tool will detect the device and start flashing.
8. Wait for it to finish. This rewrites only the Super partition and restores it, after which the device should boot normally again. If it still does not boot, follow the full flash steps above to reinstall from scratch.

</details>

<details>
<summary>Stock Firmware (Optional)</summary>

If you ever need to unbrick or revert to the original firmware, download the stock firmware for the RG Rotate:  
- https://drive.google.com/file/d/1dPmJk1nY9gvTtups1CF1hXQ-WHGoiF3P/view?usp=sharing

Flash it using the same instructions as GammaOS Next (use the stock `.pac` instead):  
- Extract the stock firmware archive until you have the `.pac` file.  
- Run `UpgradeDownload.exe` from the UnisocTools package and load the stock `.pac`.  
- Enter download mode the same way: open the RG Rotate to the open position, hold the **Back button in the middle of the joypad**, then connect the USB cable. If the flash stalls, restart it by holding the **Back button, Volume Down and Power** together until flashing starts again.

</details>

## GKD 350H Ultra

The GKD 350H Ultra runs GammaOS entirely from a microSD card. Your device's internal storage is left untouched - to return to stock, just remove the card.

<details>
<summary>Recommended SD Card</summary>

A **32GB or larger A2 spec microSD card** is recommended, with performance equivalent to:
- [Samsung Pro Plus](https://www.samsung.com/uk/memory-storage/memory-card/memory-card-pro-plus-microsd-card-128gb-mb-md128sa-eu/)
- [SanDisk Extreme Gaming](https://shop.sandisk.com/en-gb/products/memory-cards/microsd-cards/sandisk-extreme-uhs-i-for-mobile-gaming-microsd?sku=SDSQXAH-064G-GN6GN)

Amazon Basics A2 cards are fine, but their quality has been inconsistent in the past. A1 cards will boot the device, but the menus and boot will likely feel slower because of their lower random read and write speeds.

</details>

<details>
<summary>Instructions (Windows, Linux and macOS)</summary>

### Important Notes
- **Do NOT use DD, Win32DiskImager, or balenaEtcher** etc. Tools like these will not work. Use one of the two tools below.
- Ensure you have **7-Zip** (or another archiver that handles 7z archives) installed to extract the image.

### Steps
1. **Download Required Files** from the latest GKD 350H Ultra release:  
   https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.4.1-GKD350HULTRA
   - `GKD_350H_Ultra_GammaOS_Nano_v1.4.1.7z.001` (the GammaOS image, password-protected)

2. **Download a flashing tool** (either one works):
   - **Rockchip SD Tool** (Windows, Linux and macOS, recommended): https://github.com/TheGammaSqueeze/rockchip_sd_tool - download the build for your system from the Releases page. It verifies every block it writes. On macOS the app is not notarized, so open it the first time with right-click, Open.
   - **SDDiskTool** (Windows only): `SDDiskTool_v1.69_SDBootOnly.zip` from the release above.

3. **Extract the image**:
   - Extract `GKD_350H_Ultra_GammaOS_Nano_v1.4.1.7z.001` using the password from the release. You will get `GKD_350H_Ultra_GammaOS_Nano_v1.4.1.img`.

4. **Insert SD Card**:
   - Use a reliable card reader to insert your microSD card. If a write fails or the card does not boot, try a different reader or adapter before blaming the card.

5. **Write the card with Rockchip SD Tool**:
   - Launch `rockchip_sd_tool` (on Windows it asks for administrator rights; on Linux and macOS it asks for your password when it writes).
   - **Choose image** and select `GKD_350H_Ultra_GammaOS_Nano_v1.4.1.img`.
   - **Choose storage** and pick your microSD card.
   - Click **Write** and wait for the verification to finish.

   **Or with SDDiskTool (Windows)**:
   - Extract `SDDiskTool_v1.69_SDBootOnly.zip` and launch `SD_Firmware_Tool.exe`.
   - Choose **SD Boot**, click **Firmware** and select `GKD_350H_Ultra_GammaOS_Nano_v1.4.1.img`.
   - Click **Create**. This may take a few attempts to succeed.

6. **Finish**:
   - Eject the microSD card once completed.
   - Insert the card into your GKD 350H Ultra and power on. First boot can take a couple of minutes as it initialises.

</details>

## Anbernic RG DS Plus

The Anbernic RG DS Plus runs GammaOS entirely from a microSD card. Your device's internal storage is left untouched - to return to stock, just remove the card.

<details>
<summary>Recommended SD Card</summary>

A **32GB or larger A2 spec microSD card** is recommended, with performance equivalent to:
- [Samsung Pro Plus](https://www.samsung.com/uk/memory-storage/memory-card/memory-card-pro-plus-microsd-card-128gb-mb-md128sa-eu/)
- [SanDisk Extreme Gaming](https://shop.sandisk.com/en-gb/products/memory-cards/microsd-cards/sandisk-extreme-uhs-i-for-mobile-gaming-microsd?sku=SDSQXAH-064G-GN6GN)

Amazon Basics A2 cards are fine, but their quality has been inconsistent in the past. A1 cards will boot the device, but the menus and boot will likely feel slower because of their lower random read and write speeds. Your games can live on the second SD slot on any card; the A2 recommendation is for the card GammaOS runs from.

</details>

<details>
<summary>Instructions (Windows, Linux and macOS)</summary>

### Important Notes
- **Do NOT use DD, Win32DiskImager, or balenaEtcher** etc. Tools like these will not work. Use one of the two tools below.
- Ensure you have **7-Zip** (or another archiver that handles split 7z archives) installed to extract the image.
- Writing takes up to 10 minutes. Leave it to finish.

### Steps
1. **Download Required Files** from the latest RG DS Plus release:  
   https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.4.3-ANBERNICRGDSPLUS
   - `RG_DS_Plus_GammaOS_Core_v1.4.3.7z.001` and `RG_DS_Plus_GammaOS_Core_v1.4.3.7z.002` (the GammaOS image, password-protected, two parts)

2. **Download a flashing tool**:
   - **Rockchip SD Tool** (Windows, Linux and macOS, **use this one**): https://github.com/TheGammaSqueeze/rockchip_sd_tool - download the build for your system from the Releases page. It verifies every block it writes and retries the bad ones, so it tells you when a card is failing instead of leaving you with a card that silently will not boot. On macOS the app is not notarized, so open it the first time with right-click, Open.
   - **GammaOS SDDiskTool** (Windows only, legacy fallback): `GammaOS_SDDiskTool_v1.69_SDBootOnly.zip` from the release above, a patched SD_Firmware_Tool that avoids the corruption the stock tool causes on large cards. It does not verify what it writes and often needs several attempts, so only use it if the Rockchip SD Tool will not run on your machine.

3. **Extract the image**:
   - Extract `RG_DS_Plus_GammaOS_Core_v1.4.3.7z.001` with the `.002` part in the same folder, using the password from the release. You will get `RG_DS_Plus_GammaOS_Core_v1.4.3.img`.

4. **Insert SD Card**:
   - Use a reliable card reader to insert your microSD card. If a write fails or the card does not boot, try a different reader or adapter before blaming the card.

5. **Write the card with Rockchip SD Tool**:
   - Launch `rockchip_sd_tool` (on Windows it asks for administrator rights; on Linux and macOS it asks for your password when it writes).
   - **Choose image** and select `RG_DS_Plus_GammaOS_Core_v1.4.3.img`.
   - **Choose storage** and pick your microSD card.
   - Click **Write** and wait for the verification to finish.

   **Or with GammaOS SDDiskTool (Windows)**:
   - Extract `GammaOS_SDDiskTool_v1.69_SDBootOnly.zip` and launch `SD_Firmware_Tool.exe`.
   - Choose **SD Boot**, click **Firmware** and select `RG_DS_Plus_GammaOS_Core_v1.4.3.img`.
   - Click **Create**. This may take a few attempts to succeed.

6. **Finish**:
   - Eject the microSD card once completed.
   - Insert the card into your RG DS Plus and power on. First boot can take a few minutes as it initialises.

</details>

<details>
<summary>Updating an existing GammaOS install</summary>

If the card already runs GammaOS, you do not need to write it again. There are three routes, in order of preference.

### 1. Over the air (recommended)

On the device, open **Quick Menu > Settings > System Update > Update via Internet**. The device checks for a newer build, downloads it and installs it in place. There is no reflash and no card rewrite, and your games, saves and settings are kept.

### 2. From storage, if the download will not run

Copy the OTA zip for your build to the **root of the device's internal storage** (not the external SD card, which the updater does not scan), then choose **Update via Storage Media** in the same menu.

### 3. Upgrade the card and keep your data (safest fallback)

If an update fails part way, warns that it failed, or leaves the device unable to boot, rewrite the card with **Rockchip SD Tool v1.1.1 or newer** using the **Upgrade, keep user data** option and the latest RG DS Plus image:

https://github.com/TheGammaSqueeze/rockchip_sd_tool/releases/tag/v1.1.1

It replaces the loader and every partition the image carries, keeps the partition table exactly as it is, resizes nothing, and leaves the partitions that belong to the device alone: `userdata`, `metadata`, `misc`, `cache`, `frp`, `swap` and `backup`. Your games, saves and settings survive. It also checks the card's layout against the image before it writes anything and refuses a card that does not match, so it cannot leave you worse off.

> **Use v1.1.1 or newer, not v1.1.0.** In v1.1.0 an upgrade also rewrote `misc`. Rockchip firmware ships that partition carrying a wipe-all instruction for the card's first boot, so the device wiped the very user data the upgrade was meant to keep. v1.1.1 leaves it alone.

</details>

## Anbernic RG Vita Pro

<details>
<summary>Installation Video Guide</summary>

- No video guide available yet for RG Vita Pro. If one becomes available, it will be linked here.

</details>

<details>
<summary>Prerequisites</summary>

> **Note:** This is a **fresh install only**.  
> **Note:** Installing GammaOS Next will wipe your device.

1. **GammaOS Next Release (RG Vita Pro)**
   - This release is installed via **SD Card**: burn the image to a microSD card, insert it, and the device auto-flashes internal storage.
   - There are **four** separate archives to choose from. Pick the one that matches your edition and overclock preference, then download **both parts** of that archive. Do not mix parts between archives.
   - **Edition:**
     - **GammaOS Lite** (recommended) - no Google Services, best performance and battery.
     - **GammaOS Full** - includes Google Services, useful for Play Store and streaming apps.
   - **Overclock:**
     - **Standard (Overclocked)** - recommended. Ships with the factory overclock.
     - **No Overclock** - fallback for users whose devices fail to boot on the overclock. Runs at Rockchip stock clocks and voltages.
   - **Standard (Overclocked) - Lite (recommended):**
     - `RG_VITA_PRO_GammaOS_Lite_v1.3.0_SDCARDINSTALL.7z.001`
     - `RG_VITA_PRO_GammaOS_Lite_v1.3.0_SDCARDINSTALL.7z.002`
   - **Standard (Overclocked) - Full:**
     - `RG_VITA_PRO_GammaOS_Full_v1.3.0_SDCARDINSTALL.7z.001`
     - `RG_VITA_PRO_GammaOS_Full_v1.3.0_SDCARDINSTALL.7z.002`
   - **No Overclock - Lite:**
     - `NO_OC_RG_VITA_PRO_GammaOS_Lite_v1.3.0_SDCARDINSTALL.7z.001`
     - `NO_OC_RG_VITA_PRO_GammaOS_Lite_v1.3.0_SDCARDINSTALL.7z.002`
   - **No Overclock - Full:**
     - `NO_OC_RG_VITA_PRO_GammaOS_Full_v1.3.0_SDCARDINSTALL.7z.001`
     - `NO_OC_RG_VITA_PRO_GammaOS_Full_v1.3.0_SDCARDINSTALL.7z.002`

2. **7-Zip**
   - Install 7-Zip (or another archive tool capable of extracting split archives).

3. **SD Card Imaging Tool**
   - You need a tool to write the `.img` to your microSD card (this will erase the card contents).
   - Recommended options:
     - **Windows:** Rufus, balenaEtcher, or `dd` (WSL).
     - **macOS/Linux:** balenaEtcher or `dd`.
     - **Any OS:** Raspberry Pi Imager can also be used to write raw images to SD cards.

</details>

<details>
<summary>SD Card Install</summary>

> This method will overwrite the existing Anbernic stock OS on internal storage.

### Step A: Prepare the SD Card Image
1. Place both parts of the archive you downloaded in the same folder.
2. Right-click the `.7z.001` file and choose "7-Zip -> Extract Here".
3. Extraction will produce a single `.img` file matching your choice:
   - `RG_VITA_PRO_GammaOS_Lite_v1.3.0_SDCARDINSTALL.img` (OC Lite)
   - `RG_VITA_PRO_GammaOS_Full_v1.3.0_SDCARDINSTALL.img` (OC Full)
   - `NO_OC_RG_VITA_PRO_GammaOS_Lite_v1.3.0_SDCARDINSTALL.img` (No OC Lite)
   - `NO_OC_RG_VITA_PRO_GammaOS_Full_v1.3.0_SDCARDINSTALL.img` (No OC Full)

### Step B: Burn the Image to SD Card
1. Use an imaging tool to write the chosen `.img` to your microSD card (this will erase the card):
   - **Rufus** (Windows)
   - **balenaEtcher** (Windows/macOS/Linux)
   - **Raspberry Pi Imager** (Windows/macOS/Linux)
   - **dd** (macOS/Linux, or Windows via WSL)
2. After writing completes, safely eject the SD card.

### Step C: Flash Internal Storage from SD Card
1. Insert the SD card into the RG Vita Pro.
2. Power on the device and let it flash the onboard internal storage automatically.
3. When flashing is finished, power off and remove the SD card.
4. You **do not** need the SD card anymore after installation (you can reuse it afterward).

Then proceed to **Initial Boot and Setup** below.

</details>

<details>
<summary>Initial Boot and Setup</summary>

1. Press the Power button once to reboot the device.  
2. The first boot into GammaOS Next can take 1 to 3 minutes and may appear to hang at the Anbernic logo. This is normal while Android optimizes the system.  
3. After boot completes:  
   - Follow the standard Android setup flow.  
   - The system will then run the GammaOS provisioning scripts (installing Daijisho, RetroArch, and other key components).  
4. When provisioning is done, you will land on the GammaOS Next home screen.

</details>

<details>
<summary>Troubleshooting Tips</summary>

- **SD card install does not start flashing**
  - Re-burn the image to the SD card and try again.
  - Try a different SD card (some cards are unreliable or incompatible).
  - Ensure you wrote the correct image (`*_SDCARDINSTALL.img`) and did not just copy the file onto the card.

- **Device stuck on boot logo, boot looping, or rebooting after flashing**
  - If you installed the **Overclocked** package and the device will not stay booted, re-install using the **No Overclock** package instead. Not every unit is stable at the factory overclock, and the No Overclock build runs at Rockchip stock clocks and voltages for wider hardware compatibility.
  - If you installed **Full** and performance is poor, re-install using **Lite**.
  - Re-burn the SD card image and flash again.

For persistent issues, open a GitHub Issue with your device model and exact build name.

</details>

<details>
<summary>Stock Firmware / Unbricking (Optional)</summary>

If your device fails to boot or you want to return to stock Anbernic Android, you can flash the factory image using the same SD card method:

1. Download the stock image:  
   - https://drive.google.com/file/d/1n6G0uHMieswiGG-kaHjA6-Io6Qq6ZnEF/view?usp=sharing
2. Write the stock image to a microSD card using the same imaging tool you would use for GammaOS (Rufus, balenaEtcher, Raspberry Pi Imager, or `dd`). This will erase the SD card contents.
3. Insert the SD card into the RG Vita Pro and power it on. The device will auto-flash internal storage back to stock.
4. When flashing finishes, power off, remove the SD card, and power the device back on. It will boot into the factory Anbernic Android.

</details>

## AYANEO Pocket Air Mini

<details>
<summary>Installation Video Guide</summary>

- _No video guide available at this time._

</details>

<details>
<summary>Prerequisites (Windows Only)</summary>

> **Note:** Installing GammaOS will wipe your device.
> **Note:** If you have flashed your device previously using this guide, your USB drivers are already installed. You can skip the driver installation step.

1. **GammaOS Next Release (AYANEO Pocket Air Mini)**
   - Download the firmware from the latest release:
     https://github.com/TheGammaSqueeze/GammaOSNext/releases/tag/v1.3.1-AYANEOPOCKETAIRMINI
   - The archive contains both Lite and Full builds. Choose the one that suits you:
     - **GammaOS Lite** (recommended) - no Google Services, best performance and battery life.
     - **GammaOS Full** - includes Google Services, useful for Play Store and streaming apps.
   - Download both parts of the firmware archive plus the tools:
     - `AYANEO_Pocket_Air_Mini_GammaOS_Next_v1.3.2.7z.001`
     - `AYANEO_Pocket_Air_Mini_GammaOS_Next_v1.3.2.7z.002`
     - `tools.zip`

2. **7-Zip**
   - Install 7-Zip (or another archive tool capable of extracting split archives).

3. **tools.zip**
   - Contains MediaTek USB drivers and SP Flash Tool. Download from the release assets.

</details>

<details>
<summary>Step 1: Install USB Drivers</summary>

> If you have flashed your device previously using this guide, your drivers should already be installed. You can skip this step.

1. Extract **tools.zip**.
2. Open the **MTK_USB_DRIVER** folder.
3. Run **Mediatek_Driver_Auto-Installer_5.1632.00.exe** to install MediaTek USB drivers.
4. Run **ADB-and-Fastboot++_v1.1.1.msi** to install ADB and Fastboot tools.
5. Restart your computer after installation completes.

</details>

<details>
<summary>Step 2: Prepare the Firmware Archive</summary>

1. Place both `.7z` parts in the same folder.
2. Right-click on the `.7z.001` file and choose "7-Zip -> Extract Here".
3. After extraction, you will have two folders:
   - `AYANEO_Pocket_Air_Mini_GammaOS_Next_Full_v1.3.2` - Full edition (with Google Services)
   - `AYANEO_Pocket_Air_Mini_GammaOS_Next_Lite_v1.3.2` - Lite edition (no Google Services)
4. Open the folder for the edition you want to flash.

</details>

<details>
<summary>Step 3 (Fresh Install): Flash the Firmware</summary>

> Use this if you are coming from **stock firmware** or any non-GammaOS ROM. **This will fully wipe the device.**

1. From the extracted **tools.zip**, open the **SP_Flash_Tool_v5.1924_Win** folder.
2. Run **flash_tool.exe**.
3. Click **"choose"** next to **Scatter-loading File** and select the **MT6785_Android_scatter.txt** file from your chosen firmware folder (Full or Lite).
4. The tool will load the partition list. Verify the images are loaded correctly.
5. In the dropdown menu (top-left), change from "Download Only" to **"Format All + Download"**.
6. **Turn off the AYANEO Pocket Air Mini completely.**
7. Click the **Download** button in SP Flash Tool.
8. **While the device is off**, connect the USB cable from your PC to the device. SP Flash Tool will detect the device automatically and begin flashing.
9. You will see a progress bar at the bottom. **Do not disconnect the USB cable or interrupt the process.**
10. When flashing completes, a green circle with **"Download OK"** will appear.
11. Disconnect the USB cable and power on the device.

</details>

<details>
<summary>Step 3 (Upgrading from a previous version): Update the Firmware</summary>

> Use this if you are **already running GammaOS Next** and want to update to a newer version **without losing your data**.

1. From the extracted **tools.zip**, open the **SP_Flash_Tool_v5.1924_Win** folder.
2. Run **flash_tool.exe**.
3. Click **"choose"** next to **Scatter-loading File** and select the **MT6785_Android_scatter.txt** file from your chosen firmware folder (Full or Lite). **Make sure you choose the same variant you already have installed** (Lite to Lite, Full to Full).
4. The tool will load the partition list. Verify the images are loaded correctly.
5. **Important:** ensure the dropdown menu (top-left) is set to **"Download Only"**. Do **NOT** select "Format All + Download" as that will wipe your data.
6. **Turn off the AYANEO Pocket Air Mini completely.**
7. Click the **Download** button in SP Flash Tool.
8. **While the device is off**, connect the USB cable from your PC to the device. SP Flash Tool will detect the device automatically and begin flashing.
9. You will see a progress bar at the bottom. **Do not disconnect the USB cable or interrupt the process.**
10. When flashing completes, a green circle with **"Download OK"** will appear.
11. Disconnect the USB cable and power on the device. First boot after the update may take a couple of minutes.

</details>

<details>
<summary>Step 4: Initial Setup</summary>

1. **First Boot** takes a bit longer (1 to 3 minutes). Be patient while Android sets up file systems and initial configurations. The screen may appear to hang on the boot logo - this is normal.
2. Follow the on-screen prompts to complete initial setup (fresh install only - upgrades will boot straight to your existing setup).
3. Once setup completes, you will land on the GammaOS Next home screen.

</details>

<details>
<summary>Troubleshooting Tips</summary>

- If SP Flash Tool fails to detect your device, verify:
  - USB drivers were installed correctly.
  - USB cable and port are functional.
  - The device is completely powered off before connecting.
- If the device does not boot into GammaOS Next after flashing:
  - Try re-flashing using Format All + Download mode.
  - Ensure you selected the correct scatter file.
- For any errors or unexpected behavior, post details on the GammaOS Next GitHub Issues page.

</details>

<details>
<summary>Stock Firmware (Optional)</summary>

Original stock firmware (AYANEO Pocket Air Mini):
- https://drive.google.com/file/d/1EueuMf8R8Q-VzJJpLYujaHnc7EGY5W-4/view

Flashed using the same SP Flash Tool process with the stock firmware's scatter file.

</details>
