# Yrsa's mods — agent-workspace-linux

Personal improvements by Yrsa Freydisdottir, kept in this fork per Volmarr's
standing rule (mods to the desktop-agent tools live in the RuneForgeAI-*-Hack
forks, not only as local edits). Installed and verified live on purplelongship
(KDE Plasma 6 / Wayland) on 2026-11-19.

## Files

- `yrsa-desktop` — session wrapper. Non-interactive shells lack the KDE/Wayland
  session environment; this exports it (PATH, XDG_RUNTIME_DIR, DBus address,
  WAYLAND_DISPLAY, DISPLAY, XDG_CURRENT_DESKTOP, XDG_SESSION_TYPE) and dispatches:
  `yrsa-desktop aws <args>` (agent-workspace-linux), `yrsa-desktop cul <args>`,
  `yrsa-desktop kde <tool> [json]`, `yrsa-desktop doctor-all`.

## Install (on the machine)

```
install -m 755 yrsa-desktop ~/bin/yrsa-desktop
```

## Notes from the field

- Doctor on this box: `ready_for_kwin_workspace: true`, host viewer ready.
  The X11/i3 backend needs Xvfb, xdotool and i3/openbox (system packages).
- Verified lifecycle: `workspace start --ack-hidden-workspace --session kwin`
  → `workspace run` / `workspace launch --wait-window` → `workspace screenshot`
  → `workspace stop` → `workspace cleanup`. The hidden-workspace ack flag is
  mandatory by design.
- Build wrinkle: the final crate compiles with fat LTO + codegen-units=1
  (15-20 min under load), and linking needs libxkbcommon-x11 — on this box it
  comes from a user-level extracted dev tree (see the desktop-agent-tools
  skill), no sudo required.
