# What command I need to use for streaming video?

- [mpv](https://mpv.io/): `mpv.exe -`
- [ffplay](https://ffmpeg.org/ffplay.html): `ffplay.exe -i -`
- [MPC-HC](https://mpc-hc.org/): `mpc-hc64.exe -`
- [VLC](https://www.videolan.org/vlc/index.html): `vlc.exe -`

If you need to specify full path to executables and path contains space, you need to put quotes around it:

    "C:\Program Files\VideoLAN\VLC\vlc.exe" -

For macOS and GNU/Linux simply omit the `.exe` file extension.

# What packages I need to install on Ubuntu or Debian?

To build on Ubuntu or debian you need need to install following packages:
- g++
- cmake
- qtbase5-dev
