# Feature Summary: i3 Virtual Display Interactive Loop

## Request
Modify `@bin/i3-virtual-display` to keep returning to the Rofi menu after a selected option is completed. The script should only exit if the selection was made while holding the Ctrl key (i.e., `Ctrl+Enter`).

## Solution / Implementation Details
To support the interactive loop and the conditional exit on `Ctrl+Enter`, we refactored the shell script as follows:

1. **Rofi Custom Keybindings**:
   Rofi has a default `kb-accept-custom` key binding mapped to `Control+Return`. In dmenu mode, this is disabled by passing `-kb-accept-custom ''`, and `Ctrl+Return` is explicitly bound as a custom key `-kb-custom-1 "Ctrl+Return"`.
   - Normal acceptance (`Enter`) exits Rofi with code `0`.
   - Custom acceptance (`Ctrl+Enter`) exits Rofi with code `10`.
   - Cancel/Escape exits Rofi with code `1`.

2. **Refactored Script Architecture**:
   - Extracted the main core execution logic into a `run_action()` function.
   - Introduced an `update_menu()` function to dynamically re-evaluate the process PIDs (using `pgrep`) and re-build the menu options in each loop iteration. This ensures the status list (e.g. `pid:<number>` vs `not running`) is up-to-date in the menu.
   - If a CLI parameter is supplied (e.g. `./i3-virtual-display start-all`), it runs the action once and exits immediately (non-interactive mode).
   - If no arguments are passed, it runs in a `while true` loop.
   - The loop checks the exit code `ret` of the `rofi` command:
     - `ret = 1`: user cancelled (Escape). Breaks and exits the script.
     - `ret = 0`: user pressed Enter. Runs the selected action and loops back.
     - `ret = 10`: user pressed `Ctrl+Enter`. Runs the selected action and then breaks/exits.
   - Introduced a brief `sleep 0.5` at the end of each iteration to let newly-spawned/killed processes settle so they are correctly detected by `pgrep` on the next iteration.

## Hunk-by-Hunk Code Changes

### Added helper functions and menu updater
```bash
# Helper to update process statuses and reconstruct menu
update_menu() {
	XVFB_PID=$(pgrep -f "${XVFB_PROCESS}")
	WM_PID=$(pgrep -f "${WM_PROCESS}")
	X11VNC_PID=$(pgrep -f "${X11VNC_PROCESS}")
	PLAYWRIGHT_MCP_PID=$(pgrep -f "${PLAYWRIGHT_MCP_PROCESS}")
	CHROME_PID=$(pgrep -f "${CHROME_PROCESS}")

	menu="start-all: Start Start Xvfb + fluxbox (display :${DISPLAY_NUM}, ${RESOLUTION}) + x11vnc (port ${VNC_PORT}) + Playwright MCP (port 8931) + Browser
...
"
}
```

### Extracted Case Block into `run_action`
```bash
run_action() {
	local action=$1
	case "$action" in
	start-all) ... ;;
	...
	esac
}
```

### Main Entrypoint with Interactive Loop
```bash
action=${1:-""}

if [ -n "$action" ]; then
	update_menu
	run_action "$action"
else
	while true; do
		update_menu
		selection=$(echo -e "$menu" | rofi -width 500 \
			-kb-accept-custom '' \
			-kb-custom-1 "Ctrl+Return" \
			-dmenu -p 'Virtual Display (Ctrl+Enter to quit after action)')
		ret=$?

		if [ "$ret" -eq 1 ]; then
			break
		fi

		action=$(echo "$selection" | cut -d ':' -f 1)
		run_action "$action"

		if [ "$ret" -eq 10 ]; then
			break
		fi

		# Briefly wait for processes to start/stop before updating status PIDs
		sleep 0.5
	done
fi
```
