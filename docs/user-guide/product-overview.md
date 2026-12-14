# Product Overview

## Front Panel

![HTP-1 front panel](images/p11-1.jpg)

1. **LCD Display:** This 5" touchscreen displays the volume level, selected input, upmix selection, and various other system statuses. See [Front Panel Display](#front-panel-display) below for details.
2. **Power Button:** If the **Master Power Switch** on the rear panel is in the **ON** position, the front panel **Power Button** turns the unit on or puts it into standby. A blue LED illuminates the power button while the unit is powering on or powering off. The LED is extinguished when the unit reaches a stable state.
3. **Volume Knob:** Rotate the **Volume Knob** counterclockwise to decrease the volume level or clockwise to increase the volume level. During normal playback, the first volume step also clears Main Mute.
4. **IR Receiver:** The **IR Receiver** accepts infrared signals from the included **IR Remote Control**.

## Front Panel Display

![Front panel touchscreen controls](images/fp-main.png)

The touchscreen shows the current input, program format, volume, upmix selection, and other system status information, and doubles as a set of touch controls:

- **Help icon (top right):** Tap to open the Help screen, which shows network information and lets you reset the network connections. The icon turns red when no network connection is available.
- **Waveform icon (top left):** Tap to show the highest peak level and its channel. Tap again to clear the reading and any clipping warning. With Auto Headroom on, the Default theme shows **HR** and the reserve here. See [Peak Monitor](peak-monitor.md#front-panel-display) for details.
- **Input source display (top center):** Tap to show video input details. This area also shows if the signal generator is on. Tap twice to view detailed playback and processing information.
- **Master volume level (center):** Tap to mute the main outputs. Tap again to unmute. When muted, the display changes from white to red. The displayed value uses the Zero Point scale configured in [Volume Setup](volume-setup.md). Reference Output Voltage describes a 0 dBFS sine wave at internal 0 dB master volume; it is not a measurement of the current audio output.
- **Input format (middle left):** Tap to show more details.
- **Output format (middle right):** Tap to show more details.
- **Audio input details (bottom left):** Tap to show more information about the audio input. Tap twice to view detailed playback and processing information.
- **Audio output details (bottom right):** Tap to show more information about the audio output. Tap twice to view detailed playback and processing information.

The detailed playback and processing information also shows the selected Dirac Live **Filter Slot**.

The front panel also provides the network information needed for first-time setup and access to the web interface. See [Basic Setup](basic-setup.md) for details.

The remote's color buttons provide shortcuts to several front-panel functions. See [Remote Color Button Functions](reference.md#color-buttons-and-a-d-preset-buttons) for details.

## Rear Panel

![HTP-1 rear panel](images/p12-1.jpg)

1. **HDMI INPUTS:** Eight HDMI® inputs for connecting HDMI source devices. Each input supports 4K resolution and the HDMI 2.0b and HDCP™ 2.3 standards.
2. **ANALOG INPUTS:** Two pairs of RCA analog stereo jacks for connecting an analog stereo audio source.
3. **COAXIAL/OPTICAL DIGITAL INPUTS:** Three digital coaxial and three digital optical S/PDIF audio inputs for connecting digital audio sources. All six inputs are active and can be independently selected.
4. **AES/EBU DIGITAL INPUT:** Three-pin XLR jack for connecting an audio device that outputs an AES/EBU (aka AES3) digital audio signal.
5. **MIX OUT:** One pair of RCA analog stereo jacks for connecting a stereo amplifier or powered speakers. The main signal is mixed down to a stereo signal. When used for Zone 2, Mix Out has its own volume and power-on volume, independent of the main outputs, set from the Home page and the Volume Setup page. Mix Out can also carry the Seat Shaker signal instead, in normal or differential mode.
6. **TRIGGER INPUT:** A 3.5mm trigger input turns the HTP-1 on when a 12V signal is applied. The HTP-1 will go into standby mode when the trigger signal is removed. Note that the **Master Power Switch** on the rear panel must be in the **ON** position for the trigger signal to turn the HTP-1 on.
7. **TRIGGER OUTPUTS:** Four 3.5mm jacks send a 12V trigger signal when the HTP-1 is powered on. These triggers are typically used to power on the power amplifiers. Each trigger can be set not to switch on automatically, or to switch on after a delay; see [Amplifier Triggers](device-settings.md#amplifier-triggers).
8. **HDMI OUTPUTS:** Two HDMI® outputs for connecting HDMI displays. The "HDMI 1" output supports the Audio Return Channel (ARC)/Extended Audio Return Channel (eARC) HDMI features, which receive audio signals from the connected display. This is necessary if you are going to stream video from an app on your TV or if you are receiving over-the-air television broadcasts using an HD antenna. The **System Status** page reports eARC connection status if you need to troubleshoot this link.
9. **USB AUDIO:** A USB Type-B jack for streaming audio from a connected computer.
10. **SYSTEM RECOVERY:** Mini SD card slot used by the factory for production purposes only. A factory restore procedure is available using this.
11. **ETHERNET/SERVICE:** An RJ45 jack for making a wired connection to an existing Ethernet network. The USB port is for performing service at the factory.
12. **ANTENNA:** An SMA connector for attaching the included Bluetooth®/Wi-Fi® Antenna.
13. **MAIN OUTPUTS:** Sixteen balanced XLR jacks for connecting external power amplifiers. The channel labels silkscreened on the back panel are supplemented by the **Speaker Map** on the Speakers page of the web interface, which shows the current mapping for your speaker configuration.
14. **GND:** Screw terminal for making a ground connection to the chassis.
15. **POWER SECTION:** The **POWER SECTION** contains the **Master Power Switch**, the IEC **Power Connector** for attaching the included **AC Power Cord**, and a **Fuse Holder**. Always disconnect the power cord from the power source before replacing the fuse, and replace the fuse with the same type.

!!! tip
    To assure a completely clean reboot, allow the HTP-1 to be powered down for 15 seconds before powering on again via the master power switch.

## Remote Control

![IR remote control](images/p16-1.jpg)

1. **POWER:** Press the **POWER** button to turn the unit on or to put it into standby mode.
2. **USER INPUTS:** Press the number buttons to select individual inputs. The numbers map to the visible inputs, from left to right, on the web interface Home page. Press the **LAST** button to select the last input used.
3. **INFO:** Press the **INFO** button once for playback details and twice for audio processing status.
4. **COLORS:** **Red** shows or clears the front-panel peak reading when available, **Green** toggles the live Level Meter, and **Yellow** shows detailed audio processing information. **Blue** resets the HDMI subsystem. See [Remote Color Button Functions](reference.md#color-buttons-and-a-d-preset-buttons).
5. **HDMI+:** Press the **HDMI+** button to cycle forward through the eight HDMI® inputs as well as the TV input. When using this button the interface will display the HDMI input that will be selected after a short timeout period expires (about 3 seconds). This allows the user to rotate through the input options without actually changing the input (which can slow things down). This delayed input change only applies to this button, not any of the other + buttons.
6. **SURROUND MODES:** Press the buttons to select the **NATIVE**, **DTS**®, **DIRECT**, **DOLBY**®, or **AURO-3D**® surround modes.
7. **SPDIF+:** Press the **SPDIF+** button to cycle forward through the digital audio inputs. The cycle order is **COAXIAL 1**, **COAXIAL 2**, **COAXIAL 3**, **OPTICAL 1**, **OPTICAL 2**, **OPTICAL 3**, and **AES/EBU**.
8. **MASTER:** Press the **+** button to increase the **MASTER** volume level or press the **-** button to decrease the **MASTER** volume level. Hold either button to change the volume in steady 1 dB steps. During normal playback, the first volume step also clears Main Mute.
9. **LETTERS:** The **A**, **B**, **C**, and **D** buttons run whatever is assigned to those slots on the **Macros** page.
10. **DIRAC:** Press the **DIRAC** button to cycle Dirac Live through Off → On → Bypass → Off.
11. **NIGHT:** Pressing the **NIGHT** button rotates between off, auto, and on. Night mode is designed for low volume movie viewing. See more details under *Audio Features*.
12. **LOUD:** Press the **LOUD** button to enable or disable Loudness mode, which boosts low and high frequencies for low volume music listening. This is described in more detail under *Audio Features*.
13. **BT PAIR:** Press the **BT PAIR** button to initiate Bluetooth® pairing.
14. **DIM:** Press the **DIM** button to cycle through several brightness levels for the front panel LCD display. When the display is set to its lowest level (off), the screen will briefly brighten to show changes in volume and other recognized remote commands.
15. **STRM+:** Press the **STRM+** button to cycle through the **Roon**®, **Bluetooth**®, and **USB** streaming inputs.
16. **ANALOG+:** Press the **ANALOG+** button to toggle between the two analog audio inputs.
17. **DIALOG:** Press the **+** button to increase the **DIALOG** volume level or press the **-** button to decrease the **DIALOG** volume level.
18. **MUTE:** Press the **MUTE** button to mute or unmute the main outputs. A Seat Shaker on [Mix Out](home-page.md#mix-out-volume) follows Main Mute. Zone 2 keeps its own mute setting.
19. **NUMBERS:** The preset **1**, **2**, **3**, and **4** buttons run whatever is assigned to those slots on the **Macros** page.

## Web Interface

The web interface is where you configure the HTP-1 and where day-to-day control happens from a phone, tablet, or computer. Reach it by typing `http://` followed by the HTP-1's IP address into a browser's address bar — for example, `http://192.168.1.101/`. The front panel display shows the current IP address (tap the Help icon in the top right). Some browsers default to `https://`, which will not work; type `http://` explicitly. Bookmark the main `http://<your-htp1-ip>/` address rather than an individual settings page, and use the web interface’s navigation to open settings.

![HTP-1 web interface Home page](images/ui-home.jpg)

### Home Page

The Home page is what you land on, and what most day-to-day control happens from:

- In desktop mode, the top-left and top-right corners can show the current input name or the unit name, as chosen on Personalize.
- **Program Format** and **Listening Format** status cards report the incoming and actual decoded formats. A **Video** status card can also appear here, if enabled on Personalize.
- The **Volume** readout sits in the center, with tap targets on either side to step it up or down. If you enable **Mix Out volume** in Personalize, a second **Mix Out Volume** control appears below it.
- **Input Select** and **Upmix Select** button rows choose the active input and upmix mode. Use **Show on Home** on the [Inputs](inputs.md) and [Upmix](upmix.md) pages to choose which buttons appear.
- The **Sound Controls** section holds the buttons chosen on Personalize, such as **Dirac Live** (a three-state on / bypass / off control), **PEQ**, **Loudness**, **Dialog Enhance**, and **Night** (off / auto / on). See [Sound Controls](home-page.md#sound-controls) for the full list.
- The **Dirac Live Slot Select** row shows the slots you enable in [Personalize](personalize.md#calibration-slot-buttons), including uncalibrated slots.
- Rows of **macro** buttons can also appear here, if you have set any up.

You may also see transient banners across the top of the screen — for example when the signal generator is left on, a macro is recording, or a Dirac Live calibration is in progress — reminding you that something is active elsewhere in the system.

### Settings

Click the **gear** icon (labeled **Settings**) in the top-left corner of the Home page to open the settings area. It replaces the Home page with a **sidebar** down the left side and the selected settings page on the right. The sidebar lists **Home** at the top, then settings and other pages organized by task, with **Power Off** at the bottom:

| Group | Pages |
|---|---|
| Speakers & audio | Speakers, Calibration, Channel Levels, Signal Generator, PEQ, Seat Shaker, Bass EQ, Tone Control, Loudness, Upmix |
| Setup | Inputs, Network, Macros, Personalize, Volume Setup, Device Settings |
| Monitoring | Peak Monitor, [Speaker Activity](peak-monitor.md#speaker-activity) |
| Optional features | [Addons](addons.md) |
| Status & help | System Status, Help |

Once you are inside settings, a small line of text at the top of the screen — `<volume> dB · <input> · <upmix>` — shows current status and links back to Home. A row of **shortcut icons** also sits in the top-right corner; which pages appear there is chosen on the Personalize page, so you can jump straight to the pages you use most.

### System Status, Help and Power

![Help page showing the full sidebar and page-by-page help sections](images/ui-help.jpg)

The **?** button in the top-right corner of every page opens Help for the current page in a side panel without leaving your settings. To browse all Help topics, select **Help** in the settings sidebar.

The **i** button opens **System Status**, which displays the software version, release notes, and update history. It is also the place from which you can check for and install system software updates.

The **power** button opens a confirmation dialog that lets you put the unit into standby, restart it, or power it off completely.
