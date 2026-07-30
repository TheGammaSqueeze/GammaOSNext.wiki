## Allwinner A133P SD Card Devices (TrimUI Smart Pro / MagicX Zero28)

![Banner](images/allwinner-sd/banner.png)

GammaOS Next for Allwinner A133P devices boots and runs entirely from a microSD card, so it leaves the device's internal stock firmware untouched. You simply flash the image to a card, insert it, and boot. To go back to stock, remove the card.

This guide covers the supported Allwinner A133P SD card handhelds, currently the **TrimUI Smart Pro** and **MagicX Zero28**.

<details>
<summary>Features</summary>

- **Boot from SD card** (internal stock firmware is left untouched).
- **Preinstalled and preconfigured software**:
  - RetroArch
  - Daijisho launcher
  - MiXplorer (SD, FTP, LAN, Cloud, etc.)
- **Rooted**: Magisk support included.
- **Quick Settings menu**: Access with the power button.
- **Mouse emulation mode**: Triggered with Select + R1.
- **Control brightness** using the Home/Menu button + Right analog stick up/down.
- **Relaxed Scoped Storage**: Easier file access.

</details>

<details>
<summary>Prerequisites</summary>

1. **Patreon Password**
   - If you are a Patreon supporter, obtain the GammaOS Next password from the Patreon post itself (https://www.patreon.com/GammaOS). The release is locked behind that password until it goes public in 60 days.

2. **7-Zip**
   - Install 7-Zip (or another archive tool capable of extracting split archives). You will need it to combine and extract the `.7z.001 / .002` files, using the Patreon password.

3. **A quality microSD card**
   - A minimum of a **32GB A2-spec** microSD card is recommended.
   - Use cards with speeds similar to a [SanDisk Extreme (A2 for gaming)](https://shop.sandisk.com/en-gb/products/memory-cards/microsd-cards/sandisk-extreme-uhs-i-for-mobile-gaming-microsd?sku=SDSQXAH-064G-GN6GN) or [Samsung Pro Plus](https://www.samsung.com/uk/memory-storage/memory-card/memory-card-pro-plus-microsd-card-128gb-mb-md128sa-eu/).
   - **DO NOT USE AMAZON BASICS OR CHEAP BRANDS.** These are unreliable and may cause poor performance or boot failures.

![Recommended Card](images/allwinner-sd/recommended_card.png)

</details>

<details>
<summary>Method A: Static Image (64GB+ cards, easiest)</summary>

Use the `STATIC_64GB_GammaOS*` image if you have a 64GB or larger card. This is the simplest option.

1. Download the `STATIC_64GB_GammaOS*` `.xz` image from the release.
2. Flash it directly to your card using **RUFUS** or **Raspberry Pi Imager**. These tools can flash the `.xz` file without any extraction needed.
   - Alternatively, extract the `.xz` file and flash the full decompressed image using a tool like **dd**.
3. Insert the card into the device and power on.

</details>

<details>
<summary>Method B: PhoenixCard (Windows)</summary>

Use this method if you want the image to auto-expand to your card size.

1. Download the relevant device image parts (ending in `.001` and `.002`) from the release.
2. Extract them with 7-Zip using the password from Patreon. This produces the flashable image.
3. Flash using the attached **PhoenixCard** tool, using the following settings:

![PhoenixCard settings](images/allwinner-sd/phoenixcard_settings.png)

4. Once PhoenixCard finishes, remove the card, insert it into the device, and power on.

</details>

<details>
<summary>Method C: OpenixCard (Linux / Other)</summary>

1. Install **OpenixCard**: https://github.com/YuzukiTsuru/OpenixCard
2. Download the relevant `OpenixCard_` file from the release and extract it using the password from Patreon. You will have a subfolder called `GammaOS_Next_XXX.img.files`.
3. Edit the `GammaOS_Next_XXX.cfg` file inside the `GammaOS_Next_XXX.img.files/` folder, and change the size of the last partition (called `UDISK`) to match your SD card size minus 8GB.
4. Generate an image that can be used with dd or another tool:

   ```
   OpenixCard -p GammaOS_Next_XXX.img.files/
   ```

5. Your image will be in the `GammaOS_Next_XXX.img.files/` subfolder, called `GammaOS_Next_XXX.img`. Flash it to your card with dd, then insert it and power on.

</details>

<details>
<summary>First Boot</summary>

1. Insert the flashed microSD card and power on the device.
2. First boot takes longer (1 to 3 minutes) while Android sets up file systems and initial configuration. The screen may appear to hang on the boot logo, which is normal.
3. Follow the on-screen prompts to complete initial setup.
4. Once setup completes, you will land on the GammaOS Next home screen.

</details>

<details>
<summary>Add exFAT Support (optional)</summary>

exFAT support is not enabled by default. Enable it using the included `enable_exFAT.zip` in the release, and follow its readme:

1. Copy `exfat.ko`, `nls_utf8.ko`, `init.exfat.rc`, and `enableexfat.sh` to the Internal Storage (`/sdcard/`) of the device (use MTP in Power Menu > USB Options, or MiXplorer).
2. Run the following adb shell command from your PC:

   ```
   adb shell sh /sdcard/enableexfat.sh
   ```

3. exFAT support is now enabled. You only need to do this once.

</details>

<details>
<summary>Hide Android TV Status (optional)</summary>

Some apps like AM2R will not launch on Android TV. Install the `disableLeanback.zip` Magisk module and reboot to hide the Android TV status. Disable the Magisk module when you want to undo this change.

</details>

<details>
<summary>Known Issues</summary>

- exFAT support is not enabled by default (see the exFAT section above to enable it).
- Bluetooth is not functioning in this build for Allwinner devices.
- Keeping WiFi enabled during sleep will drain battery.
- TrimUI Brick support is not yet available and will come later.
- Headphone detection is currently not working; speakers will not mute when 3.5mm headphones are inserted (USB-C headphones are fine).
- Setting the brightness to lowest will not turn the screen on after resuming from sleep. Use the brightness shortcut and increase brightness using HOME/BACK + Right stick up (or volume up).
- On the TrimUI Smart Pro, if the USB cable is kept plugged in while the unit goes to sleep, the screen will be blank when you resume from sleep. The screen will come back on once the device is put back to sleep with USB disconnected for 30 seconds.
- No integration with LED controls or the Function Switch on the TSP. You can control the LEDs manually via adb shell by setting brightness to 255 for the LEDs populated under `/sys/class/leds/`.
- No vibration support at the moment.

</details>

<details>
<summary>Troubleshooting Tips</summary>

- If the device does not boot from the card:
  - Re-flash using a different tool (try the Static Image method).
  - Verify the card is genuine and meets the A2 speed recommendation.
  - Make sure the download and extraction completed without errors.
- To return to stock firmware, simply power off and remove the microSD card; the internal firmware is untouched.
- For any errors or unexpected behavior, post details on the GammaOS Next GitHub Issues page.

</details>

---

Thank you for using GammaOS Next! For updates and support, join our [Patreon](https://www.patreon.com/GammaOS).
