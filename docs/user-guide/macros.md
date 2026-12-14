# Macros

A macro is a sequence of commands that you can play back with one button.
Instead of changing several settings by hand every time you sit down to watch a movie, record
those changes once as a macro, then run it from the remote, the Home page, or an input.

![Macros page showing the remote button accordion and Additional Macros](images/ui-macros.jpg)

## Remote Button Macros

The HTP-1 has 8 macro slots tied to physical remote buttons: **CMD A**, **CMD B**, **CMD C**,
**CMD D**, **Preset 1**, **Preset 2**, **Preset 3**, and **Preset 4**. Each slot has its own
editor, shown as a row in the Remote Buttons accordion.

### Recording a Macro

Only one remote-button editor is open at a time.

1. Open the editor for the slot you want to use and turn on **Record**.
2. With Record on, change the settings you want to record using the physical remote or the WebUI.
3. Turn **Record** off.

Recording appends commands to the macro's existing list. Review the commands, then press **Save** to
store the list. Stopping recording alone does not save it.

The macro header shows **Unsaved** when the name or command list differs from the saved version and
**Invalid code** when the code editor contains invalid syntax. **Save** is unavailable while the code
is invalid.

Each change you make while recording is added to the macro as a command. The editor lists the
recorded commands in order, with the number of commands recorded so far. Drag a command or use
the up and down arrows to reorder it. You can delete any command you didn't mean to record.

### Naming a Macro

Give the macro a name in the **Macro Name** field. This name is what appears on its button
wherever the macro is shown — on the remote-triggered slot, on the Home page, and on the
Inputs page.

Press **Save** to store the name and commands together, or **Clear All Commands** to empty the macro and start
over. After **Clear All Commands**, select **Save** to store the empty sequence.

## Additional Macros

Beyond the eight remote-button slots, you can create more macros in **Additional Macros**. These have
no dedicated physical remote button. They can be added to the Home page through
[Personalize](personalize.md#macro-buttons) or assigned to an input through [Inputs](inputs.md#run-macro).
Macros containing remote actions run only from Home.

Press **Create New Macro** to add one. Each additional macro can also be deleted from its
editor.

If the page reports an unsupported saved format, creating and editing additional macros is disabled
to protect the saved data. Before attempting a migration, use **Download Logs** on the
**Device Settings** page to save a copy of your full configuration. See
[Downloading Logs](maintenance.md#downloading-logs).

### Adding Remote Actions

In **Additional Macros**, you can use a remote action on its own or combine it with recorded
setting changes. Use **Record** for the settings and add the remote actions separately.

1. Open an additional macro and enter a **Macro Name**.
2. Under **Remote action**, choose **Red / Peak Monitor**, **Green / Level Meter**,
   **Yellow / Processing Info** or **Blue / Reset HDMI**.
3. Press **Add Remote Action** to append it to the command list.
4. Drag the commands or use the up and down arrows to put them in the order you want them to run.
5. Press **Save**.
6. In [Personalize](personalize.md#macro-buttons), turn on the macro under **Macro buttons**.
   Tap its button on the Home page to run it.

![Additional macro with a recorded HDMI 2 input change followed by Green / Level Meter](images/ui-macros-remote-action-crop.png)

See [Remote Color Button Functions](reference.md#color-buttons-and-a-d-preset-buttons) for details.

## Macro Code Editor

Turn on **Show Macro Code Editor** to edit the command objects directly. When combining multiple
commands in one macro, separate the objects with commas; do not include enclosing square brackets.
Invalid JSON syntax prevents saving.

### Supported Operations

In addition to the standard `replace` operation, macros support two convenience operations:

- **`toggle`** reverses the current value of a Boolean setting (`true` ↔ `false`).
- **`increment`** adds the specified numeric `value` to the current value of a numeric setting. Use a negative value to decrease it.

The following are three independent examples, each containing one command.

Toggle PEQ:

```json
{"op":"toggle","path":"/peq/peqsw"}
```

Increase the bass level by 1 dB:

```json
{"op":"increment","path":"/eq/bass/level","value":1}
```

Decrease the bass level by 1 dB:

```json
{"op":"increment","path":"/eq/bass/level","value":-1}
```

Automatic input macros support `add`, `replace`, and `remove`. If a macro contains `toggle`,
`increment` or a remote action, the HTP-1 skips the entire macro when you select the input. You can still run it from Home.

## Where Macros Appear

- On the **Home Page**, if you have added them in Personalize.
- On the **[Inputs](inputs.md)** page, where a remote-button or additional macro can be assigned to
  run automatically if all its commands are supported.
