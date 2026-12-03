# TSS-3 Recorder for Android and the TSS-3 Suite for Windows

The two programs described here record Yost Labs TSS-3 (3-Space) sensors over Bluetooth, one on an
Android phone and one on a Windows personal computer (PC). Each sensor records to its own onboard
storage, so a weak or busy Bluetooth link cannot cause sample loss. After **Stop**, every recording is
downloaded and checked sample by sample. The comma-separated values (CSV) files are then cut to a
common start and end, with the exceptions described under [Output files](#output-files). Both
programs write the same CSV files.
 
## Download

| | |
|---|---|
| **Android** phone | **[⬇ TSS-3_Recorder.apk](https://github.com/covdetbaba/tss3-recorder-android/releases/latest/download/TSS-3_Recorder.apk)** (2.2 MB, version 1.2). [Installation instructions](#install). |
| **Windows** PC | **[⬇ TSS-3_Suite_Setup.exe](https://github.com/covdetbaba/tss3-recorder-android/releases/latest/download/TSS-3_Suite_Setup.exe)** (47 MB, build 2026.11.22). [Installation instructions](#windows). |

Both links always point to the most recent version. On a phone, open this page and tap the Android
link, or scan the following code with the phone camera:

<img src="docs/download-qr.png" width="220" alt="QR code for the download link">

All versions are available under [Releases](https://github.com/covdetbaba/tss3-recorder-android/releases).

## Requirements

- Android 10 or later, with Bluetooth Low Energy (Bluetooth LE). The app was tested on a Samsung
  Galaxy A26 5G (Android 16).
- TSS-3 sensors with onboard storage that advertise under the name `YL-TSS-...`.

<a name="install"></a>

## Installation

1. On the phone, tap the download link above and open the downloaded file.
2. If Android requests it, allow **Install unknown apps** for the browser or file manager in use.
   This permission is requested only once.
3. If Google Play Protect reports the app as unknown, tap **More details** and then
   **Install anyway**. The app is not distributed through the Play Store, so Play Protect has no
   previous record of it.
4. Open **TSS-3 Recorder** and allow **Nearby devices** when the app requests it (on Android 10
   and 11, the app requests the location permission instead). This permission allows the app to
   find the sensors.

To update the app, download the new version and install it over the old one. Existing recordings
and settings are retained.

## Recording procedure

1. Switch the sensors on near the phone and tap **Scan**. The scan takes about 8 seconds.
   Clear the check box of any sensor that is not to be recorded. An orange signal value (-88 dBm
   or weaker) indicates a weak link.
2. Optionally, tap **Check sensors**. The app connects to each selected sensor once and displays its
   battery level. It also reads the identifiers (ids) of the component sensors of each unit (for
   example accel 7 and 9) and issues a warning if a sensor does not support a selected channel.
3. Review the summary line below the buttons. It shows the sampling rate, duration, number of
   links, save folder and channels. Tap **Settings** to change these values.
4. Tap **Start**. When the status line reads **Recording**, every sensor that could be started is
   recording.
5. Tap **Stop**, or wait until the set duration has elapsed. The status line shows
   **Downloading NN%** until the files are saved. Keep the app open and the phone near the sensors
   until then. The app keeps the screen on while it starts, records and downloads.
6. Tap **Share last recording** to send the files through the Android share menu, for example by
   email or to Google Drive.

<img src="docs/screenshot.png" width="300" alt="The main screen after a recording">

## Recording settings

**Settings** contains the options of the Log Config window of the desktop TSS-3 Suite. The values
are retained between sessions.

| Setting | Meaning |
|---|---|
| Rate (Hz) | Sampling rate from 0.001 to 2000 Hz, identical for every sensor (default 100). |
| Duration (s) | A value of 0 records until **Stop** is tapped. Any other value stops the recording automatically. |
| Max links | Number of sensors with which the phone communicates simultaneously (default 7). When more sensors are selected than this number, the app starts them in groups, releases each connection while the sensor records, and reconnects each sensor at Stop. A lower value is advisable if a phone refuses connections. |
| Save folder | The folder inside Documents (default `TSS_logs`). |
| Channels for all sensors | The timestamp is always the first channel. Up to 15 further channels follow, selected from the channel list of the desktop suite. The app does not offer *Date Time String* or the three step-tracking channels of that list (*Eepts Oldest Step*, *Eepts Newest Step* and *Eepts Num Steps Available*). Channels that read one particular component sensor, such as *Corrected Accel Vec* or *Raw Gyro Rate*, require its id. *Check sensors* fills in the ids that the sensors report. **Default channels** restores tared orientation, primary corrected accelerometer and primary corrected gyroscope. **Apply to all sensors** removes every per-sensor list. |
| Per-sensor channels | **Own list** assigns a separate channel list to one sensor. **Use general** returns that sensor to the list for all sensors. |

The app always records on the sensors, which corresponds to the *Record on sensor* option of the
desktop suite. At Start, it always sets the clock of every sensor to one shared time, which
corresponds to *Synchronize Timestamp*. The header fields and the Ascii/Binary choice of the desktop
suite apply only to live streaming, and the app therefore does not use them.

<img src="docs/settings.png" width="300" alt="Settings"> <img src="docs/settings-per-sensor.png" width="300" alt="A sensor's own channel list">

## Output files

The recordings are saved in **My Files > Documents > TSS_logs**, or in the folder chosen in
Settings, with the following structure:

```
Documents/TSS_logs/<date_time>/<sensor>/<sensor>.csv
Documents/TSS_logs/<date_time>/log.txt
```

The first two columns of each CSV file are `Time (s), time64`. They give the time in seconds and in
microseconds on the shared clock, counted from the common start of the files. One column for each
value of each selected channel follows. The column names are the labels that the sensor reports for
each channel. With the default channels, these columns are
`qx, qy, qz, qw, cAx, cAy, cAz, cGx, cGy, cGz` (tared orientation, primary corrected accelerometer,
primary corrected gyroscope). The modified desktop TSS-3 Suite writes the same files. If a sensor
reports an empty label for one of the default channels, the Android app uses the names given above.
If the label of a channel is still empty or does not contain one name per value, the Android app
writes numbered names instead, for example `c39_1`.

All files are cut to the time span that every sensor recorded. If their row counts then differ by 5
rows or fewer, the longer files are shortened to the row count of the shortest file, so that all
files have the same number of rows. Otherwise, each file keeps its own length. There are two
exceptions to the cut. A sensor whose recording ended early is cut at the common start but keeps
its own end, and the other files are not shortened to that end. The Android app regards a recording
as ended early when its last sample precedes the confirmed stop request to that sensor by more than
3 s. Without a confirmed stop request, it applies a limit of 2 s relative to the median end of the
files. The Windows suite regards a recording as ended early when its last sample precedes the median
end of the files by more than 2 s. A recording that ends within these limits counts as complete, and
the other files are cut to its end. A sensor whose clock does not match the other sensors is
written as recorded, with its own first sample as time zero. The log reports both cases.

After the download, the app restores the log settings of each sensor and saves nothing to the flash
memory of the sensor. Each recording also remains on its sensor (`/DATA`), as with the desktop
suite.

## Measured performance

| Test (Galaxy A26 5G) | Result |
|---|---|
| 13 sensors, 60 s at 100 Hz, 7 links at a time | 13 files of 6,200 rows each. Starts and ends agree within 10 ms. No missing samples. |
| 13 sensors, 50 Hz, 20 s duration, 4 channels for all sensors and one sensor with its own list (orientation and corrected accel, id 9) | Stopped automatically at 20 s. 13 files of 1,091 rows each, aligned within 17 ms, no missing samples. |
| 3 sensors, 60 s, 2 links at a time (group mode) | 3 files of 6,230 rows each, aligned within 4 ms. |
| Download rate | Up to 11 kB/s per sensor. For 13 sensors × 60 s, the files were saved 3 minutes after Stop. |

## Troubleshooting

- **No sensors are found.** Verify that Bluetooth is on and that the app holds the *Nearby devices*
  permission, or the location permission on Android 10 and 11 (Settings > Apps > TSS-3 Recorder >
  Permissions). Also verify that the sensors are switched on.
- **The message "did not connect on the first try" appears.** Android occasionally refuses a
  connection (status 133). The app makes up to 6 connection attempts automatically, and this
  message is for information only.
- **A sensor is left out at Start.** The sensor could not be reached, or it refused the selected
  channels. Charge it, move it closer, lower *Max links*, or run *Check sensors* to identify the
  channels that it cannot record. The other sensors continue to record.
- **The download is slow.** The sensor with the weakest signal determines the download time. Once
  Stop has been tapped, the data are already stored on the sensors, so moving them closer to the
  phone speeds up the download.

## Windows

`TSS-3_Suite_Setup.exe` installs a modified build of the Yost Labs 3-Space Suite (Python)
2026.10.27 (build 2026.11.22). The main change is the **Record on sensor** option, which is enabled
by default. With this option, every sensor records to its own storage on one shared clock, and the
files are downloaded and checked after Stop. On a PC whose Bluetooth cannot carry the live data of
all sensors, the files of the original suite were truncated or contained gaps. With this build,
every CSV file covers the same time span without missing samples, as measured with 13 sensors. The
other changes are faster connection (about 1.3 s per sensor instead of 35 to 75 s), no freezing
with many sensors, and a **Connect All Sensors** button. During a recording with
**Record on sensor**, the build re-establishes a dropped Bluetooth link automatically and repeats
or continues the interrupted step (setup, start, stop or download). Outside such a recording, a
sensor whose link drops is removed from the list with a message, and it must be connected again.
The build also shows the battery level on the banner of every connected sensor and gives clearer
messages. The file `WHAT_CHANGED.txt` in the program folder lists every change and the measurements
that support it.

**Requirements.** Windows 10 (version 1709 or later) or Windows 11, 64-bit, with Bluetooth LE.
No administrator rights and no other software are required.

**Installation**

1. Download `TSS-3_Suite_Setup.exe` and double-click it.
2. Windows may display *Windows protected your PC* because the file is not signed by a publisher.
   In that case, click **More info**, then **Run anyway**.
3. Answer **Yes**. The setup takes about 10 seconds and then offers to start the suite.

The setup installs the program for the current Windows user (`%LOCALAPPDATA%\Programs\TSS-3 Suite`).
It backs up any existing settings and then writes its own settings files. The recording settings
are Record on sensor, Synchronize Timestamp, 100 Hz, duration 0 and the channels timestamp, tared
orientation, corrected accelerometer and gyroscope. They also include the header fields and the
Ascii data mode, which apply only to live streaming. The connection settings include the Bluetooth
LE name filter `YL-TSS-` and empty allow and deny lists. The display settings consist of the
default theme and no saved device names. Recordings are saved in `<your user folder>\TSS_logs`.
The setup adds shortcuts to the Start menu and the desktop, and an entry in
**Settings > Apps > Installed apps**, where the program can also be uninstalled. It does not modify
the program files of an existing Yost Labs installation. That installation reads its settings from
the same two folders (`%LOCALAPPDATA%\YostLabs\TSSv3_Suite\settings` and
`%APPDATA%\YostLabs\TSSv3_Suite\settings`). The Yost Labs 3-Space Suite (Python) 2026.10.27 cannot
read the file `log_settings.json` that the setup writes, because the file contains the Record on
sensor setting. That suite therefore does not start while the file is present, and this build writes
the setting again each time it closes. To start that suite, first delete `log_settings.json` in
`%LOCALAPPDATA%\YostLabs\TSSv3_Suite\settings`. Its recording settings then return to their
defaults. The previous settings remain in the backup folder `settings_backup_<date_time>` next to
each settings folder.

**Operation.** Switch the sensors on, press **Connect All Sensors**, and confirm that the banner of
every sensor turns green. The banner of each connected sensor shows its battery level under its
name. The value is refreshed about once a minute and is marked *(low)* below 20 %. Set the channels,
rate and duration in **Log Config**, then press **Start Logging** and, at the end of the recording,
**Stop Logging**. The time display shows *Downloading NN%* until the CSV files are written. With 7
sensors, this takes about 2 minutes per minute of recording.

<img src="docs/windows-banners.png" width="220" alt="Connected sensors with their battery levels">

## File verification (optional)

The SHA-256 checksums of the release files are as follows.

| File | SHA-256 |
|---|---|
| `TSS-3_Recorder.apk` 1.2 | `d6f635c6080ef00bafa457f83e223dffed113c926a1db06298310db69109cdb6` |
| `TSS-3_Suite_Setup.exe` 2026.11.22 | `233d5be55ca5744dc8c998821027c2181c1fbe0bc3b8cadef5b801722f7c1ae8` |

---

Both programs are independent. They are not made by Yost Labs and are not affiliated with Yost
Labs. TSS-3, 3-Space and YL-TSS are names of Yost Labs products and are used here only to identify
the sensors with which the programs work. The Windows program is built from the Yost Labs 3-Space
Suite, which is distributed under the MIT License (Copyright (c) 2025 Yost Labs Inc.). Its
installer places in the `LICENSES` folder of the program the license texts of the suite, of the
Python runtime and of the bundled Python packages. For the three packages whose distribution
includes no license file, the folder holds an excerpt of the package metadata instead. This excerpt
names a BSD license for two of these packages and no license for the third. Icons by
[Icons8](https://icons8.com). Both programs are provided as is, without warranty.
