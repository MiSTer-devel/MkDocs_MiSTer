MiSTer has support for a wide variety of input devices. It also has options to configure these devices to fit your needs in addition to several quality of life features across most, sometimes all, cores. Here is a breakdown of some special configurations for various input devices like spinners, gamepads, joysticks, and keyboards.

MiSTer has a set of standard features for USB/Bluetooth gaming controllers:

* Auto Fire
* Mouse emulation from your joystick
* Up to 6 player support

## Default Joystick Player Assignment Method

* After a core starts, press a button on any connected controller to make it the Player 1 gamepad/joystick
* Press a button on a second controller to make it the Player 2 joystick (if supported by the core)
* Keep going for assigning Player 3, Player 4, etc...
* If you assigned the players in the wrong order, it's easy to start over, just go to the On-Screen Display's secondary menu (press Right after going into the OSD) and select "Reset player assignment" to start all over again.
* If you reset the core, it also resets the player assignments.

Please note; if a controller doesn't seem to work, it's possible you will need to reboot the MiSTer into the Menu core, and define the inputs for that controller if it hasn't been done already. Also, if the controller attached has the same Product ID and Vendor ID as seen by the linux system, you may not be able to use two of them at the same time. It depends upon how the controller is made to work.

## Advanced Joystick Player Assignment Method

There is now an alternate method to do joystick player assignment manually based upon the vendor ID and product ID of the USB device (e.g. an an arcade cabinet with two usb encoder joysticks and the one on the right always being assigned to player 2). To use this manual joystick player assignment feature you can assign it by one of three identification methods:

1. For bluetooth devices connected wirelessly, you would use the bluetooth MAC address.
2. For wired devices you would typically use the VendorID and ProductID.
3. For multiple devices that share the same VendorID and ProductID, you would want to use the USB port location.

