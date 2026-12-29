# Tridex-Configs
Configuration Files for a Voron Tridex (IDEX Mod'ed Trident)

This is a spinoff from Joseph Greiner's Tridex Configs.  https://github.com/joseph-greiner/tridex_mods

Based on the original Tridex build files. https://github.com/FrankenVoron/Tridex

.
.
.

Remember to go through the Config files and make any changes needed for your specific build.
Comment out anything that does not fit your setup, uncomment what you need.
Change stepper and fan pin locations and other items as required.

.
.
.

Here is a summary of fixes and changes:


1. Dual-Extruder Temperature & Cooling Fixes
• Independent Hotend Temps (M104 / M109): Fixed a bug where explicit T0/T1 temperature commands were overwritten by the currently active extruder, stopping T1 from jumping to T0's temperature when parked.
• Independent Part Cooling Fans (M106 / M107 / _SET_PRINT_FANS_SPEED): Separated T0 and T1 part cooling fans in PRIMARY mode (turning the parked toolhead's fan off) while automatically keeping them synced in COPY and MIRROR modes.

2. Copy, Mirror & Non-AFC Stability Fixes
• Fixed COPY / MIRROR Mode Activation: Updated ACTIVATE_COPY_MODE and ACTIVATE_MIRROR_MODE to re-activate CARRIAGE=0 as PRIMARY before switching CARRIAGE=1 into COPY/MIRROR, eliminating Klipper's "Must activate another carriage as PRIMARY first" error.
• Protected T0–T3 During Parallel Prints: Guarded T0–T3 so virtual tool calls emitted by OrcaSlicer during COPY/MIRROR prints are acknowledged without knocking CARRIAGE=1 out of sync.
• Fixed T2 Macro Crash & Console Spam: Gated T2+ tool indices in _UPDATE_GUI_COLOR_VAR behind printer.AFC is defined (preventing The value 'T2' is not valid for MACRO errors on non-AFC setups) and moved the "AFC defined..." console log inside the AFC check in _ACTIVATE_TOOL.

3. Pause, Resume, Cancel & Print End Workflows
• Tool-Specific Front-Side Pause (PAUSE): Overrode PAUSE so T0 parks front-left and T1 parks front-right just off of the ooze guard for easy filament change access. (Will need to edit position for your printer)
• Automatic Nozzle Scrub on Resume (_IDEX_RESUME): Added automatic _NOZZLE_SCRUB wiping before Mainsail returns the nozzle to the print.
• Clean Cancel & Print End Parking (_IDEX_CANCEL & PRINT_END): Added a safe Z-hop on cancel, decoupled COPY/MIRROR modes if active, parked both T1 and T0 at their side endstops, reset offsets, and updated Mainsail's UI indicator back to T0.

4. Filament Loading, Unloading & Exhaust Fan Automation
• Tip-Forming Unload (unload_filament): Added a forward purge followed by a rapid initial snap-retract and brief cooling pause to clear heat-crept bulges and form a clean pointed tip.
• Manual Filament Prep & Park Buttons (PREPARE_FILAMENT_LOAD & SCRUB_AND_PARK): Added one-click Mainsail buttons (with optional TEMP preheat and COOL shutoff parameters) to move the active toolhead to its front-side loading spot and scrub/park it afterward.
• Automated Exhaust Fan & Chamber Temp Control (M141, M191, M106 P3, _EXHAUST_FAN_OFF_TIMER): Config to allow OrcaSlicer's chamber temp ceiling (M141) and air filtration (M106 P3) into Chamber_Temp and Filter_Fan, plus a 10-minute post-print shutoff timer. (Ensure your fan pins are set correctly)

5. Heated Chamber
• Support for optional chamber heater, compatible with fan changes above.

6. OrcaSlicer Single-Profile IDEX & Dashboard Layer Fix
• Single Profile for All Modes ({imex_mode}): Enabled per-plate switching between PRIMARY, COPY, and MIRROR in OrcaSlicer using print_mode="{imex_mode}" and max(...) bed/chamber temperature selection across active extruders.
• Accurate Layer Reporting (SET_PRINT_STATS_INFO): Configured OrcaSlicer to send exact total and current layer numbers so Mainsail/Fluidd correctly show layers during toolchange Z-hops, pause, and other times when Z-Height is not the same as the current layer.
