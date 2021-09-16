You can further configure your setup according to your needs. This page includes some common configurations users may want to change. For manual changes to configurations, you will need to edit `EFI/OC/config.plist` file. This location should be on your OpenCore/Kryptonite volume. I recommend using [ProperTree](https://github.com/corpnewt/ProperTree) to edit `config.plist`.

## Skip OpenCore Boot Picker
By default, when booting via **OpenCore**, you will get a boot picker that has a configured timeout. If you want to skip the boot picker, follow these steps:
1. In **config.plist**, set `Misc > Boot > Timeout` to `0` or `false`.
1. In **config.plist**, set `Misc > Boot > ShowPicker` section to `0` or `false`. 
1. Reboot while holding `OPTION` key to bring up the default Apple boot picker.
1. Navigate to the `Kryptonite` boot disk and press `CTRL + ENTER` to make it the default boot volume from now on if it wasn't already.

Note that you can freely change your boot volume via macOS or Bootcamp. It will still boot via **OpenCore**.

## Disable NVIDIA Discrete GPU (Requires iGPU)
If you are using an AMD eGPU with a Mac that has a discrete NVIDIA GPU, display outputs may not work on the eGPU. To fix this, you can disable the discrete GPU. This is only applicable for macs with dual GPUs, such as MacBook Pros:
1. Configure the bootloader to power off the NVIDIA GPU. Follow instructions [here](https://dortania.github.io/OpenCore-Install-Guide/extras/spoof.html). Use the **DeviceProperties** approach on that page.
1. Switch mux to iGPU:
  ```shell
  sudo nvram FA4CE28D-B62F-4C99-9CC3-6815686E30F9:gpu-power-prefs=%01%00%00%00
  ```
  Sometimes this may not work. A good indicator that it worked is that when you boot, the boot chime is heard but there is a small delay before the display backlight comes on. If it does not work, there is no other option but to retry.
  You can switch mux back to normal as follows:
  ```shell
  sudo nvram FA4CE28D-B62F-4C99-9CC3-6815686E30F9:gpu-power-prefs=%00%00%00%00
  ```