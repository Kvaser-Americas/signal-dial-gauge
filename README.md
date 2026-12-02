# Signal Dial Gauge for Kvaser CanKing

**Kvaser Americas · Example extension · Version 1.1.0**

Display a decoded CAN signal as a circular dial with a needle, numeric value, engineering unit where available, and signal name. Select a signal from a loaded DBC, choose a range, and customize the dial’s colors, angles, and alarm threshold.

[![Download Signal Dial Gauge 1.1.0](assets/download-signal-dial-gauge.svg)](https://github.com/Kvaser-Americas/signal-dial-gauge/releases/download/v1.1.0/canking-signal-dial-gauge-1.1.0.tgz)

**Click the green button to download the extension.** Save `canking-signal-dial-gauge-1.1.0.tgz` and install it directly in CanKing using the steps below. You do not need to extract it, use Git, or install development tools.

> **Example software — provided as-is**
>
> This extension is provided **as-is, as an example**, without warranty or guaranteed technical support, updates, or bug fixes. You are responsible for evaluating, installing, configuring, testing, and maintaining it, and for determining whether it is suitable for your use. Review its licensing and limitations before use.

## Screenshot

![Signal Dial Gauge in Kvaser CanKing, showing the AccelLat signal at -0.6 on a blue-to-red circular scale from -12.8 to 12.7, with configurable range, alarm, and dial-angle controls.](assets/signal-dial-gauge.png)

*Example display with DBC range, a blue-to-red gradient, and a 270-degree dial. The screenshot shows the measurement offline with a displayed value.*

## Requirements

- Kvaser CanKing 7 with extension installation and decoded DBC signal support.
- A DBC containing the signal you want to display, loaded in the measurement setup.
- The DBC database node connected to the applicable CAN source in CanKing.
- A running measurement with matching CAN traffic for live updates.
- Appropriate Kvaser hardware and drivers when connecting to a physical CAN bus.

The screenshot shows CanKing 7.6.1. The included package documentation identifies CanKing API 7.5.1 as the development baseline and describes compatibility handling for CanKing 7.5.1. A minimum supported CanKing version has not been independently verified here.

## Install

1. Click **Download Signal Dial Gauge** above and save the `.tgz` file.
2. Open **Kvaser CanKing**.
3. Open the **More (…)** menu and choose **Extensions → Install**.
4. Select `canking-signal-dial-gauge-1.1.0.tgz`.
5. Add or open the **Signal Dial Gauge** workspace view.
6. Load your DBC in the measurement setup and connect its database node to the applicable CAN source.
7. Select a signal in the extension and start the measurement.

Keep the downloaded file in its original `.tgz` format. If the download button is unavailable, this version’s release attachment may not yet be published.

## Features

- **Signal selection:** Select a decoded signal from DBCs loaded in the measurement setup.
- **Circular dial:** View the signal’s value using a needle, tick marks, numeric readout, engineering unit where available, and signal name.
- **Optional color gradient:** Apply a blue → cyan → amber → red gradation.
- **Flexible ranges:** Use the DBC range, an automatic live range, or manually entered minimum and maximum values.
- **Threshold alarms:** Configure an alarm above or below a chosen value. During an alarm, the gauge face stays black while its ticks, text, needle, border, and status indicators turn bright red.
- **Configurable dial angles:** Set the start and end angles for clockwise sweeps between 30 and 360 degrees.
- **Persistent configuration:** Retain the selected signal and range, gradient, alarm, dial-angle, and settings-panel options.
- **Workspace handling:** Retain the selected channel when switching workspaces and repaint the gauge when restoring or resizing the view.

## Configure the gauge

1. Choose a decoded channel from **Signal**.
2. Choose a **Range** mode:
   - **DBC range:** Use the signal’s declared limits. If those limits are unusable, such as `[0|0]`, the extension falls back to the physical raw range.
   - **Automatic range:** Scale using the newest 500 values. Use **Reset auto scale** to clear that history.
   - **Manual range:** Enter the minimum and maximum. The maximum must be greater than the minimum.
3. Toggle **Blue-to-red gradient** to change the gauge coloring.
4. Leave **Alarm** off or configure an above/below threshold.
5. Adjust **Start angle** and **End angle** if needed. Zero degrees is at the top; positive angles move clockwise. The default is `-135°` to `135°`, a 270-degree sweep.
6. Hide the settings panel when you want more room for the dial.

## Troubleshooting

**No signals available:** Confirm a DBC is loaded and its database node is connected to the appropriate CAN source.

**Value is not changing:** Check that the measurement is running, the selected signal matches the incoming traffic, and the source is receiving the expected messages. A displayed value alone does not confirm that the measurement is live.

**Scale is unexpected:** Check the DBC’s limits, try manual mode, or reset the automatic range history.

## Version 1.1.0

The included package documentation lists improved alarm contrast with a black gauge background, plus persistent start/end angles for configurable clockwise dial sweeps, as changes in this version.

## Limitations and support

This is example software for self-service use. Signal values and units depend on the selected DBC and its connection to the correct traffic source. Validate your database, configuration, and results for your application. The on-screen alarm is a display feature, not a safety interlock.

Where enabled, use this repository’s **Issues** tab to report problems or suggest improvements. Include your CanKing version, extension version, and steps to reproduce the problem. A response or fix is not guaranteed. Do not include confidential databases, traffic, or customer data in public reports.

For general Kvaser product information, downloads, and support resources, visit [kvaser.com](https://kvaser.com). This does not imply support for this example extension.

## Distribution and licensing

This repository distributes a built CanKing extension package. The supplied package is marked `UNLICENSED` and does not include an open-source license or the original development source project. Public download availability does not itself grant an open-source license. No additional license permissions are granted by this README.

---

**Kvaser Americas** · [Kvaser website](https://kvaser.com) · [Kvaser Americas on GitHub](https://github.com/Kvaser-Americas)
