# Alerts for Pi Roam

A [Pi Roam](https://www.npmjs.com/package/@earendil-works/pi-roam) plugin. It sends a Web Push notification to your phone and your computer when an agent needs you, fails or finishes, also when Pi is closed. Press the notification to open the session.

For example, when an agent in the session "Fix login" asks a question, the notification has the title `Fix login` and the text `Has a question: Which branch should I use?`.

## Screenshots

The screenshots use example data on a test Pi.

Turn on alerts for each browser, send a test, and select what alerts you:

![Desktop: the Alerts settings with alerts on, one device, a switch for each kind of alert and the Hide details switch](docs/images/settings-desktop.png)

The same settings on a phone (left), and the session that a notification opens (right):

![Phone: the Alerts settings, and the session "Fix login" with an agent's question that waits for an answer](docs/images/phone.png)

## Requirements

- Pi Roam 1.10.0 or later.
- Pi opened over `https` (or on the same machine as the server).
- On an iPhone or iPad, Pi added to the Home Screen.
- Internet access from the Pi server to the push service of the browser (Google, Microsoft, Mozilla or Apple).

## Install

The plugin is in the `plugin/` folder, so a `git:` source for this repository does not work. Clone it and install that folder, on the machine of your Pi server:

```sh
git clone https://github.com/kanker2/pi-roam-alerts.git
pi-roam plugin install "$PWD/pi-roam-alerts/plugin"
```

Keep the clone: Pi loads the plugin from it. Then reload the page.

To update:

```sh
git -C pi-roam-alerts pull --ff-only
pi-roam apply
```

## Use

1. Open **Your settings → Alerts** and press **Turn on**. Allow notifications when the browser asks. Do this on each device.
2. Press **Send a test** to make sure that the notification arrives.
3. Set the switches under **Alert me when**. **Hide details** keeps the session name and the message text out of the notification.

You can also ask an agent to send you an alert, for example "alert me when the build is green".

You get no alert for a session that is visible on one of your devices. [The plugin's README](plugin/README.md) gives all the rules, how the plugin works and its security properties.

## Development

```sh
pi-roam plugin check plugin
node --test test/push.test.ts test/server.test.ts
```

The tests need `@earendil-works/pi-roam` in `node_modules`.

## Origin

Copy of `alerts/` from [jan-bures/pi-roam-plugins](https://github.com/jan-bures/pi-roam-plugins), with local changes. MIT, see [LICENSE](LICENSE).
