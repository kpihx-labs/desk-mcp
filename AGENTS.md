# AGENTS.md desk-mcp

Project context for all AI agents working in this repository.

## KpihX Mantras

Exploration: Problem First, Why before How, Visualization
Architecture: 0 Trust, 100% Control, 0 Magic, 100% Transparency, 0 Hardcoding, 100% Flexibility

## Project Overview

Purpose: Desktop automation MCP (screenshot, mouse/keyboard/scroll, window inspection for AI agents)
Stack: Python (uv), FastMCP (stdio), dbus-python (XDG Portal), xdotool (XWayland input), Pillow
Status: Production v0.2.1
Binaries: desk-mcp serve (stdio), desk-mcp status, desk-mcp screenshot
Remotes: github KpihX/desk-mcp, gitlab kpihx-labs/desk-mcp
PyPI: desk-mcp

## Architecture

AI agent (stdio MCP) to desk-mcp server
  screenshot: XDG Desktop Portal (dbus-python + GLib, GNOME Wayland native)
  mouse/keyboard: xdotool (XWayland)
  window info: xdotool search + getwindowgeometry

Core files: src/desk_mcp/server.py (tools), src/desk_mcp/cli.py (serve/status/screenshot)

Tools: screenshot, get_windows, get_screen, click, double_click, right_click, move_mouse, type_text, key, scroll

## Architecture Rules

* stdio only (no HTTP transport currently; display env vars must be forwarded by MCP host)
* No secrets (no credentials, no auth; desktop access is local-only)
* Agent registration requires DISPLAY, DBUS_SESSION_BUS_ADDRESS, XDG_RUNTIME_DIR, WAYLAND_DISPLAY in MCP config

## Evolution Rules

* New feature: update TODO.md first, propose before acting
* Significant change: update AGENTS.md + README.md + CHANGELOG.md
* Breaking change: bump version in pyproject.toml + entry in CHANGELOG.md
* Destructive/architectural: stop and confirm with KpihX first
* Makefile is the standard task runner (make push, make build, make release)
