AudioShortcut creates a pin-able shortcut that will switch the default playback device. This program uses [NirCmd](http://www.nirsoft.net/utils/nircmd.html) to switch devices. This program does not run in the background and only runs when it's executed.

This program works by downloading and unpacking NirCmd then creating a batch file to run with commands pointing at NirCmd. This batch file is not pin-able so a shortcut is created pointing at CMD.exe and these batch files. Thus creating a pin-able shortcut that can switch your playback devices. 

When pinned to your taskbar, the shortcut will look like so ![Example of AudioShortcut](https://github.com/lpbuccil/AudioShortcut/blob/master/Pictures/Taskbar.png)

![Example of AudioShortcut 1](https://github.com/lpbuccil/AudioShortcut/blob/master/Pictures/Application.png)