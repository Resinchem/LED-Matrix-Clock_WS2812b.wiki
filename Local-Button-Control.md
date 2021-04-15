## Local Button Control

If you built your clock as described at [ResinChem Tech Blog](https://resinchemtech.blogspot.com/2021/04/ws2812b-led-matrix-clock-scoreboard-and.html) and added the optional button controls, you can control some functions of the clock (primarily display mode, the countdown timer and scoreboard) via these buttons without the need for any external devices.

![buttons](https://user-images.githubusercontent.com/55962781/114888144-faba2f00-9dd6-11eb-84e3-91440812e09e.jpg)

Local buttons might be handy in situations, such as games, where you wish to control the clock timer or scoreboard without needing a separate device, like a phone, tablet or laptop.  For purposes here, I will be referring to the buttons by "color" as seen in the above picture.  But for reference, the button colors, from top to bottom, are Blue, Green and Red.  If you wired your buttons differently or used a different boards/pins, you should assure the proper pin settings in the Settings.h file and adjust the information below accordingly to match your build.  Note that the toggle switch shown in the above photo is used to toggle between the clock mode and the WLED controller.  You can find more info on this in the WLED Dual Controller Option page of the wiki.

## Button Functions
The blue button is used to change the current display mode of the clock and cycles between clock->countdown timer->scoreboard->text display->clock.  The other button functions vary, based on whether the clock is currently in countdown timer mode or scoreboard mode.

![ButtonModes](https://user-images.githubusercontent.com/55962781/114891770-2ab70180-9dda-11eb-84e6-1c2023db67a4.jpg)

Note that if you are using MQTT, changing the clock via the local buttons also updates the MQTT states, so that MQTT/Home Assistant stays in sync with the clock even when manually updated via the buttons.
