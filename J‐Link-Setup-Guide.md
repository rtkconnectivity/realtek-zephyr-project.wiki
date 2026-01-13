Zephyr’s west flash and west debug runners use SEGGER J-Link for flashing and debugging on supported Realtek SoCs. This guide walks you through installing J-Link, adding Realtek device definitions, wiring your EVB, and verifying everything works.

# J-Link Software Installation

* Download: https://www.segger.com/downloads/jlink
* Choose a version within 6.18–7.50a (7.50a recommended).

# J-Link Configuration

Go to the local J-Link installation directory. Typically, the
default installation directory is located at:

- Window: C:\\Program Files (x86)\\SEGGER\\JLink

- MacOS: ~/Applications/SEGGER/JLink_VXXX

- Linux: /opt/SEGGER/JLink

Then do these two steps:

* **Step A - Copy device files:**
Copy the [`realtek`](https://github.com/rtkconnectivity/realtek-zephyr-project/tree/main/jlink-settings/realtek) folder to `<J-Link installation directory>\Devices`.

* **Step B - Update JLinkDevices.xml:**
Add the following snippets to the end of `<J-Link installation directory>\JLinkDevices.xml`:

```html
<DataBase>
  ...
  <!--       Add RTL87X2G      -->
  <Device>
    <ChipInfo Vendor="Realtek" Name="RTL87X2G" Core="JLINK_CORE_CORTEX_M33" WorkRAMAddr="0x00130000"   WorkRAMSize="0x8000" JLinkScriptFile="Devices/realtek/rtl87x2g/RTL87X2G.JLinkScript" />
    <FlashBankInfo Name="QSPI Flash" BaseAddr="0x04000000" MaxSize="0x100000" Loader="Devices/realtek/rtl87x2g/RTL87X2G_SPI_FLASH.FLM" LoaderType="FLASH_ALGO_TYPE_CMSIS" AlwaysPresent="1" />
  </Device>
  <!--       Add RTL8752H      -->
  <Device> 
    <ChipInfo Vendor="Realtek" Name="RTL8752H" Core="JLINK_CORE_CORTEX_M0"
    WorkRAMAddr="0x200000" WorkRAMSize="0x4000" JLinkScriptFile="Devices/realtek/rtl8752h/RTL8752H.JLinkScript"/>
    <FlashBankInfo Name="QSPI Flash" BaseAddr="0x00800000" MaxSize="0x00100000"
    Loader="Devices/realtek/rtl8752h/RTL8752H_SPI_FLASH.FLM"
    LoaderType="FLASH_ALGO_TYPE_CMSIS" AlwaysPresent="1" />
  </Device>
</DataBase>
```

Note:
- Ensure the casing of the path of **JLinkScriptFile **and **Loader **matches the actual file system exactly. Mismatched casing can cause errors on Linux and macOS.

# J-Link Wiring

For guide on how to wire J-Link to the EVB boards, please check:
 
* [RTL8752H EVB](https://github.com/rtkconnectivity/realtek-zephyr-project/wiki/%5BRTL8752H-EVB%5D-Hardware-Connection-and-Download-Guide#j-link-swd-wiring)
* [RTL87X2G EVB Model A](https://github.com/rtkconnectivity/realtek-zephyr-project/wiki/%5BRTL87X2G-EVB-Model-A%5D-Hardware-Connection-and-Download-Guide#j-link-swd-wiring)