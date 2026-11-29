# HyperNav

## Downloads

Home and horizontal Recents gestures with your preferred launcher. Quickstep is included.

| Root manager | HyperOS 3 · Android 16 or 17 | HyperOS 4 · Android 17 |
| --- | --- | --- |
| Magisk | [v4.2.0](https://github.com/N01-r0/HyperNav/releases/tag/v4.2.0-magisk-hyperos3) | [v4.1.1](https://github.com/N01-r0/HyperNav/releases/tag/v4.1.1-magisk-hyperos4) |
| KernelSU | [v4.2.0](https://github.com/N01-r0/HyperNav/releases/tag/v4.2.0-kernelsu-hyperos3) | [v4.1.1](https://github.com/N01-r0/HyperNav/releases/tag/v4.1.1-kernelsu-hyperos4) |

Requires a listed arm64 firmware and Magisk or official KernelSU 3.3.1 with OverlayFS. Disable the old Hy03 LSPosed hook if active. Install the matching ZIP in **Modules** and reboot.

<details>
<summary>Supported HyperOS 3 versions</summary>

| Android | Phone | Region | HyperOS 3 firmware |
| --- | --- | --- | --- |
| 16 | Xiaomi 17 | China | `OS3.0.319.0.WPCCNXM` |
| 16 | Xiaomi 17 | EEA | `OS3.0.302.0.WPCEUXM` |
| 16 | POCO X7 Pro | EEA | `OS3.0.303.0.WOJEUXM` |
| 16 | POCO X7 Pro | Global | `OS3.0.303.0.WOJMIXM` |
| 16 | Xiaomi 17 Ultra | China | `OS3.0.309.0.WPACNXM` |
| 17 | Xiaomi 17 | EEA | `OS3.0.334.0.XPCEUXM`, `OS3.0.335.0.XPCEUXM` |
| 17 | Xiaomi 17 | Global | `OS3.0.337.0.XPCMIXM` |

</details>

<details>
<summary>Supported HyperOS 4 versions · Android 17</summary>

| Phone | Region | Firmware |
| --- | --- | --- |
| Xiaomi 15 | China | `OS4.0.4.0.XOCCNXM` |
| Xiaomi 17 | China | `OS4.0.4.0.XPCCNXM`, `OS4.0.5.0.XPCCNXM`, `OS4.0.6.0.XPCCNXM` |
| Xiaomi 17 | EEA | `OS4.0.3.0.XPCEUXM` |
| Xiaomi 17 | Global | `OS4.0.3.0.XPCMIXM` |
| Xiaomi 17 Pro | China | `OS4.0.6.0.XPBCNXM` |
| Xiaomi 17 Pro Max | China | `OS4.0.8.0.XBLCNXM` |
| Xiaomi 17 Ultra | China | `OS4.0.4.0.XPACNXM`, `OS4.0.5.0.XPACNXM`, `OS4.0.6.0.XPACNXM`, `OS4.0.7.0.XPACNXM` |
| Xiaomi 17 Ultra | EEA | `OS4.0.3.0.XPAEUXM` |
| Xiaomi 17 Ultra | Global | `OS4.0.3.0.XPAMIXM` |
| REDMI Turbo 4 | China | `OS4.0.4.0.XOJCNXM` |
| REDMI Turbo 4 Pro | China | `OS4.0.4.0.XOLCNXM` |

</details>

Android 16 is open for physical-device testing.

[Report an issue](https://github.com/N01-r0/HyperNav/issues)

# Scoped for V3.2:

- Swipe to go home is instantaneous. This needs correction
- Home bs recents reliant on NavstubView -- Needs native path instead
-- Recents flashes home, due to reliance above. Logic needs further correction to improve this or cancel it out completely. 

# 3.1.0

- Added support for native haptics
- Logic added for smoother recents 

# V3.0 whats new?

- Compatability with 101 API, changed from 100

## Set up
- Ensure you have Lsposed installed with api version 101 or 100
- Download apk from releases, install, open & set recommended scopes
- Reboot

# Uninstall
- You can uninstall the apk or via lsposed & then reboot. 


# Please be advised that this is still in testing phases so some compatability might not work. Test on your own accord.

- Please if you have time to submit an issue, I would really encourage this. Ensure to include what V OS you're running & the actual issue you're having.









---

