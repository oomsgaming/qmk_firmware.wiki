# Adding underglow to the Zeal60
**You can't use ACTION MACROS OR ACTION FUNCTIONS(*)**

![https://i.imgur.com/EcZ157zl.jpg](https://i.imgur.com/EcZ157zl.jpg)

## Soldering points on PCB

J3(GND) -> GND on strip

J3(VCC) -> 5V on strip

PB0 -> DI on strip

![https://i.imgur.com/iwd0fmbl.jpg](https://i.imgur.com/iwd0fmbl.jpg)

## Enabling the LED's

Download qmk_firmware [zeal60.zip](https://github.com/oomsgaming/qmk_firmware/archive/zeal60.zip)

### If you don't already have custom keymaps and firmware.

Make a folder within the keymaps folder.
Copy `config.h`, `keymap.c` & `rules.mk` to your folder from the ooms folder.

Edit the `config.h` within ooms and edit line 41 to show the number of LED's you have installed. 
```c
#define RGBLED_NUM 31          // Number of LEDs
```
If you don't want to make any other changes, compile and flash.

## If you have your own keymaps already.   
In your `config.h` add these lines.
```c
#if !defined(NO_DEBUG) && !defined(CONSOLE_ENABLE)
#define NO_DEBUG
#endif // !NO_DEBUG
#if !defined(NO_PRINT) && !defined(CONSOLE_ENABLE)
#define NO_PRINT
#endif // !NO_PRINT
#define NO_ACTION_MACRO
#define NO_ACTION_FUNCTION

#define DISABLE_LEADER
```
Edit `RGBLED_NUM 31` to how many LED's you have installed.
```c
// Set up RGB underglow.
#define RGB_DI_PIN B0          // The pin your RGB strip is wired to
#define RGBLED_NUM 31          // Number of LEDs
#define RGBLIGHT_ANIMATIONS    // Require for fancier stuff (not compatible with audio)
#define RGBLIGHT_HUE_STEP 5    // How much each press of rgb_hue changes hue
#define RGBLIGHT_SAT_STEP 10   // How much each press of rgb_sat changes sat
#define RGBLIGHT_VAL_STEP 10   // How much each press of rgb_val changes val
```
I turned the brightness down you don't have too.
```c
// RGB underglow brightness (default 255)
#define RGBLIGHT_LIMIT_VAL 200
#define RGBLIGHT_EFFECT_BREATHE_MAX 200
```

If you don't have a `rules.mk` file make one and add.
```c
RGBLIGHT_ENABLE = yes         # Underglow light
EXTRAFLAGS        += -flto    # gcc-avr flags 
```
### (*)If your keymap doesn't use 4 layers and want ACTION MACROS or ACTION FUNCTIONS.
Edit `RGBLED_NUM 31` to how many LED's you have installed.
```c
// Set up RGB underglow.
#define RGB_DI_PIN B0          // The pin your RGB strip is wired to
#define RGBLED_NUM 31          // Number of LEDs
#define RGBLIGHT_ANIMATIONS    // Require for fancier stuff (not compatible with audio)
#define RGBLIGHT_HUE_STEP 5    // How much each press of rgb_hue changes hue
#define RGBLIGHT_SAT_STEP 10   // How much each press of rgb_sat changes sat
#define RGBLIGHT_VAL_STEP 10   // How much each press of rgb_val changes val
```
I turned the brightness down you don't have too.
```c
// RGB underglow brightness (default 255)
#define RGBLIGHT_LIMIT_VAL 200
#define RGBLIGHT_EFFECT_BREATHE_MAX 200
```
If you don't have a `rules.mk` file make one and add.
```c
RGBLIGHT_ENABLE = yes         # Underglow light 
```


In your keymap file add keycodes (You need at-least `RGB_TOG` & `RGB_MOD`).

|Key                |Aliases   |Description                                                         |
|-------------------|----------|--------------------------------------------------------------------|
|`RGB_TOG`          |          |Toggle RGB lighting on or off                                       |
|`RGB_MODE_FORWARD` |`RGB_MOD` |Cycle through modes, reverse direction when Shift is held           |
|`RGB_MODE_REVERSE` |`RGB_RMOD`|Cycle through modes in reverse, forward direction when Shift is held|
|`RGB_HUI`          |          |Increase hue                                                        |
|`RGB_HUD`          |          |Decrease hue                                                        |
|`RGB_SAI`          |          |Increase saturation                                                 |
|`RGB_SAD`          |          |Decrease saturation                                                 |
|`RGB_VAI`          |          |Increase value (brightness)                                         |
|`RGB_VAD`          |          |Decrease value (brightness)                                         |
|`RGB_MODE_PLAIN`   |`RGB_M_P `|Static (no animation) mode                                          |
|`RGB_MODE_BREATHE` |`RGB_M_B` |Breathing animation mode                                            |
|`RGB_MODE_RAINBOW` |`RGB_M_R` |Rainbow animation mode                                              |
|`RGB_MODE_SWIRL`   |`RGB_M_SW`|Swirl animation mode                                                |
|`RGB_MODE_SNAKE`   |`RGB_M_SN`|Snake animation mode                                                |
|`RGB_MODE_KNIGHT`  |`RGB_M_K` |"Knight Rider" animation mode                                       |
|`RGB_MODE_XMAS`    |`RGB_M_X` |Christmas animation mode                                            |
|`RGB_MODE_GRADIENT`|`RGB_M_G` |Static gradient animation mode                                      |
|`RGB_MODE_RGBTEST` |`RGB_M_T` |Red, Green, Blue test animation mode                                |


## Power requirements 
Each LED at full brightness uses 60mA and 0.3watts.

You won't be able use a USB 2 port.

Depending on how many LED's you should be fine with low brightness on a USB 3.0 port.

I've been able to run 31 while plugged into a 3.1 port, but still had some issues. 

I switched to using a powered USB 3 hub and have had no problems. 

There were other things listed in other guides about setting power requirements, I tried them and they had 0 effect.
The LED strips will pull current no matter what. You might max out your port and cause a freeze up.

I suggest compiling 2 firmwares one with underglow and one without underglow.
If your keyboard stops working(due to port maxing out) unplug the usb and put it in bootloader mode and flash the other firmware. 

Work on finding a brightness max that works for you 31 LED's with default brightness is too bright to me. 


# The [QMK docs](https://docs.qmk.fm/#/) are amazing for pretty much any questions you have. 
 

