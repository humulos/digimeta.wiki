# Compatibility

All devices are compatible with most operating systems, as long as it supports talking to USB serial devices or Arduino devices.

| Device     | Acom                 | Dcom                 | WiFiCom | PCom          |
|------------|----------------------|----------------------|---------|---------------|
| Windows    | Works, needs drivers | Works, needs drivers | Works   | Works         |
| Linux      | Works                | Works                | Works   | Works         |
| MacOS      | Works                | Works                | Works   | Works         |
| Android    | Works                | Works                | Works   | Works         |
| iOS/iPadOS | Does not work        | Does not work        | Works   | Does not work |

## Windows Compatibility

In windows it needs drivers installed in order to work. Sometimes these might be preinstalled. You can find more information about the drivers in [the DMComm documentation](https://dmcomm.github.io/guide/nano/#driver)

- [FTDI VCP driver](https://ftdichip.com/drivers/vcp-drivers/) 
- [CH340 driver](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all).

## Linux compatibility

Most Linux distros come with `dialout` group, in which the user has to belong to in order to be able to communicate with USB serial devices.

It is also known that some Linux distros come with a preinstalled braile driver, used to interact with devices for people with visual impairments, which messes with comm devices. If your comm is not detected under Linux, it is possible that this driver is affecting it.

## Android compatibility

In Android, AComs can be used in native applications only. Unlike desktop browsers, which can make use of the Web Serial protocol to talk to the comm devices, Android does not support this as of now.

## iOS compatibility

iOS lacks any support with USB serial devices, so there is no application that makes use of AComs in iOS. If you want a device compatible with iOS devices, it is recommended to build a WiFiCom, since the other comms will not work.