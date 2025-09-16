Since Zephyr's original commands (west flash & west debug) are relying
on the J-link, so it is important to setup J-link correctly.

# J-Link Software Download

First of all, download the J-Link from the link:
<https://www.segger.com/downloads/jlink>. Make sure the version is
between **6.18 and 7.50a**. Version 7.50a is highly recommended.

# J-Link Configuration

Second, go to the local J-Link installation directory. Typically, the
default installation directory is located at:

- Window: C:\\Program Files (x86)\\SEGGER\\JLink

- MacOS: \~/Applications/SEGGER/JLink_VXXX

Then do these two steps:

1. Copy the [`Realtek`](https://github.com/rtkconnectivity/realtek-zephyr-project/tree/main/jlink-settings/Realtek) folder to `<J-Link installation directory>\Devices`
2. Add the following snippets to the end of `<J-Link installation directory>\JLinkDevices.xml`:

```html
<DataBase>
  ...
  <!--       Add RTL87X2G      -->
  <Device>
    <ChipInfo Vendor="Realtek" Name="RTL87X2G" Core="JLINK_CORE_CORTEX_M33" WorkRAMAddr="0x00130000"   WorkRAMSize="0x8000" JLinkScriptFile="Devices/Realtek/RTL87X2G/RTL87X2G.JLinkScript" />
    <FlashBankInfo Name="QSPI Flash" BaseAddr="0x04000000" MaxSize="0x100000" Loader="Devices/Realtek/RTL87X2G/RTL87X2G_SPI_FLASH.FLM" LoaderType="FLASH_ALGO_TYPE_CMSIS" AlwaysPresent="1" />
  </Device>
  <!--       Add RTL8752H      -->
  <Device> 
    <ChipInfo Vendor="Realtek" Name="RTL8752H" Core="JLINK_CORE_CORTEX_M0"
    WorkRAMAddr="0x200000" WorkRAMSize="0x4000" JLinkScriptFile="Devices/Realtek/RTL8752H/RTL8752H.JLinkScript"/>
    <FlashBankInfo Name="QSPI Flash" BaseAddr="0x00800000" MaxSize="0x00100000"
    Loader="Devices/Realtek/RTL8752H/RTL8752H_SPI_FLASH.FLM"
    LoaderType="FLASH_ALGO_TYPE_CMSIS" AlwaysPresent="1" />
  </Device>
</DataBase>
```

# J-Link Connection

The J-Link connection method for RTL8752H: https://github.com/rtkconnectivity/realtek-zephyr-project/wiki/%5BRTL8752H-EVB%5D-Hardware-Connection-and-Download-Guide

The J-Link connection method for RTL87X2G: https://github.com/rtkconnectivity/realtek-zephyr-project/wiki/%5BRTL87X2G-EVB-Model-A%5D-Hardware-Connection-and-Download-Guide
