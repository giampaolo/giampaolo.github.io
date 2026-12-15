---
Title: Playing movies from my laptop on the TV
Date: 2026-12-15
Slug: play-movies-from-laptop-on-tv
Tags: minimalism, python, android
Authors: Giampaolo Rodola
---

In my [previous post](/blog/2026/debloat-degoogle-sony-bravia-tv) I removed
everything Google-related from my old Sony Bravia TV, Chromecast included
(which I never used anyway). This made the TV much faster and more usable.

One thing still bothered me, though: every time I want to watch a movie I copy
it onto a USB stick, then plug it into the TV. I wanted to avoid this, and use
my laptop to stream the movie directly.

## The idea

The TV has VLC installed. It turns out you can tell VLC to read a movie from an
HTTP server (click on `Media` → `Open Network Stream`). The plan is to serve
the movie over HTTP from the laptop, then tell VLC on the TV to play that URL
via the `adb` CLI tool.

![VLC Open Network Stream](/images/vlc-open-network-stream.webp)

## The HTTP server

Python's stdlib provides an HTTP server (`python3 -m http.server`), but serving
the video file is not enough. Every time you seek forward or backward, VLC
drops the connection and asks for the movie from the new position, while
`http.server` always sends it from the beginning, meaning you can't seek
(there's been an [open issue](https://github.com/python/cpython/issues/86809)
about this since 2020). This little script serves the movie from wherever VLC
asks:

```python
# serve.py

import os
import re
import shutil
import sys
from http.server import BaseHTTPRequestHandler
from http.server import ThreadingHTTPServer

PORT = 8099
FILE = sys.argv[1]


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        size = os.path.getsize(FILE)
        m = re.match(r"bytes=(\d+)-", self.headers.get("Range", ""))
        start = int(m[1]) if m else 0
        self.send_response(206)
        self.send_header("Content-Range", f"bytes {start}-{size - 1}/{size}")
        self.send_header("Content-Length", str(size - start))
        self.end_headers()
        with open(FILE, "rb") as f:
            f.seek(start)
            try:
                shutil.copyfileobj(f, self.wfile)
            except (BrokenPipeError, ConnectionResetError):
                pass  # VLC drops the connection on every seek


addr = ("0.0.0.0", PORT)
print(f"serving on http://{addr[0]}:{addr[1]}")
ThreadingHTTPServer(addr, Handler).serve_forever()
```

Run it with:

```console
$ python3 serve.py movie.mkv
```

Then, from another terminal, you can tell VLC to play the stream from the HTTP
server:

```console
$ vlc http://127.0.0.1:8099/movie.mkv
```

This proves the mechanism on the laptop, with no TV involved.

## Setup

Now the TV. As explained in the
[previous post](/blog/2026/debloat-degoogle-sony-bravia-tv#setup), you'll need
to enable `Debug ADB` mode, which lets you run commands on it from the laptop
with `adb` (`sudo apt install adb`). You'll also need the VLC app installed.

## Starting VLC

Let's assume the TV's IP address is 10.0.0.100, and the IP of the laptop is
10.0.0.5. With the HTTP server running, this tells VLC on the TV to play the
movie:

```console
$ adb connect 10.0.0.100:5555
$ adb shell am start -n org.videolan.vlc/.gui.video.VideoPlayerActivity \
    -a android.intent.action.VIEW -d http://10.0.0.5:8099
```

## Subtitles

If you want subtitles, VLC accepts a `subtitles_location` extra, but it wants a
path on the TV: a URL pointing to the laptop is just ignored. So copy the
`.srt` file to the TV first:

```console
$ adb push movie.srt /sdcard/Download/movie.srt
$ adb shell am start -n org.videolan.vlc/.gui.video.VideoPlayerActivity \
    -a android.intent.action.VIEW -d http://10.0.0.5:8099/movie.mkv \
    --es subtitles_location /sdcard/Download/movie.srt
```

## Putting it all together

I turned all of this into a single script. It finds the laptop's IP on the TV's
network, starts the HTTP server, copies the subtitles to the TV if there's an
`.srt` file with the same name, and starts VLC. On `Ctrl+C` it stops VLC and
deletes the subtitles from the TV:

```python
# tvplay.py

import os
import re
import shlex
import shutil
import signal
import socket
import subprocess
import sys
from http.server import BaseHTTPRequestHandler
from http.server import ThreadingHTTPServer

TV_IP = "10.0.0.100"  # <--- CHANGE THIS
PORT = 8099
TV_SRT = "/sdcard/Download/tvplay.srt"
VLC = "org.videolan.vlc"
FILE = os.path.abspath(sys.argv[1])
FSIZE = os.path.getsize(FILE)


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        m = re.match(r"bytes=(\d+)-", self.headers.get("Range", ""))
        start = int(m[1]) if m else 0
        self.send_response(206)
        self.send_header("Content-Range", f"bytes {start}-{FSIZE - 1}/{FSIZE}")
        self.send_header("Content-Length", str(FSIZE - start))
        self.end_headers()
        with open(FILE, "rb") as f:
            f.seek(start)
            try:
                shutil.copyfileobj(f, self.wfile)
            except (BrokenPipeError, ConnectionResetError):
                pass  # VLC drops the connection on every seek


def adb(*args):
    subprocess.run(["adb", *args], check=True)


def laptop_ip():  # the laptop's IP on the TV's network
    with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as s:
        s.connect((TV_IP, 9))
        return s.getsockname()[0]


def main():
    ip = laptop_ip()
    server = ThreadingHTTPServer((ip, PORT), Handler)
    url = f"http://{ip}:{PORT}/"

    adb("connect", f"{TV_IP}:5555")
    cmd = ["am", "start", "-n", f"{VLC}/.gui.video.VideoPlayerActivity"]
    cmd += ["-a", "android.intent.action.VIEW", "-d", url]
    srt = os.path.splitext(FILE)[0] + ".srt"
    if os.path.isfile(srt):  # push subtitles
        adb("push", srt, TV_SRT)
        cmd += ["--es", "subtitles_location", TV_SRT]
    adb("shell", shlex.join(cmd))  # start VLC on the tv

    print(f"playing {FILE}, Ctrl+C to stop")
    # closing the terminal window sends SIGHUP
    signal.signal(signal.SIGHUP, lambda *_: sys.exit(1))
    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
    finally:
        adb("shell", f"am force-stop {VLC}")
        if os.path.isfile(srt):
            adb("shell", f"rm {TV_SRT}")


if __name__ == "__main__":
    main()
```

Save it as `~/bin/tvplay.py` and run it with:

```console
$ python3 ~/bin/tvplay.py movie.mkv
```

## Dolphin right-click menu

Since I use KDE, I also added a "Play on TV" entry to Dolphin's right-click
menu for video files. Save this as
`~/.local/share/kio/servicemenus/tvplay.desktop`, and make it executable
(`chmod +x`), otherwise Dolphin
[ignores it](https://develop.kde.org/docs/apps/dolphin/service-menus/):

```ini
[Desktop Entry]
Type=Service
MimeType=video/*;
Actions=tvplay;
X-KDE-Priority=TopLevel

[Desktop Action tvplay]
Name=Play on TV
Icon=video-television
Exec=konsole -e bash -c 'python3 ~/bin/tvplay.py "$1" || read -rp "press Enter to close"' _ %f
```

It opens a terminal window running the script: hit `Ctrl+C` in it to stop the
movie.

![Dolphin Play on TV](/images/dolphin-play-on-tv.webp)
