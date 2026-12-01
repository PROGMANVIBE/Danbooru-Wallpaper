# Frequently Asked Questions (FAQs) — v2.4.0

### Q: Why does this application exist?
**A:** I originally created this application for personal use because I wanted an easy way to stream Danbooru's 17+ million free artwork, animated GIF, and video files directly as my desktop wallpaper. It makes your desktop feel alive when you never know what artwork you are going to get next, and Danbooru's huge collection of scenery and background art works wonderfully for this purpose.

### Q: How do I know this is a safe program?
**A:** The entire project is open-source on GitHub, so you can read every line of code yourself or scan the files with any antivirus program you trust. In addition, the pre-built `.exe` file in the GitHub Releases is compiled automatically from the public source code using a GitHub Actions workflow, which you can also inspect in `.github/workflows/build-release.yml`. You are encouraged to do as much due diligence as you would like, or even compile the `.exe` yourself directly from the source files.

### Q: Does this program download and fill up my hard drive with images?
**A:** No. The application streams artwork and videos temporarily in memory while they are being displayed and automatically cleans them up once they leave the screen. The only files saved to your computer are your settings, saved tag searches, and encrypted credentials in `%APPDATA%\DanbooruWallpaper`.

### Q: I have an idea for a feature I would like, or I found a bug. How do I let you know?
**A:** You can open an Issue on the GitHub repository. If it is a feature request, mark it as an enhancement, or if something is not working properly, describe what happened. I will look into it and see what I can do.

### Q: What do I need to run the program?
**A:** You only need a 64-bit Windows 10 or Windows 11 computer, an active internet connection, and the Microsoft Edge WebView2 Runtime, which is already built into Windows 11 and almost all modern Windows 10 PCs.

### Q: How do I run the program?
**A:** The quickest way is to go to the latest Release on GitHub, download the pre-built `DanbooruWallpaper.exe` file, and double-click it to run. Alternatively, you can download the source files from the repository and follow the step-by-step installation instructions in [README.md](README.md) to build the executable on your own machine using Python and PyInstaller.

### Q: I got a grey screen or a Windows warning when starting the application. What do I do?
**A:** A grey screen or warning popup when launching the `.exe` is usually caused by your Windows Smart App Control or Windows Defender SmartScreen settings. Because this application is not verified by Microsoft (which is an expensive and lengthy commercial process), Windows treats new executables as unrecognized. To run the application, you will need to set `DanbooruWallpaper.exe` as an exemption in Windows Security or turn off your Smart App Control settings.

### Q: I double-clicked the program, so where is the window?
**A:** The application runs quietly in the Windows System Tray next to your clock in the bottom-right corner of your taskbar. Look for the brown cardboard box icon and left-click it to open the Application Settings window, or right-click it for a quick menu to open Settings, Resync Displays, or Exit the program. If the program is already running and you double-click `DanbooruWallpaper.exe` again, it will automatically bring the Settings window to the front instead of starting a second copy.

### Q: What are the four Display Modes?
**A:** You can choose from four visual styles for each monitor in the Display tab. Scrolling Slideshow (`scroll`) smoothly scrolls images and videos across your desktop Left, Right, Up, or Down with adjustable speed and spacing. Polaroid (`polaroid`) drops framed artwork onto your desktop like a stack of Polaroid photos with slimmer white borders, a dynamically scaled `By: <artist>` label in the bottom-left corner, and subtle settled background shadows. Fullscreen Slideshow (`slideshow`) displays one full-screen artwork or video at a time matched to your monitor's orientation and fades smoothly to the next one on a timer. Masonry (`masonry`) fills your screen with a dynamic collage grid of uncropped artwork in either a Mondrian puzzle layout or horizontal Rows where tiles flip to reveal new images.

### Q: Can I use different wallpapers and settings on multiple monitors?
**A:** Yes. In the Display tab, use the Select Screen dropdown at the top to pick any connected monitor. Each monitor can have its own display mode, search tags, frame rate, and on/off switch.

### Q: What happens if I turn on or plug in a TV or extra monitor while the app is running?
**A:** The application automatically detects when monitors or HDMI TVs are turned on or off and adjusts the wallpaper without altering your desktop icon sizes. If a screen ever looks out of place after connecting a display, click the Resync Displays button next to the Select Screen dropdown, or right-click the system tray icon and choose Resync Displays.

### Q: How do I search for specific artwork or save my favorite tag combinations?
**A:** Type your Danbooru tags separated by spaces into the `TAGS =` box in the Display tab (for example, `scenery no_humans`). Color-coded tag suggestions will appear automatically as you type, and you can press Enter or click the Refresh (`⟳`) button to apply your search. To bookmark a search for later, click `Saved Searches ▾` above the search box and select Save Search Tags, then click any saved search in that list whenever you want to load it again.

### Q: I see an artwork on my wallpaper that I really like. How do I find out who drew it or open it on Danbooru?
**A:** Open the Display tab in Settings and look at the `DISPLAYED MEDIA TAGS (CLICK TO ADD):` box below the search bar. You can click `Post #<id>` in the top-right corner of that box to open the exact Danbooru post in your default web browser. You can also view all of the artwork's tags inside that box—color-coded by Artist, Copyright, Character, General, and Meta—and click any tag to append it to your current search.

### Q: Do I need a Danbooru account to use this application?
**A:** No, the program works right out of the box without an account. However, Danbooru limits anonymous users to searching up to two tags at a time. If you have a Danbooru account (especially a Gold or Platinum account) and enter your credentials in the Credentials tab, you unlock higher rate limits and multi-tag searches.

### Q: How do I find my Danbooru User ID and API Key, and are they stored safely?
**A:** Log in to [https://danbooru.donmai.us/](https://danbooru.donmai.us/) and open My Account, where you can copy your Username and numeric User ID from your profile page. Next, scroll to the bottom of your profile settings, click View next to API Key (or generate a new key), and copy it. Paste your Username, User ID, and API Key into the Credentials tab in the application and click Save Credentials. Your API key is encrypted locally on your PC using the Windows Data Protection API (DPAPI), meaning it is never stored in plain text and can only be decrypted by your Windows user account on your computer.

### Q: Will this slow down my PC while I am playing a game or watching a fullscreen movie?
**A:** No. Each monitor has a `Pause during full screen application` switch (enabled by default) right next to the `Display wallpaper on this screen` switch. Whenever you play a fullscreen game or watch a fullscreen video on a monitor, the wallpaper on that screen automatically pauses all animations, video playback, and background downloads so your game or video gets full system performance.

### Q: How can I check or lower the app's CPU, RAM, or GPU usage?
**A:** You can click `📊 Resource Graph` in the top header of the Settings window at any time to monitor live CPU, Memory, and GPU usage for the wallpaper application alone. If you want to reduce GPU usage further, go to the Display tab and click `V-Sync On` to switch it to `V-Sync Off`, then enter a lower number in the `Target FPS (15 – 240)` box such as `30` or `60`. You can also pause an individual monitor in the Display tab or click Pause Application in the Logs tab to freeze the entire program across all screens immediately.
