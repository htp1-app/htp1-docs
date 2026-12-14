# Peak Monitor

Peak Monitor shows how close each channel is getting to clipping (the signal exceeds the available digital range and creates audible distortion), so you can set **Reserved digital headroom** by measurement instead of by ear. It does not measure RMS level or analog output voltage and does not determine **Reference Output Voltage** which is configured separately in [Volume Setup](volume-setup.md).

![Peak Monitor page in Table view](images/ui-peak-monitor.jpg)

<div id="turning-it-on"></div>

## Automatic Peak Monitoring

With **Auto Headroom** off, each open web interface tab monitors
peaks automatically while the HTP-1 is on. Monitoring continues when you leave the Peak Monitor page.

If a channel clips, a warning shows the channel and peak level. Click **Peak Monitor** in the
warning to open the meters.

![Clipping warning showing +3 dBFS on Left Front](images/ui-peak-warning-crop.png)

Click **Clear Peaks** in the warning or on the Peak Monitor page to clear the held peaks and
warning in that tab. Monitoring continues. Other tabs and the front panel keep their own readings.

Clear the peaks before replaying a scene or passage so earlier, louder peaks don't affect the reading.

The selector beside **Clear Peaks** controls peak-marker visibility in Bars view:

- **Peak hold** shows the held peak marker for each channel.
- **Over -1dBFS** shows markers only for peaks at or above −1 dBFS, including clipping indications.
- **No peak hold** hides the markers.

This selector changes the displayed markers, not peak measurement. Held peak values remain available
in the numeric readings until cleared.

With **Auto Headroom** on, Bars view still shows live levels, but the web interface no longer
holds peaks or shows the usual clipping warning. The **AUTO HR** indicator shows the reserve
and briefly turns red if a main output clips.

## Front Panel Display

While audio is playing, tap the waveform icon in the top-left corner of the front panel or press
the remote's **Red** button. The bottom of the display shows the highest peak in dBFS and its channel.

If a channel clips, the waveform icon and a strip along the bottom turn red even when the peak
reading is hidden. You can still open the reading after playback stops to see which channel clipped.

![Front panel showing the Peak Monitor level and channel](images/fp-peak-monitor.png)

Tap the icon or press **Red** again to hide the reading and clear the front panel's peak and warning.

With **Auto Headroom** on, the Default theme shows **HR** and the reserve in place of the waveform
icon. **HR** and the bottom strip briefly turn red if a main output clips. **Red** cannot open the
peak reading in this mode. Alternative themes retain the waveform icon and **Red** button function.

## Front Panel Level Meter

The front panel also offers a **Level Meter**, which shows live signal activity for the active
speaker channels. Unlike Peak Monitor, it displays changing levels rather than the highest peaks
held since the last reset.

Press the remote's **Green** button to show or hide the Level Meter, or tap the front panel while
the Level Meter is displayed to close it.

![Front-panel Level Meter showing live activity for the active channels, including Seat Shaker](images/fp-level-meter.png)

## Table and Bars Views

Switch between **Table** and **Bars** with the buttons above the meters.

Table view lists each active channel with its peak signal level in dBFS. A channel is shown in red
at or above 0 dBFS.

![Peak Monitor page in Bars view](images/ui-peak-monitor-bars.jpg)

Bars view shows live channel levels as vertical meters, with a scale from +6 to −84 dBFS. Numeric
readings show the highest measured peaks. When visible, peak markers are green below −1 dBFS, amber
from −1 dBFS to below 0 dBFS, and red at or above 0 dBFS or when clipping is detected.

Very brief transients may be missed by the meters.

If you have a seat shaker channel active, it appears alongside the speaker channels, set apart by a
divider and its own icon.

## Setting the Controls

To set **Reserved digital headroom** manually, turn off [Auto Headroom](volume-setup.md#auto-headroom). This clears the learned increase.

1. With Peak Monitor running and your loudest program material playing, lower **Reserved digital headroom** until clipping first appears.
2. Increase **Reserved digital headroom** step by step until the peaks stay below clipping.
3. Recheck at your normal loudest listening level and adjust again if needed.

Peak Monitor is a peak-level measurement, not an RMS measurement.

## If a Channel Clips

Clipping means the digital signal ran out of headroom and was cut off — you'll hear it as distortion
on loud passages. Ideally no signal should clip, that is, peak above 0 dB. If Peak Monitor shows a
channel clipping:

- With **Auto Headroom** off, increase **Reserved digital headroom** until clipping stops.

The control is on [Volume Setup](volume-setup.md). Play your loudest material while watching the
meters, and adjust until peaks land close to 0 dBFS without crossing it.

## Peak Monitor and Seat Shaker

The XLR outputs combine analog and digital volume control. With **Preserve Headroom** off,
available headroom decreases above the highest volume with full digital headroom.
Volume-dependent processing such as Loudness can affect peak readings.

For Seat Shaker on Mix Out RCA, check digital clipping at the loudest master-volume level you plan
to use. Peak Monitor does not detect analog output-stage clipping.

!!! warning "Hearing safety"
    Mute all speakers on [Calibration](calibration.md) before setting headroom for the Seat Shaker RCA outputs.

## Speaker Activity

Select **Speaker Activity** below **Peak Monitor** in the sidebar to see which speakers are
receiving a signal. The display starts when you open the page and stops when you leave.
Use the **Speaker Activity** switch to stop or restart it.

Each speaker lights up according to its peak level after processing, including upmixing.
The drawing uses typical speaker positions. It does not show the sound level at your seat.

![Speaker Activity in a saved User view with Both selected, showing a 7.1.2 layout and three Dolby Atmos objects](images/ui-speaker-activity-crop.png)

- **Speakers** shows output levels. Speakers light up green, turn yellow at −1 dBFS and red
  at 0 dBFS. Levels below −60 dBFS stay dark. If you use a Seat Shaker, the chair and floor
  beneath it light up with its level.
- **Objects** shows where the Dolby Atmos mix places sounds. Moving objects leave short
  trails, as shown by 4 and 7 above. A ring marks a stationary object, such as 2.
- **Both** shows the objects and speaker levels together. One object can play through
  several speakers. **Objects** and **Both** are available only when the HTP-1 receives
  Atmos object data.

Choose **Angled**, **Top** or **Rear**. Drag the room or use the arrow keys to rotate it.
Scroll, pinch or use **+** and **−** to zoom. To reopen the page at this angle and zoom,
turn on **Show Advanced Settings** and click **Save User View**. The **User** view
is saved in this browser.

With height speakers, use **Layer** to highlight **Bed** or **Heights**. You can also change
the room color, hide speaker names and position subwoofers in the drawing. Hiding the
advanced settings keeps your choices in effect.

Turn on **Show peak levels in dBFS** to see the highest levels since monitoring started.
**Clear Peaks** resets only the readings on this page. Use **Peak Monitor** to check for clipping.
