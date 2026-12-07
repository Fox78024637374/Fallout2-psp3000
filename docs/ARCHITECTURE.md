# Architecture

See main README section "Как устроено".

Key files:
- src/svga.cc - video path (PSP branches)
- src/psp_gu.cc - GU display, paletted textures
- src/psp_input.cc - pad to mouse/keyboard
- src/psp_log.h - logging to psp_video.log

Rendering: 8-bit scene 640x480 -> 8-bit composite + cursor -> T8 textures split into 5x2 blocks of 128x256 -> GU scales to 480x272.

