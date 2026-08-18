# LiveSplit.LocalRecord

A LiveSplit plugin that automatically keeps a local recording of your speedruns,
independent of your main OBS/streaming setup.

## Install

1. Copy `LiveSplit.LocalRecord.dll` and `Newtonsoft.Json.dll` into your
   `LiveSplit\Components\` folder.
2. In LiveSplit: Edit Layout → `+` → Control → **Local Recording**.
3. Open Layout Settings → Local Recording → check **Enable local recording (armed)**.
   First arm downloads OBS + ffmpeg (~280 MB) and boots the recorder into the tray.
4. Click **Open OBS window** to adjust the capture, then click
   **Hide OBS window** to send it back to the invisible background.
