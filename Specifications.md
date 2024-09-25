# Specifications
Brief explanation of the project based on what, why and how

## Short description
_(What is it?)_

An Android mobile application to provide a virtual keyboard and pointing device (e.g., touchpad) Bluetooth HID via an accessory

## Objectives
_(Why this project?)_
* To have control over the application data transfer between the smartphone/tablet and the host device (e.g., laptop, desktop computer, Virtual Reality headset, another smartphone...), allowing more security and data analysis for conducting experimental user studies.
* Initial work to create custom smartphone/tablet accessories dedicated to heavy text input while being mobile (to help combat sedentary behavior)

## Technic
_(How is it made?)_

An Android mobile application displays a virtual keyboard (and/or other components), listens for events (e.g., a user presses a key, sensors update measurements), and sends them to the wired accessory. The accessory adapts the data and sends it via Bluetooth to the host device(s) while following the HID protocol.

![Simplified architecture graph](https://github.com/miel-uqac/vka1/blob/main/assets/graph_architecture_simplified.png)

* Accessory: [XIAO nRF52840 Sense](https://www.seeedstudio.com/Seeed-XIAO-BLE-Sense-nRF52840-p-5253.html) by Seeed Studio (for prototyping)