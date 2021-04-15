If you done much of anything with your own LED strips, you are likely familiar with the excellent WLED program by AirCookie.  WLED offers over 100 different lighting patterns and effects (see the current list [here](https://github.com/Aircoookie/WLED/wiki/List-of-effects-and-palettes), some of which look great on a matrix display).

![matrix_wled](https://user-images.githubusercontent.com/55962781/114942454-8e5d2100-9e12-11eb-9cd6-8a2d72af1e05.jpg)

And while WLED has native integration into Home Assistant, it has a great web and mobile interface in its own right.

![WLED_Interface_small](https://user-images.githubusercontent.com/55962781/114942750-fe6ba700-9e12-11eb-88cc-e68719f19ce1.jpg)

Unfortunately, the one thing WLED can't do (yet) is display text, so it won't work for the clock.  But to get double-duty out of your matrix, you can simply add a second controller and a toggle switch to alternate between the LED signal sent to the matrix pixels.

![buttons](https://user-images.githubusercontent.com/55962781/114888144-faba2f00-9dd6-11eb-84e3-91440812e09e.jpg)

I mounted my toggle switch along side the control buttons, but this isn't required.  If you are interested in this option, information on building the WLED controller can be found at [Building your own LED Light Strip Controller](https://resinchemtech.blogspot.com/2021/01/building-your-own-led-light-strip.html).

Information on how to wire up the second controller can be found at the end of the matrix build details at [Resinchem Tech Blog](https://resinchemtech.blogspot.com/2021/04/ws2812b-led-matrix-clock-scoreboard-and.html)