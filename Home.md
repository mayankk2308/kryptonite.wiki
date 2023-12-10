![Header](https://github.com/mayankk2308/kryptonite/blob/main/Resources/Header.png)
![Script Version](https://img.shields.io/github/release/mayankk2308/kryptonite.svg?style=for-the-badge)
![macOS Support](https://img.shields.io/badge/macOS-10.13.4+-orange.svg?style=for-the-badge) ![Github All Releases](https://img.shields.io/github/downloads/mayankk2308/kryptonite/total.svg?style=for-the-badge) [![paypal](https://www.paypalobjects.com/digitalassets/c/website/marketing/apac/C2/logos-buttons/optimize/34_Yellow_PayPal_Pill_Button.png)](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=mayankk2308@icloud.com&lc=US&item_name=Development%20of%20Kryptonite&no_note=0&currency_code=USD&bn=PP-DonationsBF:btn_donate_SM.gif:NonHostedGuest)

I will likely make no updates to Kryptonite going forward. Instead I have made the patches available for incorporation directly in OCLP, for which I have opened a github issue: https://github.com/acidanthera/bugtracker/issues/2154

Please track the above issue for future updates.

------------------------------------------

Kryptonite enables external GPUs on Macs using Thunderbolt 1 and 2 without compromising on Mac security features such as **System Integrity Protection**, **FileVault**, and **Authenticated-Root**. Unlike [PurgeWrangler](https://github.com/mayankk2308/purge-wrangler), which requires these security features disabled and modifies kernel extensions on the root volume, **Kryptonite** injects patches via EFI and performs them in memory, when the offending kernel extensions load. This project supercedes the PurgeWrangler system.

## Basics
Kryptonite is just a **kernel extension** that leverages [Lilu](https://github.com/acidanthera/Lilu) for kext and process patching libraries. Both these kexts are then injected via [OpenCore](https://github.com/acidanthera/OpenCorePkg) bootloader to successfully apply patches in memory on modern macOS versions. This allows users to use eGPUs with all security features enabled.

## Getting Started
An index of contents is available on the right side of this page. Please check out the guides and documents provided there to begin. Before moving on, I recommend to keep the following in mind:
1. Read **everything carefully**.
1. If you have questions, see [FAQ](https://github.com/mayankk2308/kryptonite/wiki/FAQ) first.
1. If you don't understand something, ask on [egpu.io](https://egpu.io).
1. If you are purchasing an eGPU, read up on the compatibility requirements first.

Start with the [Installation Guide](https://github.com/mayankk2308/kryptonite/wiki/Installation-Guide). It will take you through all the necessary steps you need to get your setup working.

## License
This project is licensed under [GPL-3.0](https://github.com/mayankk2308/kryptonite/blob/main/LICENSE.md), while its underlying dependencies such as [OpenCore](https://github.com/acidanthera/OpenCorePkg) and [Lilu](https://github.com/acidanthera/Lilu) are licensed under BSD-3-Clause license.

## Credits

### Software and Frameworks
- [Apple](https://www.apple.com) for macOS.
- [acidanthera](https://github.com/acidanthera/) and it's contributors for [OpenCore](https://github.com/acidanthera/OpenCorePkg).
- [acidanthera](https://github.com/acidanthera/) and it's contributors for [Lilu](https://github.com/acidanthera/Lilu).

### Patchwork
- [@mayankk2308/@mac_editor](https://egpu.io/forums/profile/mac_editor/) for:
  - Thunderbolt patches for native eGFX support on **macOS 10.13.4-10.15.1**.
  - Updated Thunderbolt patches for native eGFX support on **macOS 10.15.1+**.
  - Bypass for Thunderbolt driver compatibility (**IOPCITunnelCompatible**) checks on **macOS 10.13.4+**.
- [@goalque](https://egpu.io/forums/profile/goalque/) for support for NVIDIA eGFX on **macOS 10.13.4+**.
- [@rgov](https://github.com/rgov) for Ti82 Thunderbolt patches - adapted for [Lilu](https://github.com/acidanthera/Lilu) by [@mac_editor](https://egpu.io/forums/profile/mac_editor/).