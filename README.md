# Danbooru Wallpaper Application (v2.4.0)

A standalone Windows desktop wallpaper application (`v2.4.0`) that streams Danbooru artwork, animated GIFs, and silent MP4 videos directly behind your desktop icons. Designed for both single and multi-monitor setups, it provides four customizable display modes, independent per-screen tag searches and playback controls, color-coded tag suggestions and saved searches, Light and Dark interface themes, real-time performance and activity monitoring, and instant access from the Windows system tray.

---

## Features

- **Four Customizable Display Modes**:
  - **Scrolling Slideshow**: Continuously scrolls media across your desktop in four directions (Left, Right, Up, or Down) with adjustable speed and spacing.
  - **Polaroid**: Drops framed artwork with an artist credit caption (`By: <artist>`) onto your desktop in a smooth stacking animation with adjustable size, rotation, and drop interval.
  - **Fullscreen Slideshow**: Displays one artwork or video at a time matched to your monitor's orientation with configurable duration and fade transitions.
  - **Masonry**: Arranges uncropped media into a dynamic full-screen grid (**Mondrian** or **Rows**) with customizable tile counts, edge fills (**Blur** or **Black**), and flip intervals.
- **Multi-Monitor Support**: Independently configure each connected display with its own display mode, tag search, playback controls, **V-Sync** or custom **Target FPS**, and one-click display resyncing.
- **Color-Coded Tag Search & Post Discovery**: Features live tag suggestions, **Saved Searches**, and a **Displayed Media Tags** viewer color-coded by Danbooru tag categories (General, Artist, Copyright, Character, and Meta), plus a direct **`Post #<id>`** link to open the source post in your browser.
- **Smart Pause Controls**: Pause individual monitors, pause the entire application, or automatically pause wallpaper playback on any screen running a fullscreen game or video.
- **Performance Monitor & Activity Logs**: Includes a live **Resource Graph** for viewing CPU, Memory, and GPU usage alongside an event log and built-in glossary (see [GLOSSARY.md](GLOSSARY.md)).
- **System Tray, Themes & Credential Protection**: Runs quietly in the Windows system tray with Light and Dark interface themes and encrypted local storage for your Danbooru credentials.

---

## How to Use

1. **Open Application Settings**: Left-click the cardboard box icon in the Windows system tray (or double-click `DanbooruWallpaper.exe` while it is already running) to open and focus the Settings window, or right-click the tray icon for **Settings**, **Resync Displays**, and **Exit**. While the application is running, reopening Settings automatically restores your last active tab and selected screen.
2. **Configure a Monitor (Display Tab)**:
   - Choose a monitor from the **Select Screen** dropdown (or click **Resync Displays** next to the dropdown after turning on/off an HDMI TV or monitor), toggle the **Display wallpaper on this screen** on/off slide switch on the left, and toggle **Pause during full screen application** on the right side of the same row to automatically pause the screen when a game or fullscreen video runs on that display.
   - Directly below the slide switch row, click **`V-Sync On`** / **`V-Sync Off`** to toggle hardware V-Sync for the selected screen. When **`V-Sync Off`** is active, enter your desired frame rate in the **`Target FPS (15 – 240):`** input box to the right of the button.
   - Enter Danbooru tags in the **`TAGS =`** search box. Tag suggestions appear automatically below the input box as you type.
   - Click outside the search box or press **Enter** to apply your search, or click **Refresh (`⟳`)** / press **Shift + Enter** for an immediate refresh.
   - Use **Previous (`◀`)**, **Next (`▶`)**, and **Pause (`PAUSE`)** above the search box to control playback on the selected screen.
3. **Use Saved Searches & Displayed Media Tags**:
   - Click **Saved Searches ▾** above the search box and select **Save Search Tags** to bookmark the current query, click a saved row to load it, or click the trash-can (`🗑`) icon to delete it.
   - Click any tag in the **Displayed Media Tags** box below the search bar to append it to your current search, or click **`Post #<id>`** in the top-right corner of the header to open that Danbooru post in your default browser.
4. **Choose a Display Mode**: Select `scroll`, `polaroid`, `slideshow`, or `masonry` in the **Display** tab and adjust the mode-specific sliders in real time. In **Masonry** mode, use the side-by-side **`Masonry Layout: Mondrian` / `Masonry Layout: Rows`** and **`Edge Fill: Blur` / `Edge Fill: Black`** buttons on the same row, and adjust **Target Tile Count (`4 – 36`)** (`±25%` adaptive range).
5. **Manage Credentials, Theme & Logs**:
   - **Credentials Tab**: Enter your Danbooru **Username**, **User ID**, and **API Key**, and toggle between **Light Mode** and **Dark Mode**.
   - **Top Header `📊 Resource Graph`**: Open the live CPU, Memory, and GPU performance monitor.
   - **Logs Tab**: Pause or resume the entire application, clear logs, or open the built-in log glossary (also available in [GLOSSARY.md](GLOSSARY.md)).

---

## Requirements

### Runtime Requirements
- **Operating System**: Windows 10 or Windows 11 (64-bit)
- **WebView2 Runtime**: Microsoft Edge WebView2 Evergreen Runtime (pre-installed on Windows 11 and modern Windows 10 systems)
- **Internet Connection**: Active broadband connection

### Build / Source Requirements
- **Python**: 3.10 or higher
- **Packages**: `pywebview`, `pystray`, `Pillow`, `curl_cffi`, `pyinstaller`

---

## Installation & Building the Executable

### 1. Install Dependencies
```powershell
pip install pyinstaller pywebview pystray pillow curl_cffi
```

### 2. Compile the Standalone Executable (`.exe`)
Run the following command in PowerShell from the project directory:

```powershell
python -m PyInstaller --noconfirm --onefile --noconsole `
  --name "DanbooruWallpaper" `
  --icon "icon.ico" `
  --add-data "index.html;." `
  --add-data "project.json;." `
  --add-data "icon.ico;." `
  --hidden-import "webview" `
  --hidden-import "pystray" `
  --hidden-import "PIL" `
  --hidden-import "curl_cffi" `
  --collect-all "curl_cffi" `
  danbooru_service.py
```

Launch the compiled executable from `dist\DanbooruWallpaper.exe`.

---

## Finding Your Danbooru Credentials

While the application works anonymously (limited by Danbooru to 2 search tags at a time), adding your account credentials unlocks higher rate limits and multi-tag searches for Gold/Platinum accounts:

1. Log in to [https://danbooru.donmai.us/](https://danbooru.donmai.us/) and open **My Account**.
2. Copy your **Username** and numeric **User ID** from your profile page.
3. Scroll to **API Key** at the bottom of your profile settings, click **View** (or generate a new key), and copy the key.
4. Paste your **Username**, **User ID**, and **API Key** into the **Credentials** tab in Application Settings and click **Save Credentials**.

> **Security Notice**: Treat your API key like your password and never share it publicly. Your API key is encrypted locally using the Windows Data Protection API (DPAPI) in `%APPDATA%\DanbooruWallpaper`. For more details on Danbooru's API policies, visit [https://danbooru.donmai.us/wiki_pages/help:api](https://danbooru.donmai.us/wiki_pages/help:api).
