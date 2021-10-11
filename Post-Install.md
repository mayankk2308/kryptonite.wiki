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
1. Reboot system after setting your mux in the step above.
1. Disable system sleep (display sleep with still work):
   ```shell
   # Save your current settings
   pmset -g > pmset_config.txt
   
   # Disable sleep
   sudo pmset -a sleep 0 && sudo pmset -a hibernatemode 0 && sudo pmset -a disablesleep 1 && sudo pmset -a standby 0
   ```
   
   To restore settings:
   ```shell
   sudo pmset -a sleep 1 && sudo pmset -a hibernatemode <value in saved config> && sudo pmset -a disablesleep 0 && sudo pmset -a standby 1
   
   # Double-check everything matches pmset_config.txt you saved above
   ```

Note that disabling the discrete GPU has other consequences as well. For example, you will be unable to set your display brightness in macOS.

## Enable iGPU in Bootcamp
Edit `config.plist` and set `Booter -> Quirks -> SignalAppleOS` to `true`.

Rebooting should now enable iGPU in Bootcamp.

## SSDT Override for Bootcamp (Suggested in [#10](https://github.com/mayankk2308/kryptonite/issues/10))
Not tested to work. I'd suggest DSDT for now.
~1. Download compiled SSDT from [here](https://github.com/dortania/OpenCore-Legacy-Patcher/raw/d1f545e356ab011593ed62a683a7b610e222bceb/payloads/ACPI/SSDT-PCI.aml).
1. Copy this `.aml` file into `EFI/OC/ACPI` directory.
1. Edit `config.plist` to add the `.aml` file to `ACPI > Add`. See [ACPI section here](https://dortania.github.io/OpenCore-Install-Guide/config.plist/penryn.html) for an example of how it should look. Make sure the file name matches what you have in the previous step.
1. In `config.plist` add the `BUF0 to BUF1` patch to `ACPI > Patch`. It should look like [this](https://egpu.io/wp-content/uploads/2021/09/SSDT-BUF0-Patch.png).

Your SSDT override is ready.~

## DSDT Override for Bootcamp
This can be helpful in eliminating `error 12` in Windows when allocating resources for eGPUs. SSDT overrides are a better and safer mechanism however, but the end result should be same.

1. Create and compile your modified DSDT file (`.aml` file extension) using [this tutorial](https://egpu.io/forums/pc-setup/fix-dsdt-override-to-correct-error-12/#post-716). There may be a pre-compiled modified DSDT for your Mac which could be used as well.
1. Place your compiled DSDT `.aml` file in `EFI/OC/ACPI` directory.
1. Edit `config.plist` to add your `.aml` file to `ACPI > Add`. See [ACPI section here](https://dortania.github.io/OpenCore-Install-Guide/config.plist/penryn.html) for an example of how it should look. Make sure the file name matches what you have in the previous step.

Your DSDT override is ready.