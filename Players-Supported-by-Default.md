If your favourite player is not included feel free to open an issue. Please include a working command.

#### MPV (recommended for Windows)
[website](https://mpv.io/)  
command: `mpv $url --alang=$preferred_language --start=0 --quiet --title=$title`

Make sure you have the latest version. For windows you can download it [here](https://sourceforge.net/projects/mpv-player-windows/files/). Ubuntu/Debian will probably install an outdated version of youtube-dl when installing mpv. If you're having issues you may be able to install a newer version with snap or manually.
#### VLC
[website](https://www.videolan.org/vlc/index.html)  
command: `vlc $url --meta-title=$title`
#### IINA (recommended for macOS)
[website](https://iina.io/)  
command: `iina --no-stdin $url`
#### QuickTime (macOS only)
command: `open -a quicktime player $url`
