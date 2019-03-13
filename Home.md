AudioShortcut creates a pin-able shortcut that will switch the default playback device. This program uses [NirCmd](http://www.nirsoft.net/utils/nircmd.html) to switch devices. This program does not run in the background and only runs when it's is executed.

This program works by downloading and unpacking NirCmd then creating a batch file to run with commands pointing at NirCmd. This batch file is not pin-able so a shortcut is created pointing at CMD.exe to and these batch files. Thus creating a pin-able shortcut that can switch your playback devices. 

When pined to your taskbar, the shortcut will look like so ![Example of AudioShortcut](https://drive.google.com/file/d/1-VQzfDB85zfULfEViSupHlO5JbkoxIfA/view?usp=sharing)