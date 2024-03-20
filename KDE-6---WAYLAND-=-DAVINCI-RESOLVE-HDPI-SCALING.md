To enlarge the fonts on davinci resolve with screens with 4k resolutions use this setting before starting davinici resolve:
**QT_AUTO_SCREEN_SCALE_FACTOR=1**

start davinci resolve directly from the terminal:

**QT_AUTO_SCREEN_SCALE_FACTOR=1 /opt/resolve/bin/resolve**

or modify start ap with icon:
nano $HOME/.local/share/applications/DaVinciResolve.desktop modify the line "Exec=" with:

**Exec=env QT_AUTO_SCREEN_SCALE_FACTOR=1 /opt/resolve/bin/resolve %u**

in kde settings in the display menu, change the scale as you want and davinci resolve will adapt.


