---
title: Adding the Precision Temperature Upgrade Kit
sidebar_label: Precision Temperature Upgrade Kit
description: Install and configure the Precision Temperature Upgrade Kit on a Pioreactor 40ml.
slug: /precision-temperature-upgrade-kit
hide_table_of_contents: true
---

import AssemblyInstructionBlock from '@site/src/components/AssemblyInstructionBlock';
import Highlight from '@site/src/components/Highlight';
import * as colors from '@site/src/components/constants';

The [Precision Temperature Upgrade Kit](https://pioreactor.com/collections/accessories-and-parts/products/precision-temperature-upgrade-kit) adds a faster, more accurate external temperature sensor to a Pioreactor 20ml and 40ml.


<AssemblyInstructionBlock title="Step 1: Install the FIR temperature sensor" images={["user-guide/03-extending-your-pioreactor/13-precision-temperature-upgrade-kit/installed-pioreactor.jpg", "user-guide/03-extending-your-pioreactor/13-precision-temperature-upgrade-kit/sensor-orientation.jpg"]}>

1. Use a flat-head screwdriver or thin shim to gently lift and remove the plastic cover from the SPEC position.
2. Connect one end of the provided STEMMA QT cable to the FIR temperature sensor PCB.
3. Connect the other end of the cable to the nearest Eye-spy PCB.
4. Place the sensor PCB into the open position. Match the orientation shown in the photos: <Highlight color={colors.blue}>the LED "pad" faces the right-hand side</Highlight>, and the 6 holes face the left-hand side.
5. Optionally, secure the PCB with the provided 8mm M2.5 screws.

</AssemblyInstructionBlock>

## Step 2: Install the plugin

Power on the Pioreactor, open **Plugins** in the Pioreactor UI, and install `pioreactor-precision-temperature-plugin` on the Pioreactor with the new sensor.

## Why readings can respond faster during a trim

Starting with plugin version 0.2.16, the recorded liquid volume determines how quickly the temperature estimate responds. The one-point trim wizard runs in a separate test experiment. It uses that experiment's recorded volume, which defaults to `initial_volume_ml` in the `[bioreactor]` section of the configuration. Changing the volume in your assigned experiment leaves the trim volume unchanged.

With the default estimator, a trim recorded at 15 mL has a 54-second filter time constant. An experiment recorded at 22.5 mL has an 81-second time constant, even with the same vial. Use your usual fill volume for the trim and let the external probe reading settle before entering it. The [plugin instructions](https://github.com/Pioreactor/pioreactor-precision-temperature-plugin#volume-dependent-temperature-response) explain how the filter uses volume.

## Slow heating after changing sensors

In a cluster with different temperature sensors, check each Pioreactor's hardware and configuration together:

- Install the precision-temperature plugin only on units with the sensor attached.
- Check software compatibility and configuration against the [plugin's current instructions](https://github.com/Pioreactor/pioreactor-precision-temperature-plugin).
- Keep sensor-specific thermostat settings in the individual Pioreactor configuration; shared settings affect other units too.
- When reverting to the original sensor, remove the plugin from that unit and restore the configuration appropriate to that sensor, including temperature sampling and thermostat settings. Removing hardware alone does not undo configuration changes.

Disconnect power before changing sensor connections. Before starting another experiment, verify temperature readings and heating response with the intended sensor and configuration.
