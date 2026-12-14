# Volume Setup

The HTP-1 uses a combination of analog and digital gain to implement the master volume. **Volume Setup** lets you configure the power-on volume, allowable volume range, **Reference Output Voltage**, and **Reserved digital headroom**, which together determine how the volume control behaves.

![Volume Setup showing Main analog output, Digital headroom and Master volume limits](images/ui-volume-setup.jpg)

<div id="power-on"></div>

## Startup Volume

Turn on **Show advanced settings** to reveal **Startup volume**.

**Power-on master volume** sets the master volume the HTP-1 uses when it turns on. Its underlying range is −100 to 0 dB.

When Zero Point is changed, Power-on master volume is shown using the same shifted scale as the main volume. Zero Point does not change the actual power-on level.

For example, with Zero Point set to −15 dB, an underlying Power-on master volume of −35 dB is displayed as −20 dB. After a restart, the HTP-1 returns to that same playback level and displays −20 dB.

The 0 dB underlying safety ceiling also shifts on the displayed scale. With a Zero Point of −15 dB, for example, the highest displayed Power-on master volume is +15 dB.

**Mix Out Power On Volume** sets the startup level for the Mix Out output. Its range is −100 to 0 dBFS. Mix Out uses its own independent volume scale and is not affected by Zero Point.

---

## Volume Limits

The **Minimum master volume** and **Maximum master volume** controls define the allowed range for the master volume, preventing the system from being turned down or up beyond limits you've chosen. Turn on **Show advanced settings** to see **Minimum master volume**.

| Control | Range | Default button |
|---|---|---|
| Minimum master volume | −100 to −60 dB | Resets to the factory minimum |
| Maximum master volume | −59 to +22 dB | Resets to the factory maximum |

These ranges refer to the underlying master-volume scale. When Zero Point is not 0 dB, the Minimum master volume and Maximum master volume controls are displayed on the shifted scale, just like the main volume and Power-on master volume. Changing Zero Point changes only the displayed values; it does not change the underlying limits or playback level.

Each **Default** button on this page is disabled while its setting is already at the default value.

---

## Reference Output Voltage

**Reference Output Voltage** defines the nominal balanced analog output voltage, in Vrms, produced by a **0 dBFS sine wave** at the HTP-1's **internal 0 dB Master Volume**. It is intended to match the HTP-1's output to your amplifier's input sensitivity—the input voltage required to drive the amplifier to full power.

This is a calibration reference only. Actual output depends on the program material and any processing such as Dirac Live, PEQ, trims, Loudness, bass management, and mixing.

| Control | Range | Default button |
|---|---|---|
| Reference Output Voltage | 0.1 to 4 Vrms | Resets to the factory value |

The HTP-1's balanced outputs are on XLR connectors.

![XLR output connector pinout](images/p46-2.jpg)

---

<div id="show-advanced-settings-and-peak-monitor"></div>

## Show Advanced Settings

Turn on **Show advanced settings** to see **Minimum master volume**, **Zero Point** and both startup volume controls.

![Advanced Volume Setup controls showing master volume limits, Zero Point and startup volumes](images/ui-volume-advanced.jpg)

### Zero Point

By default, the master volume is displayed using the HTP-1's standard volume scale. **Zero Point** applies an offset to that displayed value, allowing you to choose which listening level appears as **0 dB**.

This changes only the displayed volume. It does **not** change the actual playback level, underlying Master Volume, or the internal 0 dB reference point.

Zero Point ranges from −100 to +22 dB and includes a **Default** button.

Zero Point shifts the displayed master volume, power-on master volume and the minimum and maximum master volume settings. It leaves the Mix Out volume scale and digital headroom unchanged.

---

<div id="maximum-digital-headroom"></div>

## Reserved Digital Headroom

With **Auto Headroom** off, use **Reserved digital headroom** on the main Volume Setup page to set the maximum amount of digital headroom the HTP-1 attempts to preserve for DSP processing.

The highest master volume with full digital headroom depends on the configured reserve.

The full configured digital headroom remains available from the minimum volume up to this value. Above it, the HTP-1 gradually consumes the reserved headroom to allow higher playback levels.

In most systems, the default value provides a good balance between clipping protection and available analog gain.

| Control | Range | Default |
|---|---|---|
| Reserved digital headroom | 1 to 30 dB | 12 dB |

Use **Peak Monitor** to determine the smallest **Reserved digital headroom** value that avoids digital clipping. Lower values allow the HTP-1 to use more analog gain before it begins consuming digital headroom.

