# Set up Labify with the Streamlabs Helper

> The latest version of this guide is at **[qaemdev.com/guides/labify-setup](https://qaemdev.com/guides/labify-setup)**.

Labify puts Streamlabs Desktop on your XENEON EDGE: your scenes at a tap, the audio mixer, buttons for going live, recording and the replay buffer, your stream's health, and a live preview of your stream. With the Streamlabs Helper, a free app for your PC, Labify connects to Streamlabs with no token to copy and nothing to turn on in Streamlabs. The helper can also open Streamlabs for you, and it adds the live preview.

Widgets you imported before the helpers came out may still say **Qaem Hub** in their messages; they mean this helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE with iCUE 5.49 or newer, on Windows.**
> - **Streamlabs Desktop** on this PC.
> - **The Streamlabs Helper**, QaemDev's free helper app. Step 1 installs it. Without it, you turn on third party connections in Streamlabs and paste its API token into the widget, and there's no live preview.

## Step 1: Install the Streamlabs Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. Do the same for a "… Module" app from qaemdev.com. The installer refuses to run while either is installed.
2. Download the latest **Streamlabs Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/streamlabs-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

The helper starts with Windows and runs in the background, with no window and no tray icon: open **Streamlabs Helper** from the Start menu to see whether it's running, reset the widgets you allowed, or quit it.

If you used Labify before, your settings and allowed widgets carry over: they live in `%LOCALAPPDATA%\QaemHub\data\streamlabs`, and the helper uses the same folder.

## Step 2: Get and import the widget

1. Get the `.icuewidget` file from Labify's listing on the Elgato Marketplace.
2. Double-click the file. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel for your EDGE, use the **+** button and choose the file.

## Step 3: Place it and pick its Widget type

Drag **Labify** onto a screen area of your EDGE. In the widget's settings beside the layout, pick a **Widget type**: **Everything**, **Preview**, **Scenes**, **Buttons**, **Mixer** or **Status**.

Add the widget more than once to give each copy its own job. Copies share one connection to Streamlabs, and each keeps its own settings, colours and text size.

## Step 4: Start Streamlabs Desktop

Open Streamlabs Desktop, or let the widget open it through the helper. The widget connects as soon as Streamlabs is running.

## Step 5: Allow the widget

The first time the widget connects, a small window from the Streamlabs Helper asks whether **Labify** may use it, with a 4-digit code. The widget shows its code too.

1. Check that the two codes match.
2. Click **Allow**.

You do this once: copies of the same widget share the approval.

> **iCUE 5.51 and newer**
>
> If iCUE asks, allow the widget to reach `127.0.0.1` under **Settings → Widget Access** in iCUE. That's the Streamlabs Helper and Streamlabs on your own PC. For Streamlabs on another PC, allow that address too.

## Good to know

- **Going live, ending a stream and starting or stopping a recording** need a hold or a second tap, so a stray touch never ends your stream.
- **The live preview** comes from a Streamlabs projector window, at the frame rate you pick. It pauses when nobody is looking, and needs the helper.
- **Privacy.** Labify talks only to the helper and Streamlabs on your own PC, or to the address you enter. Nothing is sent anywhere else, and it never reads your stream key.

## Troubleshooting

### "Qaem Hub isn't answering" or "Qaem Hub isn't connected"

The Streamlabs Helper isn't running. Open **Streamlabs Helper** from the Start menu to start it. If it isn't installed, install it as in Step 1.

### "Labify isn't allowed. Reset it in Qaem Hub to be asked again."

The widget was denied in the helper's window. Open **Streamlabs Helper** from the Start menu and reset the allowed widgets, so the widget asks again. Then click **Allow**.

### "Qaem Hub lost Streamlabs Desktop."

Streamlabs Desktop closed or stopped answering. Start it again, or tap the widget's button to have the helper open it.

### Streamlabs isn't installed

The helper couldn't find Streamlabs Desktop on this PC. Install it, then open it once.

Streamlabs and Streamlabs Desktop are trademarks of their owner. Labify is an independent product, not affiliated with or endorsed by Streamlabs.
