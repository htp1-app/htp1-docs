# Seat Shaker

A seat shaker — also called a tactile transducer, ButtKicker, or bass shaker — is bolted to a chair
or to a riser under the seating. It turns low-frequency signal into motion you feel rather than
sound you hear. The HTP-1 generates a dedicated seat shaker signal with its own input source,
filtering, delay, gain, trim and PEQ, and routes it either to an XLR output or to the Mix Out RCA outputs.

![Seat Shaker page showing the output and content buttons, response chart, and PEQ table](images/ui-seat-shaker.jpg)

## Output

Choose where the seat shaker signal is sent.

| Option | What it does |
| --- | --- |
| Off | No seat shaker signal is generated. A standard stereo mixdown of the input signal is sent to the Mix Out. |
| Sub Out *n* | The seat shaker signal is routed to one of the XLR outputs. The number shown is the next available subwoofer slot. |
| Mix Out | The seat shaker signal is sent to the Mix Out. Both outputs carry the same signal. |
| Mix Out Diff | The seat shaker signal is sent to the Mix Out. The left and right outputs carry the same signal with inverted polarity. |

For **Mix Out Diff**, use a dual-RCA-to-XLR cable to connect both Mix Out jacks to one
balanced line input on the shaker amplifier. Use shielded twisted-pair cable with a short split at
the RCA end.

| XLR pin | Connect to |
| --- | --- |
| 1 (shield) | Either RCA outer contact (left shown) |
| 2 (hot) | Left RCA center pin |
| 3 (cold) | Right RCA center pin |

![The left and right RCA center wires twist together inside one shared shield and connect to XLR pins 2 and 3, respectively. The shield connects the left RCA outer contact to pin 1. The male XLR is shown from the solder side.](images/seat-shaker-mix-out-diff-wiring.svg)

Connect the shield to just one RCA outer contact. Use the pin numbers marked on the XLR
connector and keep the two RCA center pins separate.
If your amplifier has a single RCA input, select **Mix Out** and use either RCA jack.

!!! note
    When **Sub Out** is selected, that output is highlighted in yellow on the Speaker Map on the
    [Speakers](speaker-setup.md) page, so you can always see which physical output the seat shaker
    has claimed.

!!! note
    While Output is set to **Off**, every other control on this page is locked. The page still
    displays the settings it will use — the Content selection stays lit, for example — but nothing
    can be changed until an output other than Off is chosen.

## Mute

**Mute** silences the seat shaker without changing the Output selection, so you can quickly compare
how the system sounds with and without the seat shaker. It becomes available once an output other
than Off is chosen.

With **Mix Out** or **Mix Out Diff** selected, Main Mute also silences the seat shaker.
If **Mute** is on here, the seat shaker stays silent when you unmute the main outputs.

## Input Source

Choose what the seat shaker plays.

| Option | What it does |
| --- | --- |
| Downmix | The seat shaker receives a downmix of all input channels, including the LFE channel. |
| LFE Only | The seat shaker receives only the LFE channel. |
| Auto | The seat shaker receives the LFE signal when it is present, and automatically reverts to an all-channel mixdown when the source material has no dedicated LFE channel. |

## Response Chart

The chart on the page shows the seat shaker's frequency response in real time, combining the LPF
setting and the active PEQ bands. Use it to see the effect of a filter change before you feel it.

## Available Bands and PEQ

Choose how many PEQ bands are available: **4**, **8**, or **16**. Reducing the band count resets
any bands above the new count back to their default values, so the page asks you to confirm before
it does this.

Each band has the following controls:

| Column | Range | Notes |
| --- | --- | --- |
| Frequency | 10–150 Hz | Center or corner frequency of the band. |
| Gain | −20 to +12 dB | Hidden for filter types that have no gain (All Pass, LPF, HPF). |
| Q | 0.1–10 | Hidden for the All Pass 1st Order type. |
| Filter Type | PEQ, Low Shelf, High Shelf, All Pass 1st Order, All Pass 2nd Order, LPF, HPF | Changing type shows or hides the Gain and Q fields as needed. |
| Reset | — | Returns that single band to its default (50 Hz, 0 dB, Q 1, PEQ) and turns Bypass off. |
| Bypass | on/off | Turns off just that band and keeps its settings. Turn Bypass off to use or edit the band again. |

