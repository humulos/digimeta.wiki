# What is a communicator?

A communicator is a device that is used to connect the VPet to a computer or a smartphone, in order to send code and unlock different evolutions, by simulating connections to other devices.

Currently there are a few different communicators (or also known as comm, or comms). These are the following:

## ACom

This is by far the simplest and cheapest to build. It uses an Arduino Nano in order to work. You can find more information on how to build one [here](https://dmcomm.github.io/guide/nano/).

If you don't have the required resistors to build an ACom, you can find other compatible configurations [here](https://github.com/humulos/digimeta/wiki/ACom-resistor-chart). Keep in mind that the default 5.6k/3.9k configuration is still the recommended choice, but these will also work.

## DCom

This is an outdated design, it is not recommended to build nowadays. It makes use of discrete logic components and it's more expensive and more difficult to build, but it does make use of the ACom firmware. [CITATION NEEDED]

## WiFiCom

This comm makes use of a Raspberry Pi Pico W instead of an Arduino Nano. It's a bit more complex to make, but it has better compatibility, since it does not need special drivers, as it connects to applications using WiFi. You can find more information about this device [here](https://docs.wificom.dev/diy_build/)

## PCom

This version makes use of the Raspberry Pi Pico and the WiFiCom software. It is a middle ground in between ACom and WiFiCom, since it has no wireless connection, but it does allow for all the features the WiFiCom allows. You can find more information about the PCom [here](https://dmcomm.github.io/guide/pi-pico/)
