# Activity Monitor

A calm glance at what your machine is doing.

Open it from the bar when you want the picture — CPU, memory, network, disk, and the processes that actually matter. Close it, and it goes quiet. Nothing sits in the background burning power or attention.

It is built to be easy on your eyes and easy on the computer. One small native reader runs only while the panel is open. No extra daemons. No blinking wall of numbers.

![Compact Activity panel](preview-compact.png)

Need more? Expand for GPU and storage, a live process table, and a little die that matches *your* CPU — performance cores, efficient cores, and low-power islands drawn the way the silicon is laid out.

![Expanded Activity panel](preview-expanded.png)

Hybrid Intel, AMD Zen 5c, and ARM big.LITTLE each get their own shape. Older, even chips stay on a simple grid.

![How Activity draws different CPUs](preview-cpu-layouts.png)

## Install

```bash
omarchy plugin add https://github.com/stappmus/omarchy-activity-monitor.git --enable
```

Or from Setup → Plugins. To turn it off later:

```bash
omarchy plugin disable stappmus.activity-monitor
omarchy plugin remove stappmus.activity-monitor
```

## Using it

- Search the app launcher for **Activity Monitor** to open its detailed window. To install the launcher, run the following commands from the installed plugin directory.

  ```bash
  mkdir -p ~/.local/bin ~/.local/share/applications
  ln -sfn "$PWD/launcher/launch" ~/.local/bin/stappmus-activity-monitor
  install -m 644 launcher/stappmus.activity-monitor.desktop ~/.local/share/applications/
  ```

- To use **Super + Ctrl + Q**, add the following binding to `~/.config/hypr/bindings.lua` if that shortcut is available.

  ```lua
  o.bind("SUPER + CTRL + Q", "Activity Monitor: search apps to close", "stappmus-activity-monitor --close-app")
  ```

- Launch with `stappmus-activity-monitor --close-app` to focus the Processes search. Search by name, PID or window title. Use ↑/↓ to highlight a process and Enter to request closure of its displayed window, or send TERM to a windowless process. Esc leaves close mode.
- Click CPU or RAM in the compact view to select the busiest process for that resource.
- Hover over a graph to read the sample’s age and value. Network and disk graphs show combined traffic in both directions. Each open session starts a new history.
- Task stalls show the kernel’s 10-second average for time with at least one task waiting for memory or I/O.
- Click the bar icon to open. `e` expands, Esc collapses.
- `/` search processes. `j` / `k` move. Click a column header to sort.
- `s` opens settings — update speed, graph history, °C/°F, and whether to estimate process watts.
- Left-click a process to close it. A popup asks first; `x` does the same for the selected row.

Settings are saved with your bar layout and apply immediately.

## A few honest details

Used memory follows Linux available-memory accounting, with cache shown separately because the kernel can reclaim it. GPU memory is what the driver actually reports — shared for integrated, VRAM for discrete. A power-gated GPU clock shows as `IDLE`.

Estimated watts (`~W`) are a share of measured CPU-package energy, not wall power. They only run in the expanded view, and you can turn them off.

If your kernel hides RAPL energy from users, an optional helper package can read it without a password prompt. The plugin never asks for sudo while you are watching the panel.

```bash
makepkg --cleanbuild --install
sudo pacman -Rns omarchy-activity-monitor-power-helper   # to remove it later
```

## ARM (aarch64)

The bundled `activity-sampler` is built for x86-64. On an aarch64 machine, such as Asahi Linux on Apple silicon, rebuild it from source in the plugin directory:

```bash
make -B activity-sampler
```

The optional power helper package stays x86-64 only, because RAPL energy counters exist only on Intel and AMD CPUs.

## Test

```bash
make -B activity-sampler
./test/all.sh
qmllint -I /usr/share/omarchy/shell ActivityController.qml Panel.qml ProcessActionController.qml Sparkline.qml
omarchy plugin validate .
```

Licensed under the MIT License. Started as an Omarchy activity panel and maintained as an independent plugin by Kristoffer Haugland.
