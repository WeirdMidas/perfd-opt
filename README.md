# perfd-opt

**A high-performance, native systemless optimization module for Snapdragon devices with Adreno GPUs**

## Overview

The previous [Project WIPE](https://github.com/yc9559/cpufreq-interactive-opt), automatically adjust the `interactive` parameters via simulation and heuristic optimization algorithms, and working on all mainstream devices which use `interactive` as default governor. The recent [WIPE v2](https://github.com/yc9559/wipe-v2), improved simulation supports more features of the kernel and focuses on rendering performance requirements, automatically adjusting the `interactive`+`HMP`+`input boost` parameters. However, after the EAS is merged into the mainline, the simulation difficulty of auto-tuning depends on raise. It is difficult to simulate the logic of the EAS scheduler. In addition, EAS is designed to avoid parameterization at the beginning of design, so for example, the adjustment of schedutil has no obvious effect

While the project [WIPE v2](https://github.com/yc9559/wipe-v2) focuses on meeting performance requirements when interacting with APP, while reducing non-interactive lag weights, pushing the trade-off between fluency and power saving even further for devices with HMP. However, with perfd-opt we seek an alternative to EAS, which involves `QTI Boost Framework`  and extends the ability of override custom parameters. When launching APPs or scrolling the screen, apply more aggressive parameters and run at a higher energy efficiency OPP under heavy load to improve response at an acceptable power penalty. When there is no interaction, drop the CPU frequencies immediately, pack the remaining tasks onto the LITTLE cores, reduce the display refresh rate to 60Hz immediately, and with that: we save as much energy as possible while the device is in standby, or even idle/suspended mode

Details see [the lead project](https://github.com/yc9559/sdm855-tune/commits/master) & [perfd-opt commits](https://github.com/WeirdMidas/perfd-opt/commits/master/)    

## Supported SOCs at the moment

```plain
SDM730/SDM730G
SDM710/SDM712
SDM685
SDM680
SDM675
SDM662
SDM665
```

## Requirements and Recommendations

- Android 8.0 or higher
- Stock ROM or a Custom ROM that uses CAF/CodeLinaro components
- Stock Kernel or a Custom Kernel with CAF/CodeLinaro components
- Any Root Manager

---

> [!IMPORTANT]
> **KernelSU & APatch Users:**  
> Ensure your environment has a magic mount helper module installed (e.g., **Hybrid Mount** or **Mountify**) to guarantee proper module filesystem overlay support

---

## Installation

1. Download zip in [Release Page](https://github.com/WeirdMidas/perfd-opt/releases)
2. Flash in your Root Manager
3. Reboot
4. Check whether `/sdcard/Android/panel_powercfg.txt` exists

## Documentation and Reference Guide

### Sources

- No sources available other than citations

### Suggestion/Request to add a SoC to perfd-opt

If you have a SoC that can be added or want to suggest a SoC that is not listed, see our [SoC addition protocol](https://github.com/WeirdMidas/perfd-opt/blob/master/HowToSuggestSupportToASoC.md) for more information on how to do this in our issues

## Switch modes

### Switching on boot

1. Open `/sdcard/Android/panel_powercfg.txt`
2. Edit line `default_mode=balance`, where `balance` is the default mode applied at boot
3. Reboot

### Switching after boot

Option 1:  
Exec `sh /data/powercfg.sh balance`, where `balance` is the mode you want to switch

Option 2:  
Install [vtools](https://www.coolapk.com/apk/com.omarea.vtools) and bind APPs to power mode

## Credit

```plain
@yc9559
@JUANIMAN
```