The easiest way to get this information is, after enabling debug on MiSTer.ini, to either [open up a console connection](../advanced/console.md){target=_blank} or SSH into your MiSTer as root and run `killall MiSTer; /media/fat/MiSTer` to watch the debug output whenever you plug or unplug a usb device. Then you would enter that information into your MiSTer.ini with [the instructions provided in the section](https://github.com/MiSTer-devel/Main_MiSTer/blob/master/MiSTer.ini){target=_blank} that starts with `Permanently assign specific controller to specific player.`.

## Auto Fire

Any defined button supports the auto fire feature. To activate auto fire, press and hold the desired button and then quickly press and release the button defined as `BUTTON OSD`(for joystick) or `KBD TOGGLE`(for keyboard). To increase the autofire rate on that button, repeat the the same procedure. To disable autofire continue stepping that button through rates until it displays that autofire is now disabled on that button. Using this method, each button may have its own autofire rate.

By default, MiSTer allows autofire rates of 10 hz, 15 hz, and 30 hz to be used. If you'd like to set custom rates, this can be done by modifying the MiSTer.ini file. Custom rates are defined by adding or modifying the autofire_rates line. Custom rates will be rounded down to the nearest rate that repeats cleanly at 60 Hz. You may find that some games work better with certain rates, and that other rates (particularly 30hz) are too fast for certain games to process.

`autofire_rates=7.5,10,15,20,30`

Advanced users may set a custom autofire rate as a pattern of button presses and releases. Prefix the pattern with 0b, and input 0 for each frame for which the button should be released, and 1 for each frame for which it should be held.

`autofire_rates=0b000011111`

This line would configure a single autofire rate in which the button is held for five frames, released for four frames, and the cycle then repeats. You can freely mix numeric and pattern-based rates in your autofire_rates line. MiSTer will ignore any rates it is unable to properly process.

### (Advanced) Built-in Custom Rates

As a convenience to players of shooting games (which often favor very particular autofire rates) one custom rate has been included which can be accessed using a special keyword rather than having to calculate the custom pattern. Simply include the value where you would normally place a custom rate or pattern in your `autofire_rates=` line. Others may be added in the future as they are recommended by the community or the user who maintains autofire gets better at shooting games.

| Value       | Target Game   | Resulting Rate |
| ----------- | ------------- | -------------- |
| GUNFRONTIER | Gun Frontier  | 6.67 Hz        |

### Auto Fire and the Joystick/D-pad

By default, autofire does not apply to the d-pad/joystick. If you wish to override this behavior and allow directional inputs to use autofire, add `autofire_on_directions=1` to your MiSTer.ini

## Maximum number of players

MiSTer (as a framework) supports _up to_ 6 players on separate controllers via USB or Bluetooth.

The total number however can be further constrained by the core. For instance, as of January 2026, you can use up to 2 of these controllers with the Saturn core.

If available in the core, you might be able to combine these with more via [SNAC](#serial-native-accessory-convertor-snac).

## Mouse emulation

Your joystick can emulate mouse if the required button "Mouse Emu" has been defined when you defined your inputs in the Menu core. Hold the `Mouse Emu` button and ++alt+m++, Mouse Left/Right/Middle Btn will emulate the mouse functions. When Mouse emulation is activated, the left analog stick (if defined earlier) will be switched to pointer functions for the mouse. Press `BUTTON OSD` while holding `Mouse Emu` to toggle mouse emulation permanently. In permanent mouse emulation the `Mouse Emu` button becomes a sniper button with smaller pointer movements. Only the buttons defined for mouse emulation will be switched. Other joystick buttons will continue to act as regular joystick buttons. Thus, if your game pad has many buttons, you can have both mouse and joystick in one game pad at the same time (useful for some games, like Walker on Amiga).

## What devices are supported?

Generally speaking, any normal USB HID compatible input device should work. Keyboards, arcade spinners, usb adapters for original controllers such as the Raphnet and Daemonbite retro adapters, and even modern console controllers like the DualSense PS5 controller. There is even the Serial Native Accessory Connector, if you have one of the Analog or Digital IO add-on boards, which on supported cores allows you to use original hardware controllers, such as lightguns, which would normally only work with the original system and require zero lag to function.

## Serial Native Accessory Convertor (SNAC)

SNAC adaptors allow you to connect original hardware controllers and peripherals to the MiSTer cores. The cores which support SNAC connections have been specially built to have serial connections exposed to specific pins on the DE10-Nano. That means when you pull the trigger on the NES Zapper while aiming at your CRT, the signals travel almost instantly, similar to how they would on original hardware.

## Using a Lightgun

In addition to SNAC support for using lightguns with their original system's core, MiSTer also supports several USB/Bluetooth lightguns. Examples include GUN4IR, Guncon 2, Guncon 3 and the Wiimote.  
These can be used with various cores, ie they can act as a Zapper in the NES core, a Guncon 1 in the PSX core etc.

Additional information on Guncon 2 support can be found here [https://github.com/NolanNicholson/GunCon2-MiSTer](https://github.com/NolanNicholson/GunCon2-MiSTer){target=_blank}

### Lightgun Calibration

The lightgun needs to be calibrated in each core:

* Press the ++f10++ key while the OSD is open to show the calibration screen, follow the prompt to shoot each edge of the image
* It is recommended to load a game and calibrate to the edges of the image, rather than the entire (widescreen) TV
  
### Lightgun Joy1/Joy2 assignment

* This setting needs to match the player number your lightgun is currently assigned within the core. See [Default Joystick Player Assignment Method](#default-joystick-player-assignment-method)
* Some systems had their lightguns connect to player 2, eg NES, SNES, Genesis. Many games from these systems will also work with the lightgun assigned as player 1 (Joy1), however some require a normal controller as player 1 and the lightgun as player 2 (Joy2). 

### Wiimote Settings

Per default, the data from the Wiimote is filtered and Gyroscope data is used during Ir Tracking loss,
when a Wii MotionPlus is found.

To calibrate the Gyroscope, the Wiimote must be placed flat down on a stable surface. Wait for the Info message.
Test the function of the Gyroscope by obscuring the Ir sensor with one hand.

The Gyroscope can be disabled in case an "off-screen pose" has to be achievable quickly.

`wiimote_gyro` - Deactivate the Gyroscope by setting this to `0`. Default is `1`
`wiimote_gyro_timeout` - Amount of milliseconds for keeping motion alive after Ir tracking loss. Default is `5000`

The filter removes Jitter but has the potential of introducing 8ms of lag.

`wiimote_filter` - Set to `0` to disable Jitter removal filter. Default is `1`

### PSX Lightgun Mapping

| Guncon    | Justifier   | Mapping               |
| --------- | ------------| --------------------- |
| Trigger   | Trigger     | O (Gun Fire:Negcon A) |
| A (Left)  | Start       | Start (Gun A)         |
| B (Right) | Rear Button | X (Gun B:Negcon I)    |

**OSD Settings**

* Pad1: GunCon or Justifier (set based on Game)

### SNES Lightgun Mapping

| SuperScope | Justifier | Mapping       |
| ---------- | --------- | ------------- |
| Fire       | Trigger   | A (SS Fire)   |
| Cursor     |           | B (SS Cursor) |
| Pause      | Start     | Y (SS Pause)  |

**OSD Settings**

* 'Input Options' menu
    * Super Scope: Joy2
    * Super Scope Btn: Joy
    * Gun Type: (Set based on game)

### NES Lightgun Mapping

| Zapper  | Mapping         |
| ------- | --------------- |
| Trigger | Zapper/Vaus BTN |

**OSD Settings**

* 'Input Options' menu
    * Periphery: Zapper (Joy2)
    * Zapper Trigger: Joystick

### Genesis / Sega CD Lightgun Mapping

| Menacer      | Justifier | Mapping |
| ------------ | --------- | ------- |
| Trigger      | Trigger   | A       |
| Top Button   |           | B       |
| Lower Button |           | C       |
| Pause        | Start     | Start   |

**OSD Settings**

* 'Input' menu
    * Gun Control: Joy2
    * Gun Fire: Joy

### Master System Lightgun Mapping

| Phaser  | Mapping |
| ------- | ------- |
| Trigger | Fire 1  |

**OSD Settings**

* 'Input' menu
    * Gun Control: Joy1
    * Gun Fire: Joy
    * Gun Port: Port 1

### Atari 7800 Lightgun Mapping

| XG-1 light gun | Mapping |
| -------------- | ------- |
| Trigger        | Fire 1  |

**OSD Settings**

* 'Peripherals' menu
    * Port1 Input: Lightgun
    * Gun Control: Joy1
    * Gun Fire: Joy
 * 'Audio & Video' menu  
    * Show Overscan: Yes

## Using A Mouse

You can also use a mouse for various purposes on the MiSTer. The main purpose for mouse support is for use with some computer cores which had mice.

You can also use the mouse as an emulated lightgun. The same principles behind doing this applies to a wiimote with a powered sensor bar. You can do this by pairing your wiimote to the MiSTer and it will be used as a Mouse when paired.

![type:video](videos/mouse-lightgun.mp4)

You can also use a mouse for a paddle style controller if you'd like.

## Are gaming keyboards worth it?

High performance and expensive keyboards and mice aren't advantageous to use for MiSTer. They won't give any major or even minor significant benefits. Additionally, these devices often have too many functions and many virtual devices cluttering the input subsystem which may introduce input lag or be complete unresponsive. They may also prevent other devices, such as gamepads, from working. So if you experience problems with your gaming keyboard, try a simpler keyboard instead to see if that resolves the issue. General advice is not to go out and buy a specialty gaming keyboard for MiSTer specifically, it may end up being a waste of money.

## What about rumble support?

Rumble / controller vibration has recently been added to the Game Boy core, the Game Boy Advance core, and, of course, the Playstation core. With regards to the Playstation core you will need to make sure your controller's rumble is upported. You can test rumble support on your controller at the menu core by holding the "L" button and pressing the "X" or "Y" face buttons (assuming an SNES-style layout) to test each of the two motors. Controllers have to be in X-Input mode in order to work with rumble reliably.

## What about PlayStation 3-5, Xbox 360 and Xbox One, Switch, and third party Bluetooth gamepads?

The ideal wireless solution for these gamepads are third party USB dongles such as the 8BitDo retro receiver (specifically the 8BitDo Wireless Bluetooth Adapter) or a name brand Bluetooth 4.x/5.0 receiver. The 8BitDo receiver supports Bluetooth PlayStation, Xbox, Wii, Switch, and 8BitDo gamepads without using the Bluetooth setup menu. One 8BitDo Bluetooth receiver will pair to one controller at one time. If multiple controllers are required for multiplayer games, multiple 8BitDo receivers are needed, however regular Bluetooth pairing does not have this limitation.

8BitDo receivers may introduce lag, limited range, line of sight connection issues compared to Bluetooth 5.0 adapters (including TP-Link and Asus). The main appeal of 8BitDo receivers is ease of use and quick pairing. 8BitDo receivers act as a controller themselves as a compatibility layer between your paired gamepad and whatever the USB host. Bluetooth adapters by comparison pair your gamepad directly as a device to the MiSTer. No matter what controller you connect, the 8BitDo presents itself as the same controller. This means that some features like the PS5 controller's mute button and touchpad are not be available, whereas using Bluetooth 5.0 has a lesser chance of limited compatibility, until support is added to the framework and Linux by the development team to support every feature.

Grey and Orange (brick decorated) 8BitDo USB Adapters are functionally the same after using the latest firmware. Gamepads may switch to different input modes using hotkeys for different functionality (depends upon the model of controller, some have a switch on the back, like the 8BitDo SN30 Pro 2). Documentation on 8BitDo's site doesn't specify this, but the firmware update log does.

* X-Input mode: Hold SELECT+UP for 3 seconds.
* PSC (Playstation Classic) mode: Hold SELECT+DOWN for 3 seconds. This is useful for gamepads which are limited in buttons (12 total; DPAD counts as 4) and need to access the MiSTer OSD menu. Note that the OSD menu should not be assigned when configuring buttons in the main MiSTer menu core, as the L+R+START combination will bring up the OSD while in the cores. The combination is hard-coded in MiSTer specifically for 8Bitdo adapters. You may also lose auto-fire/mouse functionality in this mode.

Alternative 8BitDo adapters, such as the 8BitDo console Retro Receivers (SNES, NES, Genesis) are always in X-Input mode when connected via Micro USB.

## JammaSD support

MiSTer supports the use of a JammaSD by detecting if the pressed buttons are from Player 1 or 2. You first have to configure player 1 in main menu (as a joypad) (and also remap it in cores if needed). Player 2 inputs will be auto defined, like if it was a second identical joypad. MiSTer also supports a second JammaSD being plugged in for Player 3 and 4. JammaSD support was added with a VID/PID that should be the same across all devices, but if your device has a different VID/PID, you can adjust it in the MiSTer.ini file using the jamma_vid/jamma_pid/jamma2_vid/jamma2_pid options.
