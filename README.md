# Meridian

A Signal9 day planner. Single-file HTML PWA, no build step.

- **Fixed blocks** stay at a set time and can repeat daily, on weekdays or weekly.
- **Flexible blocks** fill the gaps between fixed blocks in queue order, flowing from the current time today.
- Glance, Day, Week and Month views. Drag to move, drag the bottom edge to resize (long-press on touch).
- Areas: Writing, Studio, Apps, Life, Home, Hobbies, Admin.
- Data is stored in each browser/device (localStorage). Back up and restore from Settings; data does not currently sync between devices.
- Installed app code checks for GitHub Pages updates and refreshes when a new service-worker version takes control.

Keyboard: ←/→ change date, T today, G/D/W/M views, N new block, Ctrl/⌘+Z undo.

Deploy: GitHub Pages from the `main` branch root.
