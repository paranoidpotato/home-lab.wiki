## QMK Setup
* install qmk msys [QMK MSYS](https://msys.qmk.fm/)
* setup build env `qmk setup`
* keymaps are stored in the `keyboards/` directory

## Useful QMK commands
### Set qmk_firmware to a new home directory
``` bash
qmk setup -H "C:/Users/USERNAME/Documents/GitHub/qmk_firmware"
```

### Create a new keymap
``` bash 
qmk new-keymap -kb <keyboard_name>
```
### Compile
``` bash
qmk compile -kb <keyboard> -km <keymap>
```
default Ex: 
``` bash 
qmk compile -kb <keyboard> -km default 
```
gmmk pro with user defined config named `aesser11` Ex:
``` bash
qmk compile -kb gmmk/pro -km aesser11
```
### Flash
``` bash
qmk flash -kb <keyboard> -km <keymap>
```

### Putting keyboard into dfu/bootloader mode 
* my keymap uses `fn` + `r`
* default gmmk pro keymap uses this method: Unplug your keyboard, hold down the `Spacebar` and `B` at the same time, plug in your keyboard and wait a second before releasing the keys

#### Alternative methods
* Hold down both `shift` keys and press `Pause`
* Hold down both `shift` keys and press `B`
* Unplug your keyboard, hold down the top or bottom left key (usually `Escape` or `Left Control`) and plug in your keyboard
* Press the physical `RESET` button, usually located on the underside of the PCB
* Locate header pins on the PCB labeled `RESET` and `GND`, and short them together while plugging your PCB in

## References
### Docs
* https://config.qmk.fm/#/
* https://docs.qmk.fm/#/newbs
### Repos
* https://github.com/qmk/qmk_firmware
* https://msys.qmk.fm/
* https://github.com/qmk/qmk_toolbox
### Gmmk Pro Specific
* https://www.reddit.com/r/glorious/comments/nuvo9w/input_latency_gmmk_pro/
* https://www.pcgamingrace.com/pages/product-guides?guide=GMMK_PRO#How-To-Use
* https://www.reddit.com/r/glorious/comments/qidnto/the_best_way_to_fix_gmmk_pro_input_latency_with/
### Drop ALT Specific
* 