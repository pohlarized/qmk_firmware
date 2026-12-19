# QMK for Ploopy A+

This fork adds support for the Ploopy A+ under `keyboards/ploopyco/aplus/`.
Unless a prompt explicitly names another device, target `ploopyco/aplus/rev2_001` with keymap `default`.

## Scope and Static Files

Default edits target layout and feature mapping in `keyboards/ploopyco/aplus/keymaps/default/keymap.c`.
Also update `keyboards/ploopyco/aplus/rev2_001/via.json` whenever a change affects VIA-exposed controls (see VIA Policy below), and update `keyboards/ploopyco/aplus/keymaps/default/config.h` only when changing layer counts or persisted user config.

Treat these files as static hardware/platform code. Do not modify them unless explicitly requested:

- `keyboards/ploopyco/aplus/config.h` (grounded `UNUSABLE_PINS`, SPI/I2C/TMAG5273 pins and addresses, PMW3360, RGB, drag-scroll, and gesture constants)
- `keyboards/ploopyco/aplus/mcuconf.h` (RP2040 `I2C0` enabled, `I2C1` disabled)
- `keyboards/ploopyco/aplus/post_rules.mk` (`tmag5273wheel.c`, `pmw3360`, `rgblight`, optional `CONSOLE_ENABLE`)
- `keyboards/ploopyco/aplus/rev2_001/keyboard.json` (direct matrix pins, WS2812 `vendor` driver on `GP17`)
- `keyboards/ploopyco/ploopyco.h` and `keyboards/ploopyco/ploopyco.c`
- `keyboards/ploopyco/common/tmag5273wheel.h` and `keyboards/ploopyco/common/tmag5273wheel.c`
- `modules/drashna/pointing_device_gestures/` (external submodule enabled by `keyboards/ploopyco/aplus/keymaps/default/keymap.json`)

## Build and Verification

- **Compile:** `qmk compile -kb ploopyco/aplus/rev2_001 -km default` (produces an RP2040 `.uf2` image).
- **Tests:** No automated unit tests exist for this keymap. Verify changes by compiling.
- **Features:** `VIA_ENABLE = yes` is enabled in `keyboards/ploopyco/aplus/keymaps/default/rules.mk`. `os_detection`, `rgblight`, `pointing_device`, `mousekey`, `extrakey`, `nkro`, and `bootmagic` are enabled in `keyboards/ploopyco/aplus/info.json`.
- **Debug console:** Disabled by default. Enabling `dprintf` output requires uncommenting `CONSOLE_ENABLE = yes` in `post_rules.mk` and `debug_*` flags in `keyboard_post_init_user()`.
- **Bootloader:** Hold Bottom Left (`[0, 0]`) while plugging in USB.

## Physical Layout and Matrix

The matrix is `1 x 8` direct-pin. `LAYOUT(...)` argument order does **not** match matrix column order:

| Arg | Matrix | Position | Fixed Hardware Note |
| :--- | :--- | :--- | :--- |
| 1 | `[0, 1]` | Top Left Left | |
| 2 | `[0, 2]` | Top Left | |
| 3 | `[0, 3]` | Top Right | |
| 4 | `[0, 4]` | Top Right Right | |
| 5 | `[0, 0]` | Bottom Left | Bootmagic bootloader key |
| 6 | `[0, 5]` | Bottom Right | |
| 7 | `[0, 6]` | Knob Left | Hardcoded in `pointing_device_task_user()` to suppress left wheel scroll while held |
| 8 | `[0, 7]` | Knob Right | Hardcoded in `pointing_device_task_user()` to suppress right wheel scroll while held |

## Layers and Coupling Invariants

- **Layers (3 total):** `0` (`LAYER_NAV_RIGHT_HANDED`), `1` (`LAYER_NAV_LEFT_HANDED`), `2` (`LAYER_CONTROL`). Entering `LAYER_CONTROL` automatically enables `is_drag_scroll` in `layer_state_set_user()`.
- **Layer count:** Keep `DYNAMIC_KEYMAP_LAYER_COUNT` in `keymaps/default/config.h`, `dynamic_keymap.layer_count` in `info.json`, and `WHEEL_LAYER_COUNT` in `keymap.c` equal (currently `3`).
- **Custom keycodes:** `DPI_CONFIG` (`QK_KB_0`) and `DRAG_SCROLL` (`QK_KB_1`) come from `ploopyco.h`. Keymap keycodes in `enum my_keycodes` start at `QK_KB_2` and must match the exact index order of `customKeycodes` in `rev2_001/via.json`.
- **VIA sync:** Keep `enum via_gesture_value` (`id_gesture_action = 1`, `id_layer_colour = 2`, `id_wheel_mode = 3`, `id_wheel_speed = 4`), `enum gesture_action`, `enum wheel_mode`, `enum scroll_speed_index`, `hires_div_options`, `tick_options`, `drag_options`, and `scroll_presets` in `keymap.c` synchronized with `menus` in `rev2_001/via.json`.
- **EEPROM layout:** `EECONFIG_USER_DATA_SIZE` in `keymaps/default/config.h` (currently `45`) and `sizeof(user_config_t)` (`4`) are enforced by `_Static_assert` in `keymap.c`. Update `EECONFIG_USER_DATA_SIZE` when changing persisted user data fields. Changing C defaults does not overwrite existing device EEPROM until `eeconfig_init_user()` runs.
- **Gestures:** `pointing_device_gestures[]` is intentionally all `KC_NO`. Runtime actions execute in `pointing_device_gestures_trigger()` using `gesture_actions[0..7]` (`E`, `SE`, `S`, `SW`, `W`, `NW`, `N`, `NE`) and `run_gesture_action()`.
- **Scroll wheels and drag scroll:** Wheel 0 is left (`TMAG5273 D0`) and wheel 1 is right (`D1`). `keymap.c` overrides weak `ploopy_dragscroll_divisor_{h,v,macos}()` from `ploopyco.c` so runtime speeds (stored `x100`) and `scroll_speed_preset` apply. Scroll, zoom modifier, gesture chords, and drag-scroll divisors branch on `detected_host_os()`.
- **RGB indicators:** 2 WS2812 LEDs use `RGBLIGHT_LAYERS_RETAIN_VAL` and `RGBLIGHT_VAL_STEP 63` (4 brightness steps). Layer colors live in RAM for VIA editing, `OPTION_CHANGED_LAYER_COLOUR` stays in flash, and brightness persists in rgblight EEPROM (not `user_config_t.led_brightness_reserved`).

## VIA Policy

- **Custom JSON required:** This firmware already requires loading the custom definition at `keyboards/ploopyco/aplus/rev2_001/via.json`. Do not avoid editing `via.json` or skipping VIA integration to preserve stock compatibility.
- **Support VIA by default:** Add VIA support (`via.json` and `via_custom_value_command_kb()`) for new custom keycodes, options, and configurable behaviors whenever feasible.
- **Flag VIA issues:** When a requested change would cause significant problems or limitations with VIA, state the conflict and impact explicitly.
- **Announce JSON reloads:** Whenever an edit requires loading a new definition into VIA (changes to `via.json` menus, options, custom keycodes, value IDs, or layer count), state explicitly in the response that the updated JSON must be reloaded in VIA.

