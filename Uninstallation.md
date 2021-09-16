Booting directly into your boot volume via Apple boot picker (`OPTION` key on boot) is sufficient to remove effects of the patches provided in OpenCore. However, see below for a complete uninstall.

## Uninstall Process
1. Boot you Mac while holding `OPTION` key.
1. Using arrow keys, highlight your macOS boot volume (NOT Kryptonite/OpenCore disk).
1. Press `CTRL + ENTER` to set your macOS boot volume as default boot target.
1. After booting, remove the Kryptonite/OpenCore partition.
1. [Reset NVRAM](https://support.apple.com/en-us/HT204063).