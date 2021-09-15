# Kernel Extension Configuration
You can control **Kryptonite**'s behavior using NVRAM boot-args specified either via OpenCore **config.plist** located in the `EFI/OC` folder on your bootloader disk or manually. The kernel extension supports the following boot arguments:

| Boot Arg | Description |
| :----------------: | :------------ |
| `-krydisable` | Disables **Kryptonite** on boot. |
| `-krydbg` | Enables debugging for **Kryptonite**. Must be used alongside `-liludbg`. |
| `-krybeta` | Enables **Kryptonite** on beta/untested versions of macOS. Must be used with `-lilubeta`. |
| `krygpu=` | Provide GPU vendor to patch for. Must be `AMD` or `NVDA`. |
| `krytbtv=` | Provide Thunderbolt NHI version. Required for **macOS ≤ 10.15**. Must be `1` or `2`. |

If you use the **Kryptonite Installer**, it will automatically configure the kernel extension according to your system.