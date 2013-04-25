For the most part I try to stick to a vanilla setup and roll with the changes, but
there are certain new tricks this old dog has issues learning.

# Gnome-tweak-tool
* Shell:
 * Show date in clock = On
* Theme:
 * Menus Have Icons = On
* Windows:
 * Action on title bar double-click = Toggle Shade
 * Window focus mode = Sloppy
 * Modifier to use for modified window click actions = Alt

# Update keybindings
* Alt+F1 - Alt+F4 = Switch to workspace N
* Alt+Q = Close window

# Unbreak sloppy focus

Sloppy focus now waits for a pointer rest. Fix with "gsettings set org.gnome.shell.overrides focus-change-on-pointer-rest false"

[Source](https://twitter.com/esm/status/296329337559465984)

# Shell Extensions
* [AlternateTab](https://extensions.gnome.org/extension/15/alternatetab/)
* [Frippery Bottom Panel](https://extensions.gnome.org/extension/3/bottom-panel/)
 * Lock to 4 workspaces
* [Frippery Move Clock](https://extensions.gnome.org/extension/2/move-clock/)
* [Frippery Panel Favorites](https://extensions.gnome.org/extension/4/panel-favorites/)
* [No Topleft Hot Corner](https://extensions.gnome.org/extension/118/no-topleft-hot-corner/)
* [Quit Button](https://extensions.gnome.org/extension/156/quit-button/)
* [Remove Accessibility](https://extensions.gnome.org/extension/112/remove-accesibility/)
* [system-monitor](https://extensions.gnome.org/extension/120/system-monitor/)

Then, apply [my own local hacks to Frippery](https://github.com/deadmoose/frippery)
