---
title: "wispr-assist"
type: projects
url: /en/projects/wispr-assist/
---
A small Linux helper that makes Wispr Flow dictation hands-free: a wake word
starts it, silence stops it, and the text is sent with Enter when the right
window has focus. It is an unofficial helper, not affiliated with Wispr.

## The problem

Dictating instructions to a coding agent still needed three key presses: one
to start, one to stop and one to submit. With the hands on something else,
that is three interruptions per message.

## How it works

1. **Wake word:** openWakeWord listens offline for "hey jarvis". Nothing
   leaves the machine.
2. **Start:** a virtual keyboard (Linux `uinput`) presses Wispr Flow's
   dictation key.
3. **Stop:** energy-based silence detection presses the key again.
4. **Submit:** when the transcript arrives on the clipboard and the focused
   window matches the target (by default the OpenCode terminal), it presses
   Enter. The focused window is read from Wispr's GNOME extension over D-Bus.

It runs as a systemd user service.

## Decisions

- **`uinput` instead of a display-server API:** key injection then works the
  same on Wayland and X11.
- **A full keymap on the virtual device:** a device with only two keys is not
  treated as a keyboard by libinput and Chromium.
- **Restart Wispr Flow when needed, at most once a minute:** Wispr Flow
  looks for keyboards only at startup, so it does not see a virtual keyboard
  created later.

## Status

A single Python script (numpy, SoundCard, python-uinput, openWakeWord,
ONNX Runtime) written for my own setup on GNOME. There are no tests.
