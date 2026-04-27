# KL-OST-Downloader
KL OST Downloader — a clean desktop GUI for searching and downloading video game soundtracks. Search by game name, browse results, pick MP3 or FLAC, and grab full albums in one click. Built with Python and Tkinter. Windows standalone, no install required. By Kyle Lenout (@KYLEN_OUT).
🎷 KL OST Downloader

A clean desktop GUI for searching and downloading video game soundtracks.
The companion tool to my retro game music remix YouTube channel.

<p align="center">
  <img src="icon_source.png" alt="KL OST Downloader" width="180">
</p>
<p align="center">
  <strong>Windows standalone — no install required</strong><br>
  Built by <a href="https://x.com/KYLEN_OUT">Kyle Lenout (@KYLEN_OUT)</a>
</p>

What it does
Search for video game soundtracks by name, browse results, pick your preferred format (MP3, FLAC, or others), and download full albums with one click. Clean dark-mode GUI with progress tracking, recent downloads, and drag-and-drop URL support.
For personal use only.
Features

🔍 Search by game name or paste a soundtrack URL directly
📥 Download full albums with a single click
🎵 Format selection — MP3, FLAC, OGG, or any available
📊 Live progress bar with track count (e.g. 5/20)
⏹ Cancel mid-download — stops cleanly at the next file boundary
📂 Auto-open folder when downloads complete
🕐 Recent downloads list — last 10 albums with re-download / open folder shortcuts
💾 Persistent preferences — remembers your last folder, format, and window size
🎨 Lo-fi aesthetic — warm amber accent, monospace font, dark theme

Quick Start
Just want to use it (recommended)

Go to the Releases page (or grab dist/KL OST Downloader.exe from this repo)
Download KL OST Downloader.exe
Double-click to run — no installation needed


Note: Windows SmartScreen may warn about the unsigned .exe on first launch.
Click More info → Run anyway. This is normal for unsigned executables.

Run from source
If you'd rather run the Python source directly:
bash# 1. Install dependencies
pip install requests beautifulsoup4

# 2. Run the GUI
python khinsider_gui.py
Requires Python 3.7+ on Windows, macOS, or Linux.
Build the .exe yourself
The build/ and dist/ folders are included in this repo for transparency, but you can rebuild from source:
bash# Build script handles PyInstaller install, dependency check, icon embedding, and packaging
python build_exe.py
Output: dist/KL OST Downloader.exe (~15-25 MB single-file executable).
To regenerate the icon from a source PNG:
bashpip install Pillow
python make_icon.py
Usage

Search — type a game name in the search bar and press Enter
Pick a result — double-click any soundtrack in the results list to populate the ID field
Choose format — MP3 (default), FLAC, FLAC/MP3 fallback, OGG, or any
Choose folder — click Browse... to pick where to save (or use the default)
Hit Download — watch the progress bar and log

You can also paste a full soundtrack URL directly into the Soundtrack ID field — the app auto-extracts the album ID.
Preferences
Settings are saved to ~/.kl_ost_downloader.json:
SettingDescriptionlast_folderLast-used download folderformatLast-used format preferencewindow_geometryWindow size and positionauto_open_folderOpen folder when download completesrecent_downloadsLast 10 successful downloads
Repository Structure
.
├── khinsider_gui.py        # The Tkinter GUI (main entry point)
├── khinsider.py            # Underlying download script (by obskyr)
├── build_exe.py            # PyInstaller build automation
├── make_icon.py            # PNG → multi-res ICO converter
├── icon_source.png         # Source icon image
├── app_icon.ico            # Pre-generated multi-resolution icon
├── build/                  # PyInstaller build artifacts
├── dist/                   # Built executable output
└── README.md               # This file
Credits

GUI, packaging, branding, and feature additions by Kyle Lenout (@KYLEN_OUT)
Underlying scraping logic (khinsider.py) by obskyr — used and bundled with attribution

About Kyle Lenout
I make modern genre remixes of retro and indie video game soundtracks — bossa nova, lo-fi, city pop, smooth jazz, and more. Saxophone-heavy. Cozy vibes only.

🎵 YouTube — @KyleLenout
🐦 Twitter / X — @KYLEN_OUT
☕ Support on Ko-fi

License & Disclaimer
This tool is provided for personal use only. It wraps the open-source khinsider.py script as a GUI for convenience.
Users are responsible for ensuring their downloads comply with the source site's terms of service and applicable copyright law in their jurisdiction. The author of this GUI does not host, distribute, or own any of the music files this tool can access — it is a frontend for a third-party site.
If you enjoy a soundtrack, please consider buying it directly from the composer or publisher. Many indie composers sell their OSTs on Bandcamp.
