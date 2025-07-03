Welcome to the Realtek Zephyr SDK wiki!
# Project Overview
Realtek Zephyr SDK is the Realtek's Zephyr downstream solution for Bee Series SoCs.
It contains three repo/modules:
- [realtek-zephyr-project](https://github.com/rtkconnectivity/realtek-zephyr-project): Default manifest repo containing Realtek's applications developed based on Zephyr.

- [zephyr](https://github.com/rtkconnectivity/zephyr): Realtek downstream Zephyr containing Realtek Bee Series SoCs support. It is developed on top of tagged release from the Zephyr Upstream (currently is Zephyr v3.7 LTS).

- [hal_realtek](https://github.com/rtkconnectivity/hal_realtek): Hardware Abstraction Layer for Realtek Bee Series SoCs containing driver sources and platform files.

# Support Realtek Bee SoCs and Drivers
| Drivers        | [RTL87X2G](https://www.realmcu.com/en/Home/Product/RTL8762G-RTL877xG-Series) | [RTL8752H](https://www.realmcu.com/en/Home/Products/RTL8752H-Series) |
|:---------------|:------------:|:------------:|
| clock_control  |      ✅      |      ✅      |
| pinctrl        |      ✅      |      ✅      |
| serial         |      ✅      |      ✅      |
| dma            |      ✅      |      ✅      |
| gpio           |      ✅      |      ✅      |
| adc            |      ✅      |      ✅      |
| counter        |      ✅      |      ✅      |
| rtc            |      ✅      |      ✅      |
| pwm            |      ✅      |      ✅      |
| flash          |      ✅      |      ✅      |
| entropy/trng   |      ✅      |  Planning    |
| qdec           |      ✅      |      ✅      |
| spi            |      ✅      |      ✅      |
| input_kscan    |      ✅      |      ✅      |
| i2c            |      ✅      |      ✅      |
| wdg            |      ✅      |      ✅      |
| usb            |      ✅      |      ❌      |
| can            |   Planning   |      ❌     |
| i2s            |      ❌      |    Planning   |
| ir             |      ❌      |    Planning   |
| sdhc           |      ❌      |      ❌      |

 



