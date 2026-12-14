---
title: User interface
slug: /troubleshooting-ui
hide_table_of_contents: true
sidebar_class_name: sidebar-item--updated
---

import CopyToClipboardButton from '@site/src/components/CopyToClipboardButton';

### The UI clock shows the wrong date or time

See [how to change the date or time and sync the Pioreactor clocks](/user-guide/common-questions#how-do-i-change-the-date-or-time-on-the-pioreactor).

### I'm not able to access the UI


- Use the url `http://<the permanent name of your leader Pioreactor aka hostname>.local`, for example `http://pioreactor01.local`. Older software also answered at `http://pioreactor.local`; new installs don't.
- In your browser's address bar, add the `http://` infront of the url, like so: `http://pioreactor01.local`.
- The UI is hosted on **http**, not **http_s_**. Check if you are accessing `http` `://pioreactor01.local`, and _not_ `https` `://pioreactor01.local`.
- If you know your Raspberry Pi's IP, try `http://<IP address of your Raspberry Pi>`. Here's [information to determine the IP address](/user-guide/common-questions#how-can-i-determine-the-pioreactors-ip-address-or-the-mac-address)
- On macOS, if your browser shows `ERR_ADDRESS_UNREACHABLE`, check **System Settings** > **Privacy & Security** > **Local Network** and make sure your browser is allowed to access devices on the local network. If it is already allowed, try toggling the permission off and on.
- Errors during installation:
    - When pressing the button on the HAT, does the blue LED show up? If not, installation may have failed. See notes [here](/user-guide/software-set-up#my-leader-pioreactor-never-flashes-the-blue-led).
    - In your Raspberry Pi Imager settings, confirm that you clicked "Set username and password", and used the username `pioreactor`. If not, try [reinstalling the image](/user-guide/software-set-up#setting-up-your-raspberry-pis-sd-card).
 - Are you on an older Windows machine? You may need to install a DNS [service](https://learn.adafruit.com/bonjour-zeroconf-networking-for-windows-and-linux/overview#microsoft-windows-914263-8), but also see workarounds [here](https://github.com/OutsourcedGuru/octoprint-name-resolution-hacks).
 - Try SSHing in and restarting the webserver: `sudo systemctl restart lighttpd.service && sudo systemctl status lighttpd.service` <CopyToClipboardButton content="sudo systemctl restart lighttpd.service && sudo systemctl status lighttpd.service" label="Copy" style={{ marginLeft: '0.5rem' }} />.


### No information is shown on the Inventory page / no green dot / no response when I click some buttons.

See [question below](#failed-to-connect-to-mqtt-popup).

### I see "Failed to connect to MQTT. ..." in a pop-up - what can I do? {#failed-to-connect-to-mqtt-popup}

This error likely occurs because your browser can't connect to an internal system, MQTT, that is used for displaying data and actions. Possibly you also weren't able to access the UI with `http://<leader hostname>.local`, but had to use an IP address as the url.

To fix this:

1. Navigate to the Configuration page in the side bar.
2. Find the `[mqtt]` section, and change the `broker_address` configuration to your Pioreactor's IP. Ex:

```
[mqtt]
broker_address=192.168.0.10
```

Your IP may be different than the one above.

3. Hit `Save`.
4. Power-cycle the Pioreactor by rebooting it from the Inventory page.

:::note

Another reason might be that your institution's firewall is blocking port 9001. Ask your IT department about this. The web UI requires port 80 and port 9001 open to use.

:::

#### If you are using a remote access service, like tailscale

Likely you didn't fill out the `mqtt` `broker_address` parameter in the configuration correctly. See the [**Tailscale** instructions](/user-guide/tailscale-remote-access) again.


### When I click an action in the UI, I don't see any response. Or the button just spins and does nothing.

Any of the following could solve your problem:

 - Is there a green icon in the top-left of the Pioreactor card? If not, or it's grey, either the Pioreactor is powered off, or the `monitor` job is not running. If so, [try power-cycling the Pioreactor](/user-guide/common-questions#how-can-i-restart-my-pioreactor-is-pulling-the-power-plug-out-safe).

![Green status indicator on a connected Pioreactor and gray status indicator on a disconnected Pioreactor](/img/user-guide/50-troubleshooting/ui-troubleshooting/monitor_on_off.png)


 - It's possible that the experiment has changed while the page has been left open - try refreshing the page and try again.
 - If you had trouble accessing the UI ([see question above](/user-guide/troubleshooting-ui#failed-to-connect-to-mqtt-popup)), in your config.ini, change the `leader_address` field to whatever worked above, an IP for example.
 - Possibly the web server is off. Try logging into your leader and typing `sudo systemctl status lighttpd.service` <CopyToClipboardButton content="sudo systemctl status lighttpd.service" label="Copy" style={{ marginLeft: '0.5rem' }} />
 - Do you also see a "Failed to connect to MQTT. Is configuration for leader_address correct?" error pop-up? If so, [see question above](/user-guide/troubleshooting-ui#failed-to-connect-to-mqtt-popup).
 - Try power-cycling the Pioreactor.

### A worker is reachable directly, but the UI cannot reach it

The leader must be able to reach the worker too; access from your laptop does not establish that connection. From the leader, compare the worker's hostname and current IP address with any entry in `[cluster.addresses]` in the shared configuration. These entries override normal hostname resolution, so an old IP can send requests to the wrong address.

Correct stale entries, or remove an unnecessary override only after confirming hostname resolution works from the leader. Keep mappings required by your network. See [networking](/user-guide/networking) for address configuration before considering reimaging a worker. Schedule any required restart outside active experiments.
