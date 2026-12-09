# 📱 Lava S91 Tablet — Setup & Customization Guide

A step-by-step guide to resetting, setting up, and customizing the Lava S91 tablet. This guide covers factory reset, entering Safe Mode before initial setup, disabling the Google Play Store, enabling Developer Options, installing Aurora Store, and changing your wallpaper.

<p align="center">
  <img src="https://img.shields.io/badge/Device-Lava%20S91-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Android-Tablet-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Alternative%20Store-Aurora%20Store-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/Status-Tested-success?style=flat-square" />
  <img src="https://img.shields.io/badge/License-MIT-pink?style=flat-square" />
</p>

---

> [!WARNING]
> **Read before proceeding**
>
> These instructions were tested on one Lava S91 tablet. Results may vary depending on firmware and Android version. Follow this guide at your own risk.
>
> Only modify devices you own or have permission to administer. If your tablet was issued by an organization, consult its administrator before resetting or changing its configuration.

## 📋 What You'll Accomplish

- Perform a factory reset.
- Boot into Safe Mode before initial Android setup.
- Complete the initial Android setup while in Safe Mode.
- Disable the Google Play Store.
- Enable Developer Options and USB Debugging.
- Restart into normal Android mode.
- Install Aurora Store.
- Customize your wallpaper.

---

## 1. 🔄 Factory Reset

First, we'll perform a clean factory reset.

1. Completely power off the tablet.
2. Press and hold **Volume Up + Power** simultaneously.
3. Once the Lava logo appears, remove finger from power button **keep pressing and holding the Volume up button** until the boot mode menu appears.

   The **Select Boot Mode** screen lists *Recovery Mode*, *Fastboot Mode* and *Normal Boot*. Press **Volume Up** to move the arrow (`<<<==`) to **Recovery Mode**, then press **Volume Down** to confirm.

   ![Select Boot Mode screen](screenshots/01-select-boot-mode.png)

4. The **Android Recovery** screen will appear. Use the volume buttons to navigate:
   - **Volume Up / Down:** Navigate.
   - **Power:** Select.

   ![Android Recovery menu](screenshots/02-android-recovery-menu.png)

5. Select **Wipe data / Factory reset** (the wording may differ).

   ![Wipe data / factory reset highlighted](screenshots/03-wipe-data-factory-reset.png)

6. Confirm the operation.
7. Once completed, select **Reboot system now**.

   ![Reboot system now highlighted in Android Recovery](screenshots/02-android-recovery-menu.png)

The tablet will restart.

> [!CAUTION]
> A factory reset permanently erases locally stored data. Back up anything important beforehand. It may also trigger Factory Reset Protection (FRP), requiring the previously associated Google account.

## 2. 🛡️ Boot into Safe Mode

> [!IMPORTANT]
> **Enter Safe Mode before starting the initial Android setup.**
>
> Do not complete the initial setup in normal mode. We need to enter Safe Mode first.

After the factory reset and first reboot:

1. Wait for the tablet to start.
2. Press and hold the **Power button** until the power menu appears.

   ![Power menu with Emergency, Power off and Restart](screenshots/04-power-menu.png)

3. You should see options such as:
   - Emergency
   - Restart
   - Power off
4. **Press and hold the Restart option** on the screen.

   ![Press and hold Restart in the power menu](screenshots/04-power-menu.png)

5. A confirmation message should appear asking whether you want to reboot into Safe Mode.

   ![Reboot to safe mode prompt](screenshots/05-reboot-to-safe-mode-prompt.png)

6. Tap **OK**.
7. Wait for the tablet to restart.

**Verify Safe Mode:**

Look at the bottom-left corner of the screen.

You should see:

`Safe mode`

![Safe mode label in the bottom-left corner of the Hello screen](screenshots/06-safe-mode-hello-screen.png)

If this label is visible, you've successfully entered Safe Mode.

## 3. 🚀 Initial Android Setup (Safe Mode)

Now that the tablet is running in Safe Mode, complete the initial Android setup.

1. Tap **Start** on the welcome screen.

   ![Hello welcome screen with the Start button](screenshots/06-safe-mode-hello-screen.png)

2. Follow the initial setup instructions.
3. Connect to your Wi-Fi network or mobile hotspot when requested.
4. Continue through the setup screens.
5. Complete the setup and wait until the home screen appears.

> [!IMPORTANT]
> **The moment you reach the home screen, immediately turn OFF Wi-Fi!**
>
> 1. Swipe down from the top of the screen.
> 2. Open Quick Settings.
> 3. Turn off Wi-Fi.
>
> Do this as quickly as possible to prevent unnecessary background downloads.

