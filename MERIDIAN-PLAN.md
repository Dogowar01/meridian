# Meridian — development plan

## Product principle
Everything important in one place. Nothing unnecessary.

Meridian should stay a calm, practical personal hub. Build on the existing planner rather than replacing it. Keep controls readable and comfortable on a phone, avoid unnecessary setup, and preserve existing schedules and data.

## Existing foundation
- Fixed and flexible time blocks, repeat rules, drag/drop, resizing, and completion.
- Glance, Day, Week, and Month views.
- Categories: Writing, Studio, Apps, Life, Home, Hobbies, and Admin.
- Browser-local storage with backup and restore.
- Installable PWA served through GitHub Pages.

## Visual identity
- [x] Establish a distinctive Signal9-inspired editorial interface: warm ivory and deep slate, restrained burnt-orange accents, elegant display typography, refined card depth, and automatic dark-night palette.
- [x] Rework the dashboard, planner surfaces, controls, forms, and mobile layout to use one coherent visual system.

## Development stages

### Stage 1 — reliability and foundation
- [x] Create a safe development branch.
- [x] Improve service-worker cache versioning and update checks.
- [x] Refresh an already-installed app when a new service worker takes control.
- [x] Complete a mobile comfort pass: 44px touch targets, 16px form controls, safe-area padding, reduced-motion support, and narrow-screen overflow safeguards.
- [ ] Review mobile layouts and existing planner interactions in real browsers/devices.
- [ ] Refine typography, depth, card surfaces, and restrained accent glows without sacrificing readability.
- [ ] Confirm backup/restore behaviour before adding new data types.

### Stage 2 — daily life
- [x] Add a local weather summary to the Today dashboard (Grindelwald, Tasmania).
- [x] Evolve the Glance screen with a clearer Today dashboard structure, local weather, and daily priorities.
- [x] Add three date-specific daily priorities, with completion tracking and automatic inclusion in existing backup data.
- [x] Add a simple daily meal planner for breakfast, lunch, and dinner, saved by date and included in backups.
- [x] Add household tasks with one-off, daily, weekly, and monthly recurrence, completion tracking, and backup support.
- [x] Add a persistent shopping list with check-off and remove controls, included in backups.

### Stage 3 — personal interests
- [x] Add a simple home for writing, photography, studio work, hobbies, and longer-running projects.
- [x] Add a one-tap action to turn a project's next step into a flexible planner block.

### Stage 4 — polish
- [x] Fix flexible block dragging so a moved block is anchored at its dropped time and stays there.
- [x] Refine Today dashboard spacing, card hierarchy, and project scheduling controls.
- [x] Apply visible weather-responsive colour atmospheres to the full daytime app background, with a distinct automatic night background; place the final background override after the main stylesheet so its background cannot be reset.
- [x] Add an initial restrained visual refinement pass.
- [x] Deliver a larger 2.0 visual redesign with a cohesive Signal9-inspired editorial design system and day/night palettes.
- [x] Deliver 2.1 Tokyo After Dark palette: midnight-indigo surfaces, electric cyan, neon magenta, cherry-blossom pink and restrained Tokyo red; preserve existing Meridian layout and workflows.
- [x] Apply 2.1.1 mobile comfort/accessibility CSS pass without changing the underlying data model or planner logic.
- [ ] Test desktop and phone layouts in real browsers/devices (static CSS/markup checks are not a substitute).
- [ ] Verify day/night transitions and weather palette changes in live conditions.
- [ ] Check keyboard, touch, accessibility, and offline behaviour.
- [ ] Keep backup/restore dependable and document any device-sync limitations.
- [ ] Investigate genuinely free iPhone web-push options; do not add a service with ongoing cost or unreliable delivery.

## Important data distinction
GitHub Pages updates the app's code. It does not synchronise personal tasks between devices. Meridian currently stores data separately in each browser using localStorage. Any future cross-device sync must be designed explicitly and must not risk overwriting existing local data.

- [x] Fix 2.1.2 cascade conflict that flattened day/night/weather colours; restore distinct daylight and night palettes with weather-specific colour temperatures while retaining Tokyo accents.

- [x] Fix daylight Glance contrast in 2.1.3: keep the NEXT appointment title and timing light against its dark Tokyo panel.