### Auto Headroom

Turn on **Auto Headroom** to let the HTP-1 increase the reserve when playback peaks require
more headroom. It starts with your manual setting and learns during playback, even with the web
interface closed. Quieter passages do not reduce the learned reserve. Auto Headroom is off by default.

**Reserved digital headroom** shows the total reserve and becomes read-only. **Last learned peak** identifies the
channel and peak level that triggered the most recent increase. In this example, a +3 dBFS peak
on Left Front raised the reserve from 12 to 15 dB.

![Volume Setup showing a 15 dB reserve, a +3 dBFS peak on Left Front and a master volume limit of −14 dB](images/ui-volume-auto-headroom-crop.png)

The HTP-1 keeps the learned reserve across restarts. Click **Reset** to clear the learned increase
and start again from your manual setting. Turning **Auto Headroom** off also clears the learned
increase and restores manual control.

If learning pauses, click **Reset** to resume. If peak monitoring is temporarily unavailable,
the HTP-1 keeps the last known settings.

!!! warning "Headroom limits"
    Auto Headroom responds to peaks after they occur. At high master volumes, the HTP-1 may
    be unable to reserve enough headroom. If you see **Digital headroom limit reached**, lower
    the master volume or turn on **Preserve Headroom**. If clipping continues at the 30 dB
    limit, check EQ boosts and channel levels.

### Preserve Headroom

**Preserve Headroom** limits master volume so the full reserve remains available. It works with
either manual or automatic headroom and is off by default. A lower maximum you set takes precedence.

If the limit drops below the current master volume, the HTP-1 lowers the volume. The limit also
applies at startup. In the example above, a 15 dB reserve limits master volume to −14 dB.

Turning on **Preserve Headroom** makes two more options available. Both are off by default.

- **Optimize output voltage** uses your saved **Reference Output Voltage** as the target at the
  highest volume with full headroom. The HTP-1 can raise the applied reference up to 4 Vrms.
  The page shows the applied reference separately. Your saved value stays unchanged.
  Turning off **Preserve Headroom** also turns off **Optimize output voltage**.
- **Display maximum master volume as 0 dB** adjusts **Zero Point** automatically so the highest
  allowed master volume reads **0 dB**. This changes only the displayed scale. To set a lower
  maximum, turn on **Show advanced settings** and enter the limit in **Set lower master volume
  limit (before Zero Point)** using the underlying scale.

If the HTP-1 reports that it could not confirm the optimized gain, check the output settings.
If it reports that the output remains muted after a failed gain change, use
**Device Settings → Danger Zone → Restart avController**.

---

## How the Volume Control Works

The HTP-1 automatically combines analog and digital gain to maximize dynamic range while minimizing the risk of digital clipping. The transition points depend on the configured **Reference Output Voltage** and **Reserved digital headroom**.

At lower listening levels, the HTP-1 keeps the full configured digital headroom available while adjusting playback level primarily through the analog stage. As the master volume rises above the threshold for full digital headroom, the reserved headroom is gradually consumed.

Above internal **0 dB**, the HTP-1 continues increasing analog gain when the configured **Reference Output Voltage** leaves sufficient analog output range. Once the analog gain reaches its limit, any remaining requested gain is applied digitally.

---

## Recommended Setup

1. Set **Reference Output Voltage** to match your amplifier's input sensitivity. If you're unsure, leave it at the default.
2. Leave **Reserved digital headroom** at **12 dB** initially.
3. Use **Peak Monitor** to determine whether additional digital headroom is required.

!!! tip
    With the default 12 dB reserve and both **Auto Headroom** and **Preserve Headroom** off, the highest volume with full digital headroom is −11 dB on the underlying scale. Set **Zero Point** to −11 dB to display this level as **0 dB**. Increasing the volume above displayed **0 dB** gradually reduces the available digital headroom and may cause clipping on very loud peaks.

---

## Peak Monitor

Open [Peak Monitor](peak-monitor.md) from the sidebar to check for digital clipping. With **Auto Headroom** off, peak monitoring starts automatically. With **Auto Headroom** on, the **AUTO HR** indicator shows the reserve and briefly turns red if a main output clips. Click it to open **Volume Setup**.

!!! tip
    With **Auto Headroom** off, play your loudest program material using your normal processing settings. Reduce **Reserved digital headroom** until clipping appears, then increase it step by step until clipping stops. Click **Clear Peaks** and replay the same passage after each adjustment.
