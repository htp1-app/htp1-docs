# Backup and Restore

The **Settings Backup and Restore** section of [Device Settings](device-settings.md) lets you save
supported HTP-1 settings and installed Dirac Live filters to a file. You can preview the changes
before restoring a backup.

![Settings Backup and Restore with the Back up settings and Restore settings buttons](images/ui-settings-backup-crop.png)

<div id="export"></div>

## Back Up Settings

Click **Back up settings** to download a JSON file containing your backup. The filename includes
the date. If any settings are omitted, they are listed below the buttons.

The backup includes speaker layouts and crossovers, manual PEQ, calibration settings, Channel Levels,
Seat Shaker settings and presets, input preferences, volume settings, amplifier triggers, macros and
personalization settings.

Network settings, installed add-ons and their settings, browser preferences and the currently applied
Bass EQ filter are excluded. The backup saves your manual headroom setting but excludes
Auto Headroom settings and learned values.

!!! tip
    Back up your settings before any major change — a firmware update, a factory reset, or a big change
    to your speaker layout or calibrations. Create a new backup after updating the firmware or changing
    your speaker layout.

!!! warning "Dirac Live filter backup and restore"
    The backup includes all six Dirac Live filter slots for the current speaker layout. A backup
    containing Dirac Live filters can only be restored on the same HTP-1 with the same firmware build,
    speaker layout and output mapping.

    Restoring filters replaces the entire set for that layout. Slots that were empty when the backup
    was created will be cleared.

    Keep your Dirac Live project files separately. They are not included in the backup.

<div id="import"></div>

## Restore Settings

Click **Restore settings** and select a previously saved JSON backup file. The HTP-1 compares the
backup with your current settings and displays a preview of the changes.

The preview shows the current and backed-up values for each setting that differs. Larger lists are
grouped by category. Settings that cannot be restored are listed separately.

Individual changes cannot be selected. Nothing is changed until you confirm.

![Restore settings preview comparing the current HDMI 1 label and lip-sync delay with the values in the backup](images/ui-restore-settings-preview.png)

Review the changes and click **Apply settings** to proceed. If some settings cannot be restored,
click **Restore compatible settings** to apply the remaining changes. Review and confirm any warnings
that appear.

If a Bass EQ filter is active, the preview warns you before clearing it. Clearing the filter
switches PEQ off only if all remaining bands are neutral, including the saved settings of
bypassed bands. See [Clearing a Filter](bass-eq.md#clearing-a-filter).

If the speaker layout needs to change, the HTP-1 temporarily interrupts audio while applying and
verifying the new layout. You may then be asked to review and confirm the remaining changes.

If the backup matches your current settings, the dialog displays **No settings to change.** Click
**Done** to close it.

Check that you selected the intended file, particularly when importing settings from another unit
or speaker layout.

### Restoring Dirac Live Filters

If the Dirac Live filters in the backup differ from those installed on the HTP-1, the preview shows
which filters will be added or replaced and which slots will be cleared.

![Restore settings preview showing a Dirac Live filter replacement in slot 1, an addition in slot 2 and a cleared slot 3](images/ui-restore-installed-filters.png)

Close the Dirac Live app, review the changes and click **Restore installed filters**. Confirm when
prompted. Audio is temporarily interrupted during the restore.

Once the filters have been restored, review and confirm any remaining settings changes.

!!! warning "If the selected slot is cleared"
    If the restore clears the currently selected slot, that slot remains selected and Dirac Live
    switches off. Both the main outputs and Mix Out remain muted.

    Review the restored filters on the [Calibration](calibration.md) page. Then tap each volume
    readout on the [Home](home-page.md) page to unmute the corresponding output.

!!! warning "If a filter restore fails"
    If the HTP-1 successfully recovers the original filters, audio remains muted. Review the filters
    before unmuting. Preview the backup again before retrying.

    If the HTP-1 cannot verify recovery, audio remains muted. Keep the recovery copy and
    [contact support](maintenance.md#support).

### Restoring Older Configuration Files

**Restore settings** also accepts compatible configuration files exported by earlier firmware
versions. The preview lists the supported settings and identifies any settings that cannot be
restored.

Settings missing from an older file retain their current values. Restoring an older configuration
file leaves installed Dirac Live filters unchanged.
