# What command I need to use for streaming video?

- [mpv](https://mpv.io/): `mpv.exe -`
- [ffplay](https://ffmpeg.org/ffplay.html): `ffplay.exe -i -`
- [MPC-HC](https://mpc-hc.org/): `mpc-hc64.exe -`
- [VLC](https://www.videolan.org/vlc/index.html): `vlc.exe -`

If you need to specify full path to executables and path contains space, you need to put quotes around it:

    "C:\Program Files\VideoLAN\VLC\vlc.exe" -

For macOS and GNU/Linux simply omit the `.exe` file extension.

# How to install deb file on Ubuntu or debian?

    sudo dpkg -i rclone-browser_1.2-1_amd64.deb
    sudo apt install -f -y

# How to make GUI to use Ubuntu default theme?
# What packages to install on Ubuntu or Debian for building from source?

To build on Ubuntu or Debian install following:

    sudo apt install g++ cmake qtbase5-dev