![Seat Shaker band 1 bypassed with its values retained and preset 1 marked as modified](images/ui-seat-shaker-bypass-crop.png)

Click the gear icon on a band's row, or **Show sliders** on a phone, to adjust the band
with sliders and step buttons.

!!! warning
    Large EQ boosts can cause digital clipping. Click **Show Peak Monitor** to check the level
    after adding gain to any band.

## Presets

Six preset slots store the seat shaker settings, including content, LPF, delay, LFE gain, trim,
loudness, polarity, band count and all PEQ bands with their **Bypass** settings.

- Select **Preset 1**–**6** to recall a stored setup. Switching to an empty slot loads the defaults.
- **Save** asks which of the six slots to save the current settings into.
- **Clear** asks you to confirm, then removes the saved data from the active preset and returns the
  page to defaults.

The active preset button turns yellow when your settings differ from the saved preset,
including when you change **Bypass**. Save any changes you want to keep before restarting.
At startup, the HTP-1 reloads the active preset. If the slot is empty, it keeps the current settings.

[Settings backups](configs.md#back-up-settings) preserve bypass settings for both the current
bands and saved presets. Older presets and backups without bypass settings load with **Bypass** off.

## LPF

Sets the low-pass filter corner frequency for the seat shaker, from 20 to 200 Hz. The default is
80 Hz. Use this to remove higher frequencies from the signal. The shaker cannot reproduce them effectively, and they can cause unwanted buzzing.

## Delay

Adds up to 50 ms of delay to the seat shaker channel, in addition to any speaker distance
compensation, so the tactile effect is aligned in time with the rest of the system. The default is
25 ms, which compensates for the processing latency introduced by Dirac Live.

## LFE Gain

Sets the gain applied to the LFE content feeding the shaker, from 0 to 12 dB in 0.5 dB steps. The
default is 10 dB: LFE is typically recorded 10 dB lower than the main channels, so it is boosted by
10 dB to match their level.

## Trim

Adjusts the overall level of the seat shaker signal, from −24 to +6 dB. The default is 0 dB.

## Loudness

**Loudness Included / Excluded** chooses whether loudness compensation is applied to the seat shaker
signal, boosting bass as volume decreases. It follows the settings configured on the
[Loudness](loudness.md) page.

## Polarity

**Polarity Normal / Inverted** inverts the polarity of the seat shaker signal — effectively the same
as swapping the input wires on your seat shaker.

## Peak Monitoring

Click **Show Peak Monitor** to watch the seat shaker signal level. The peak reading turns red
at or above 0 dBFS or when clipping is detected. Lower **Trim** to keep peaks below 0 dBFS.

**Clear Peak** resets only the peak shown on this page. Click **Hide Peak Monitor** to close
the meter.

## Setting Levels and Headroom

The XLR outputs combine analog and digital volume control. [Auto Headroom](volume-setup.md#auto-headroom)
includes Seat Shaker peaks when the shaker uses a **Sub Out**. With **Preserve Headroom** off,
available headroom decreases at higher master volumes and clipping may occur. Loudness and other
volume-dependent processing can also change peak readings.

The Seat Shaker signal on Mix Out RCA uses digital volume control and is excluded from Auto Headroom.
Check it at the loudest master-volume level you plan to use. Peak Monitor measures digital sample peaks, not analog output-stage
clipping.

!!! warning "Hearing safety"
    To protect your hearing and speakers, mute all speakers on [Calibration](calibration.md)
    before setting headroom for the Seat Shaker RCA outputs. Large EQ boosts can also cause
    clipping.
    See also [Safety](safety.md).
