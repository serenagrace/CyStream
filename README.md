# CyStream

MJPEG/WebRTC capture streaming for Cynthia. Requires CyCapture and CyAPI.

## Getting started

Use Cynthia 2.1+ and Python 3.11. Install FFmpeg, merge into `plugins.toml`,
and restart through Cynthia's non-root environment:

```toml
plugins = ["serenagrace/cystream"]
```

Dependencies are resolved automatically. Configure capture and `cyapi.ports`;
`/video_feed` serves the viewer. Publish only intended routes through a secured
reverse proxy.

## FAQ

**What does WebRTC need?** An NVIDIA driver, FFmpeg's `h264_nvenc`, and the
matching [MediaMTX executable](https://github.com/bluenviron/mediamtx/releases)
on `PATH`. Cynthia starts it; do not run a second MediaMTX service.
Without it, the viewer falls back to MJPEG.

**Are SSIM, inputs, and Twitch built in?** No. Add CyCV, CyNX, or Cynthia Twitch
for those optional features.

**Does this host the documentation site?** No. Static docs remain available
independently of Cynthia.

[Streaming and network setup](https://serenegrace.io/docs/cynthia/plugins/cystream/).
Licensed under [GPL-3.0-or-later](LICENSE).
