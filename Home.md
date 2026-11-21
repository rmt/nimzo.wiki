# Nimzo (Nim Zones Wayland Compositor)

## Zones, Workspaces & Outputs

Nimzo lets you define zones relative to the output on your workspace, and windows will fit into them or align with them if fixed size.

* Windows stay on the output, on the workspace, and in the zone where you place them, until you move them.
* You can drag & drop windows within zones, you can have multiple windows in a zone and cycle between them.  Zones can overlap.
* You can have a center/focus zone and swap windows in/out.
* Outputs can disconnect or power-off, and windows will be restored to their original output and positions when the output returns.  Suspend/resume works as expected, even if all outputs disconnect.
* Each output has its own set of workspaces, and we implement enough of SWAY's IPC protocol to make Waybar work nicely.

Here's a simple screenshot with two outputs vertically arranged (click to enlarge):

<a href="https://github.com/user-attachments/assets/3a64988f-1024-443e-8a3c-ad2636002dc0"><img width="640" height="630" alt="nimzo_zones_example" src="https://github.com/user-attachments/assets/3a64988f-1024-443e-8a3c-ad2636002dc0" /></a>

## Security Features

- No sensitive operations are permitted by normal sway clients.
- Instead, privileged clients are defined in the config file and launched at startup or with key bindings.

Important: waylock/zig has an [open issue](https://codeberg.org/ifreund/waylock/issues/134), use swaylock until it's fixed.