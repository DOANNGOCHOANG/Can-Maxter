# CanMaxter user guide

[Home](../README.md) · [Tiếng Việt](user-guide.vi.md) · [Download](https://github.com/DOANNGOCHOANG/Can-Maxter/releases/latest)

This guide covers CanMaxter v1.0.0. Button names match the English interface. The illustrations are workflow diagrams with sample data.

- [Install and try simulation](#install-and-try-simulation)
- [Connect hardware and read CAN Trace](#connect-hardware-and-read-can-trace)
- [Import a DBC and inspect signals](#import-a-dbc-and-inspect-signals)
- [Transmit and schedule frames](#transmit-and-schedule-frames)
- [Run UDS diagnostics](#run-uds-diagnostics)
- [Record, replay, and graph traffic](#record-replay-and-graph-traffic)
- [Monitor changes with View Bus](#monitor-changes-with-view-bus)
- [Save projects, customize the workspace, and activate](#save-projects-customize-the-workspace-and-activate)
- [Troubleshooting](#troubleshooting)

## Install and try simulation

Download **CanMaxter-Setup-x64.exe** for Windows x64 from Releases and run the installer. The package includes the app’s .NET runtime. Install the adapter manufacturer’s CAN driver when you use real hardware. The built-in simulation can run without a physical interface.

1. Open **System → System Settings**, enable **Simulation channels**, and click **Apply**.
2. Open **Hardware Configuration**. Enable **SIM A** for Classical CAN or **SIM B** for CAN FD. Click **Apply**.
3. Click **Connect** on the main toolbar. In **CAN Trace**, click **Start SIM Traffic**. Switch to **Append** to watch the stream or **Overwrite** to inspect the latest frame per message.
4. For a simple transmit check on SIM A, open **Transmit** and select the connected SIM A channel. Use standard ID `321`, Classical CAN, and sample data `D2 04 01 00 00 00 00 00`. Click **Send** and look for a TX row with that ID.

![Workflow diagram showing how to configure a channel, connect it, and inspect CAN traffic](images/workspace.png)

## Connect hardware and read CAN Trace

1. Connect your PEAK PCAN-USB, Kvaser, or Vector interface and install the manufacturer’s driver. Open **Hardware Configuration → Scan Hardware**. Enable the required channels.
2. Select **Classical CAN** or **CAN FD**. Match the nominal bit rate to the network. For FD, set the data-phase timing too. A preset fills the bit timing fields. In a custom setup, use the CAN clock, BRP, TSEG1, TSEG2 and SJW specified for the network.
3. Use **Listen-only Mode** for passive observation. This mode receives without transmitting or acknowledging frames. Click **Apply**, then **Connect**. To change active channel settings, click **Disconnect** first.

PEAK adapters appear by **Device ID and port**. If two show the same Device ID, assign distinct IDs in PEAK’s configuration software and scan again. Vector channel names include the adapter model, serial number, and port. The status chips show each connected channel’s controller state, estimated bus load and frame rate. **Error Active** alone does not indicate incoming traffic.

| CAN Trace control | When to use it |
| --- | --- |
| **Append** | Inspect individual frames in capture order. |
| **Overwrite** | Keep the most recent frame per channel, direction, CAN ID and frame type. |
| **Absolute Time** | Read the local time of a frame. |
| **Cycle Time** | Read the interval from the previous frame of the same message. |
| **Delta Time** | Read the interval from the previous captured frame. |
| **Pause / Resume** | Freeze the display while capture continues into the configured buffer. |
| **Frame Details** | Inspect the selected frame and its decoded signals. |

Use the channel, TX/RX, frame type, identifier format, and ID/mask filters to narrow the display. For example, standard ID `100` with mask `700` matches IDs `100`–`1FF` in hex. Use **Reset Filter** to restore the full view. In **System Settings**, adjust the trace buffer, receive queue, and refresh rate for busy buses.

## Import a DBC and inspect signals

1. In **DBC**, choose a channel and click **Import DBC**. Repeat for networks with different databases. A channel with no dedicated DBC uses **All Channels** if a shared database is loaded there.
2. Search by message name, ID, or signal. Inspect the message’s **Cycle Time** from `GenMsgCycleTime`, physical units and value descriptions when defined. Use **Remove DBC** to remove the database in the current scope.
3. After import, **CAN Trace** switches to **Overwrite** and displays message names. In **Messages** view, double-click a decoded message row to open its live signal window.
4. In **Signals** view, click **Select Signals…**. Expand a message to select individual signals, select the whole message, or select all. Selected signals appear once matching TX or RX data arrives and keep stable row positions as values update.
5. Open **Cycle Times** to compare observed RX timing with cyclic message periods in the DBC. Check for fast, slow, missing, or not-yet-received messages. Configure the tolerance in **System Settings**.

The CAN ID, identifier format, frame format, and payload length must match the database. The app displays named states from `VAL_` entries where available. For multiplexed messages, the multiplexer determines which signals are active.

![Workflow diagram showing per-channel DBC selection, raw bytes, and decoded signal values](images/dbc-signals.png)

### Try a DBC example on SIM A

Save this example as `CanMaxterDemo.dbc`, import it for **SIM A**, and send `D2 04 01 00 00 00 00 00` on standard Classical CAN ID `321`. The DBC uses decimal ID `801`, which equals hex `321`.

```dbc
VERSION "CanMaxter demonstration"

NS_ :
BS_:
BU_: Demo Tester

BO_ 801 DemoStatus: 8 Demo
 SG_ Speed : 0|16@1+ (0.01,0) [0|655.35] "km/h" Tester
 SG_ Lamp : 16|1@1+ (1,0) [0|1] "" Tester

BA_DEF_ BO_ "GenMsgCycleTime" INT 0 10000;
BA_ "GenMsgCycleTime" BO_ 801 100;
VAL_ 801 Lamp 0 "Off" 1 "On";
```

Expect `Speed = 12.34 km/h` and `Lamp = 1 (On)`. To check updates, send `E8 03 00 00 00 00 00 00` on the same ID, then look for `Speed = 10 km/h` and `Lamp = 0 (Off)`.

## Transmit and schedule frames

### Send a frame once

1. Open **Transmit**, select a connected TX channel, and choose standard (11-bit) or extended (29-bit) ID. Enter the ID and data in hex. Choose Classical CAN, CAN FD, or a Classical CAN remote frame as appropriate.
2. For FD, enable **BRS** when the network uses a separate data bit rate. **DLC Padding** fills an unsupported FD payload length with `00` bytes up to the next valid length. A remote frame uses DLC and carries no payload.
3. Click **Send**, or **Add to List** to keep the frame for later. Use the row’s **Send** button to send it once. Edit a row with **Edit** and **Update**. With a row selected and the list focused, press **Delete** to remove it.
4. To send by signal value, choose **DBC Message…** for the current TX channel, or select a message in **DBC** and click **Load into Transmit**. To resend a trace frame, use **Frame Details → Load into Transmit**. Review the channel and data before sending.

### Send a message periodically

1. Open **Cyclic Transmit**. Enter the channel, frame, and period in milliseconds. Alternatively, use **Load into Cyclic** from the DBC tab to prefill the message and its `GenMsgCycleTime`, when defined. You can edit the period.
2. Choose **Add** to stage the message or **Add and Start** to transmit immediately. Use **Start**, **Stop**, or **Stop All** to control running messages. Select a row and press **Delete** to stop and remove it.
3. For a DBC message, open **Signals…**, edit its physical values, and click **Apply**. A running message uses the new data on a subsequent transmission. Automatically generated counter and CRC fields cannot be edited as ordinary signals.
4. Use **Name** for your own label and **Message** for the DBC name. Double-click the **Name** cell or press **F2** to rename a list entry, or double-click a message row to open its editor.

**Rolling counter and CRC-8.** For the common eight-byte layout, set the counter to **Start Bit `8`, Length `4`, Max `15`** and put CRC-8 at **Data Byte `0`**. The low nibble of the second byte counts `0` through `15` and wraps. With this layout, CRC covers the other seven payload bytes in order. Choose **SAE J1850**, **AUTOSAR**, or **SMBUS**, according to the receiver’s specification. The CRC calculation excludes the CAN ID and any extra Data ID. The **AUTOSAR** preset specifies the CRC calculation parameters. Use the ECU specification to determine whether additional E2E fields are required.

DBC signal names can provide the counter/CRC positions when loading a message. Check the selected algorithm against the receiver specification. Counter and CRC are licensed options. Cyclic messages restored from a project start in the stopped state.

## Run UDS diagnostics

1. Open **UDS** and select a connected channel. Set **Addressing**, request **TX ID**, and response **RX ID** according to the ECU. The available modes include normal, normal fixed, extended, and mixed addressing. Fill the additional address fields when the mode requires them.
2. Select the frame format. Match the ECU’s padding requirements, **P2** and **P2\*** timeouts. For CAN FD, verify **TX_DL** (bytes) and **BRS**. P2 is the initial response timeout. P2\* applies after NRC `78` (Response Pending).
3. Enter the UDS payload beginning with the SID, then click **Send Request**. For `10 03`, type those two bytes. The ISO-TP layer adds the frame header. On SIM A, try **Normal 11-bit**, TX `7E0`, RX `7E8`, and `10 03`. A positive response begins `50 03`. Use `22 F1 90` to try reading the simulated VIN.
4. Read **ISO-TP Trace** for the current session’s TX/RX frames and frame types. **Diagnostic Response** shows the reassembled payload in green for a positive response, or in red with the **Negative Response Code (NRC)** and its meaning.

| ISO-TP type | Meaning |
| --- | --- |
| **SF** | Single Frame, contains the entire payload. |
| **FF** | First Frame, begins a multi-frame payload. |
| **CF** | Consecutive Frame, carries the next portion of the payload. |
| **FC** | Flow Control, tells the sender how to continue a multi-frame transfer. |

**Common Requests** includes reading and clearing DTCs, reading and writing DIDs, and Routine Control. **Tester Present** sends `3E 00` once or cyclically at the configured period. Use **Stop Cyclic** when you finish. Clear DTC and write operations can change ECU state. Review the channel and payload before running them. For firmware updates, follow the ECU supplier’s supported flashing procedure.

**Security Access** uses the active UDS channel, addressing, frame format and timeouts. Open **Security Access Configuration**, enter the manufacturer-assigned level and, for hardware, select the authorized Vector Seed & Key DLL. Add the variant if your DLL requires one. Apply the settings and use **Run Security Access** on ECUs you are authorized to service. The app supports 32-bit and 64-bit DLLs. The built-in simulation can demonstrate the workflow without a DLL. The automated action requires a license.

![Workflow diagram showing UDS TX settings, ISO-TP trace, and positive or negative diagnostic response](images/uds.png)

## Record, replay, and graph traffic

| Task | Instructions |
| --- | --- |
| Record new traffic | In **CAN Trace**, choose a channel or all channels, then **Start Logging**. Choose a file and format before capture begins. Formats include **CSV** (default), **BLF**, and **ASC**. Click **Stop Logging** to finish. |
| Export the current view | Click **Export…** in **CAN Trace** to save the frames represented by the active view and filters. |
| Inspect a log offline | Open **Log Replay → Open Log…**, choose CSV, BLF or ASC, then filter by channel, direction, or CAN ID. Assign DBCs to recorded channels as needed. |
| Replay traffic | Under **Replay to Bus**, map log channels to connected, transmit-capable targets. Choose speed, **Repeat**, or **Start at Selected Frame** as needed. Click **Start Replay** and use **Stop** when done. Start with a simulated or isolated test bus. |
| Plot signals | In **Graph**, select a live or open-log channel, then **Select Signals…**. Plot up to eight signals, zoom and compare values using the graph controls, or export them to CSV. Graph requires a license. |

## Monitor changes with View Bus

1. Open **View → View Bus**, then **Config**. Select the channel and RX, TX, or both. Use **All CAN Frames** or **Selected DBC Messages**. In the second mode, tick individual messages or **All**.
2. Choose **Capture Window** with a duration in seconds, or **First Frame**. With **Auto Detect Counter / CRC** enabled, use **Capture Window**. The default window is **2 seconds**. For messages sent about once a second, use a longer window to collect several repetitions. Detection depends on the data pattern and can remain inconclusive.
3. Click **Start**. You can arm it before the network starts transmitting. The capture window begins when the first frame matching the channel, direction and message filters arrives. **Start** shows the baseline, with time, ID, name, payload, message type, cycle time, and CRC/counter details when available.
4. **Continuous** appends a row when a new message appears or a value changes. It shows physical signal changes when a DBC decodes the frame and changed bytes otherwise. Identified rolling-counter and CRC fields are excluded from change comparisons.
5. Click **Stop**, then **Export** to save a `.txt` file with both sections. Starting a new capture clears the previous on-screen results, so export first. View Bus configuration and capture results are kept outside the project file. **Start** requires a license.

![Workflow diagram showing the first accepted frame, baseline capture, and appended changes](images/view-bus.png)

## Save projects, customize the workspace, and activate

- Use **File → Save** or **Save As** for a `.cm` project. It includes channel settings, transmit and cyclic lists, DBC copies, selected signals, UDS and Security Access settings, trace options, log replay references, and the dock layout. Keep the actual recording files available when moving a project. The app can still open older `.pcanproj` files.
- Use **View** to show or hide panes. Drag dock tabs to rearrange or float them and drag splitters to resize them. **System → Reset Window Layout** restores the default layout. **System Settings** controls theme, scale, font size, and capture/display buffers. Licensed automatic project restore leaves hardware disconnected and cyclic transmissions stopped.
- Use **Help → Keyboard Shortcuts** (`F1`) for the full list. Common shortcuts include `Ctrl+H` for Hardware Configuration, `Ctrl+Shift+C` to connect, `Ctrl+Shift+D` to disconnect, `Ctrl+F6` or `Ctrl+Shift+F6` to switch visible tabs, and `Delete` on a selected Transmit or Cyclic Transmit row. The meaning of `F5` depends on the active tab.
- To activate, copy **CPU ID** from **System → System Settings → License**, email **culun000@gmail.com**, and enter the returned code under **License Code**. The code stays on that PC. A trial code unlocks all features for **14 days** from first activation. The limited mode permits one connected channel and opens existing projects. Saving projects, Graph, View Bus Start, automated Security Access, and cyclic counter/CRC require a license.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No channels found | Install the driver, reconnect the adapter, then use **Scan Hardware**. For SIM, enable **Simulation channels**. |
| No CAN FD frames | Select CAN FD for the channel, verify that the adapter supports FD, and match nominal/data bit timing, wiring, and termination. Reset the Trace filter and compare with the vendor’s tool on the same channel. |
| Error Passive or Bus Off | Check wiring, termination, bit timing and whether an active node can acknowledge frames. Correct the condition before reconnecting. |
| TX controls are unavailable | Ensure the selected channel is connected and is not in **Listen-only Mode**. Check for an existing cyclic message using the same ID. |
| UDS timeout | Watch raw TX and RX in **CAN Trace**. Compare TX ID, RX ID, ID format, addressing, padding and frame length with a known working setup. For eight-byte zero padding, set **Padding** to `00`. Adjust P2 only after checking that the ECU responds. |
| A signal is missing | Import the DBC in the correct channel scope and check the ID, Classical/FD format, payload length, selected signals, and multiplexer. |
| Trace shows dropped frames | Increase the receive queue or adjust the refresh interval in **System Settings**. Reconnect after a receive-queue change. |
| View Bus stays waiting | Confirm the channel and direction, verify that traffic is arriving, and check the selected DBC message filter. |
