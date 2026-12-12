---
date: 2026-12-11
draft: true
title: Wickedbone Air Controller
description: Control a Cheerble Wickedbone Air (CTJ02) from a browser over Bluetooth.
resources:
  - name: tool-file
    src: wickedbone-webbt.html
  - name: tool-icon
    src: images/tool-icon.webp
tags:
  - bluetooth
  - web-bluetooth
  - wickedbone
---

Control a Cheerble Wickedbone Air (CTJ02) over Bluetooth without a Cheerble account. Drive with the D-pad or joystick, trigger preset tricks, or run an automatic Explore or Tricks session.

{{< tool-image alt="Illustration of a bone-shaped robotic dog toy with teal wheels" >}}

{{< tool-link link_text="Open the controller" >}}

## Connect the toy

1. Open the controller in a browser that supports Web Bluetooth. Stay within Bluetooth range of the toy and disconnect it from the Cheerble app if it is already connected.
2. Select **Choose toy**, choose your Wickedbone Air in the browser’s device picker, then select **Connect**.
3. Use the drive controls or select a trick. Select **Disconnect** when you’re done. The Bluetooth console shows connection and command activity.

The controller is a self-contained HTML file you can save for offline use. If your browser restricts Bluetooth access for local files, serve it over localhost or HTTPS. Some Linux Chrome installations may also require the experimental web platform features flag.

The [Wickedbone Air source project](https://github.com/kquinsland/cheerble-wickedbone-air-ctj02-re) includes the Bluetooth protocol notes, a Python CLI, and instructions for exporting the standalone controller.