- [x] Reorder Glance in 2.1.4: place Today's agenda and Where the day goes directly below weather, ahead of priorities and other personal sections.

- [x] Refine the daylight colour system in 2.1.5: replace flat bright blue-white with an atmospheric blue-hour pearl palette, muted lavender haze, softer surfaces, and restrained Tokyo pink/cyan accents; retain weather-specific variations and preserve the dark night theme.

- [x] Add a daily briefing card with next commitment, free time, schedule count, priority completion and household task progress.
- [x] Add a weekly overview pulse with total planned/available time, busiest day, per-day activity bars and overflow warnings in both week layouts.
- [x] Add project status counts/completion progress and a visible overdue household-task count.
- [ ] Reliable iPhone push reminders remain a separate backend task; do not simulate background delivery in the static GitHub Pages app.

- [x] 2.2.0 Industrial Editorial visual overhaul: concrete-grey canvas, graphite header, industrial ochre, oxide red and mineral blue accents, sharper modular panels, restrained surface grain, coordinated day/night palettes, and revised planner/card/form/navigation styling. No data model or planner logic changes.

- [x] 2.2.1 tactile material pass: apply the industrial editorial system at the true end of the cascade; add warm concrete grain, layered surface lighting, stronger directional panel shadows, material-like edges, deep graphite Now/Next contrast, and a warm weather panel. Preserve data and planner logic.

- [x] 2.2.2 masthead contrast correction: dark graphite header with high-contrast ivory date and readable metadata; replace hard offset card/button shadows with layered, softly fading ambient shadows for both day and night.

- [x] 2.3.0 Material Library: add four reusable SVG surface assets (weathered concrete, archival paper, brushed graphite, oxidised paint); apply restrained real texture overlays to the app canvas, editorial cards, weather panel, Now/Next graphite panel, accent bars and planner blocks; precache assets for offline use. SVG textures remain lightweight and scale cleanly. Existing data model and planner logic unchanged.

- [x] 2.3.1 fix material stylesheet cascade placement: move the material overrides after the complete original stylesheet so later legacy rules cannot overwrite them; retain the four precached texture assets and existing user data.

- [x] 2.3.2 replace feTurbulence-dependent SVG textures with explicit vector grain, paper fibres, concrete pores/cracks, graphite scratches and oxide flecks so texture marks render consistently in iOS Safari; increase texture visibility and tile scale.

- [x] 3.0.0 Signal9 Field Journal visual redesign. Research-informed editorial hierarchy, restrained colour roles, strong readable type, flat graphic surfaces and one confident vermilion accent. Remove all generated texture overlays and material simulation; no gradients or fake paper/concrete/metal. Warm chalk day theme, deep ink night theme, mineral teal weather panel, clear Now/Next contrast. Existing application logic and meridian.v1 storage key preserved. Prior texture assets are no longer used or precached.

- [x] 3.1.0 Wada palette 329 visual system: Cream Yellow #FDBF68, Grayish Lavender B #C0A9B3, Cotinga Purple #501345, Slate Color #34454C. Lavender canvas, warm neutral paper surfaces, Cotinga Purple typography/primary actions, Cream Yellow active states and accents, Slate weather/secondary panels. Night palette adapted from same four hues. Contrast roles follow published Wada palette guidance; no synthetic texture assets.

- [x] 3.1.1 Focus the Glance landing page on the timetable, Now/Next, weather, daily briefing, agenda and time allocation. Remove shopping, household/housekeeping tasks, meals and today's priorities from the landing page. Simplify briefing metrics to free time and scheduled blocks. Existing feature functions and stored user data are retained; no data deleted.

- [x] 3.2.0 five-part refinement: Day view workload summary for fixed, flexible, available and pending time; Projects gets a dedicated workspace with next-step scheduling; Plan / Projects / Life navigation; household tasks, meals, shopping and daily intentions grouped in Life; responsive Wada 329 visual refinement. Existing localStorage key and records preserved.


## Stage 5 — make Meridian worth opening
- [x] 3.3.0 Daily welcome: time-aware greeting, a clear date-and-day summary, and a more distinctive daily briefing panel using the existing Wada 329 palette.
- [ ] Review the landing page after real-world use; refine the daily information hierarchy based on what is genuinely useful.
- [ ] Keep the landing page calm and inviting; do not add features merely to fill space.
