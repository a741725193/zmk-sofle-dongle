Press and release debounce both default to **3 ms**. A previously saved value takes precedence. To change it, set `debounce / ms` to 3 under Advanced Settings in DYA Studio and save.

---

# Debounce Adjustment

**Last updated: 2026/12/22**

The default debounce value is **3 ms** and can be adjusted from **1 to 20 ms**. **A smaller value lowers key response latency, but places higher demands on the mechanical performance of the switches**: noisy or slow switches may chatter, double-type or miss presses at very low values, in which case the debounce time should be increased; with good switches you can try 1–3 ms. The value is persisted across reboots and synced to both halves.

### With keys (layer 1)

- Hold layer 1 with `&mo 1`.
- On layer 1, the default-layer **Ctrl** position on the bottom row (2nd key from the left) is `Debounce -` (1 ms down per press).
- The default-layer **Win** position on the bottom row (3rd key from the left) is `Debounce +` (1 ms up per press).
- Values clamp at 1 ms and 20 ms. `Debounce -` and `Debounce +` also appear under the Misc category in DYA Studio's keymap editor.

### With DYA Studio

1. Flash the firmware with this feature and connect the keyboard over USB or Bluetooth.
2. Open DYA Studio and go to the **Settings** tab.
3. Expand **Advanced Settings** below Power Management.
4. Expand the `debounce` section and edit `ms` (1–20). The value is written to RAM first.
5. Click **Save** in the `debounce` section to persist it to flash; **Discard** reverts unsaved edits and **Reset** restores the default 3 ms.
6. If the list is empty, click **Reload** in Advanced Settings. If `debounce` is still missing, make sure the latest firmware with the registered `debounce` custom subsystem is flashed.

> The `debounce` section has Central / Peripheral sources. Editing Central or using the keys syncs to the other half automatically; editing only Peripheral changes the peripheral half alone.

---

- [Chinese](README.md)
- [English](README_EN.md)

# Update List

- 2024/12/21
  1. Added support for zmk-studio (just refresh the left hand to use).
- 2024/10/24
  1. Modified power supply mode to reduce power consumption.
  2. Fixed the automatic shut-off feature for RGB power supply.
 
-2026/6/22
The keyboard now supports key remapping via DYA STUDIO. Chinese users should contact the seller to obtain the Chinese version of the DYA STUDIO installer. This PC software offers better key remapping functionality than ZMK Studio. Website: https://studio.dya.cormoran.works/ https://studio.dya.cormoran.works/

> If your keyboard was updated before October 24, please update to the latest firmware.
> 
---
# Contact Me

For 3D printed model files or any issues and malfunctions with the keyboard, please contact 380465425@qq.com

# Sofle Keymap


<img src="keymap-drawer/eyelash_sofle.svg" >
