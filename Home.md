Welcome to the realtek-zephyr-project wiki!
# Project Overview
Zephyr project for Realtek Bee Series SoCs.
It contains three repo/modules:
* realtek-zephyr-project: contains the realtek developed application and realtek subsystem.
* hal_realtek module: contains Driver Source Code, RTK Platform Files, Rom Symbols, Closed-source library, …
* Reatel Downstream Zephyr: Realtek Board/SoC/driver support.

# Support Realtek Bee SoCs and Drivers

| SoC Series | clock_control | pinctrl | serial | dma | gpio | adc | counter | pwm | flash | trng | sensor | spi | kscan | i2c | wdg | usb | can |sdhc |ir |i2s|
|:----------|:-------------:|:-------:|:------:|:---:|:----:|:---:|:-------:|:---:|:-----:|:----:|:------:|:---:|:-----:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| [RTL87X2G](https://www.realmcu.com/en/Home/Product/RTL8762G-RTL877xG-Series)|  ✅ |   ✅  |   ✅   | ✅  |  ✅  | ✅  |   ✅    | ✅  |  ✅   | ✅   |   ✅   | ✅  |  ✅   | ✅  | ✅  | ✅  |✅  | ✅  |✅  | ✅  |
| [RTL8752H](https://www.realmcu.com/en/Home/Products/RTL8752H-Series)  |   ✅  |  ✅     |   ✅   |✅   | ✅   | ✅  |   ✅ | ✅ |  ✅ | Planning  |   ❌   |✅  |  ✅   |✅  | ✅   | ❌ |✅  | ✅  |✅  | ✅  |

| Drivers        | [RTL87X2G](https://www.realmcu.com/en/Home/Product/RTL8762G-RTL877xG-Series) | [RTL8752H](https://www.realmcu.com/en/Home/Products/RTL8752H-Series) |
|:---------------|:------------:|:------------:|
| clock_control  |      ✅      |      ✅      |
| pinctrl        |      ✅      |      ✅      |
| serial         |      ✅      |      ✅      |
| dma            |      ✅      |      ✅      |
| gpio           |      ✅      |      ✅      |
| adc            |      ✅      |      ✅      |
| counter        |      ✅      |      ✅      |
| pwm            |      ✅      |      ✅      |
| flash          |      ✅      |      ✅      |
| trng           |      ✅      |  Planning    |
| sensor         |      ✅      |      ❌     |
| spi            |      ✅      |      ✅      |
| kscan          |      ✅      |      ✅      |
| i2c            |      ✅      |      ✅      |
| wdg            |      ✅      |      ✅      |
| usb            |      ✅      |      ❌     |
| can            |      ✅      |      ✅      |
| sdhc           |      ✅      |      ✅      |
| ir             |      ✅      |      ✅      |
| i2s            |      ✅      |      ✅      |