## 4. 📴 Disable Google Play Store

**Do this immediately after turning off Wi-Fi. Don't delay this step.**

1. Open the app drawer.
2. Locate **Google Play Store**.
3. Long-press its icon.
4. Select **App info**.
5. Tap **Disable** or **Disable app**, if available.
6. Confirm your selection.

**Verify that it worked:**

1. Open Settings.
2. Navigate to **Apps → See all apps → Google Play Store**.
3. Check the available button.

If it displays **Enable**, the Play Store is currently disabled. It should look like this:

![Google Play Store app info showing the Enable button, meaning it is disabled](screenshots/07-play-store-disabled.png)

> [!TIP]
> Complete this step as quickly as possible after reaching the home screen. Keep Wi-Fi turned off while configuring the tablet.

> [!NOTE]
> Safe Mode temporarily disables third-party applications. Disabling the Play Store does not remove Google Play Services, organizational device management, or guarantee that applications cannot be installed through other mechanisms.

## 5. ⚙️ Enable Developer Options & USB Debugging

After successfully disabling the Play Store, you can configure Developer Options.

**Enable Developer Options:**

1. Open Settings.
2. Navigate to **About tablet**.
3. Locate **Build number**.
4. Tap Build number repeatedly (usually seven times).
5. Enter your PIN or password if requested.
6. Wait for the confirmation that Developer Options are enabled.

**Enable USB Debugging (Optional):**

1. Return to Settings.
2. Open **System → Developer options** (the location may vary).
3. Find **USB debugging**.
4. Turn it on.
5. Confirm the prompt.

USB Debugging allows you to connect the tablet to a computer using ADB.

> [!TIP]
> Only enable USB Debugging when needed. Avoid authorizing unfamiliar computers and disable it when you're finished.

## 6. 🔁 Restart the Tablet

Once you've finished configuring everything:

1. Press and hold the Power button.
2. Select Restart.

   ![Restart option in the power menu](screenshots/04-power-menu.png)

3. Allow Android to boot normally.

The tablet should now exit Safe Mode.

Check that the **Safe mode** label is no longer visible in the bottom-left corner.

You're ready to install your applications!

## 7. 📦 Install Aurora Store

Aurora Store is an alternative client for accessing applications available through Google Play.

**Installation:**

1. Open Chrome or another browser.

2. Visit the official Aurora Store project:

   [https://auroraoss.com/](https://auroraoss.com/)

3. Download the latest available APK from an official source.

4. Open the downloaded APK.

5. If prompted, allow your browser to install unknown applications.

6. Complete the installation.

7. Open Aurora Store.

8. Select **Anonymous** sign-in if you don't want to sign in with a Google account.

You can now browse and download supported applications through Aurora Store.

> [!IMPORTANT]
> Aurora Store is not a complete replacement for Google Play Services. Some applications may require Google Play Services, Google account authentication, licensed purchases, or other Google components to function correctly.

## 8. 🖼️ Change the Wallpaper

Let's personalize the tablet.

1. Open your Photos or Gallery application.
2. Select the image you want to use.
3. Open the image options.
4. Navigate to **Wallpaper & style** or **Set as wallpaper**.
5. Select **Change wallpaper** if prompted.
6. Choose **By photos**.
7. Select your preferred image.
8. Preview and adjust it.
9. Choose one of the following:
   - Home screen
   - Lock screen
   - Home screen and lock screen

That's it! Your wallpaper is now customized.

---

## ⚠️ Important Disclaimers

**1. Data Loss**

Factory resetting permanently deletes locally stored data. Always back up important files before proceeding.

**2. Google Play Store**

Disabling the Play Store does not disable Google Play Services or remove organizational device management. It also does not guarantee that applications cannot be installed through other methods.

**3. Aurora Store Limitations**

Aurora Store does not provide every feature of the official Play Store. Paid applications, certain Google-dependent applications, and some account-based services may not work as expected.

**4. Developer Options**

Developer Options and USB Debugging are advanced Android features. Incorrect use can affect device security and stability.

**5. Device Authorization**

Only follow these instructions on a device you own or are authorized to modify. Do not use them to evade school, workplace, or government device-management policies.

**6. No Warranty**

This guide is provided for educational purposes. Firmware updates, Android versions, and manufacturer changes may affect the steps described here. There is no guarantee that every procedure will work on every Lava S91 tablet.

---

## ❤️ Credits

Guide written and maintained by the community.

If you find an incorrect step or have a suggestion, feel free to open an issue or contribute an improvement.
