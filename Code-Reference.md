# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`66a639c`](https://github.com/Ajimaru/OctoPrint-AutoConnectPlus/commit/66a639cf0679ee5de7ae6d731b09a5d9f7a75411)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_autoconnectplus`](#octoprint_autoconnectplus)

**JavaScript:** [`octoprint_autoconnectplus/static/js/autoconnectplus.js`](#octoprint_autoconnectplusstaticjsautoconnectplusjs) · [`octoprint_autoconnectplus/static/js/settings_help.js`](#octoprint_autoconnectplusstaticjssettings_helpjs)

## Python

### `octoprint_autoconnectplus`

AutoConnectPlus OctoPrint plugin.

Auto-(re)connects the printer over serial, Moonraker or Bambu connectors,
retrying on a configurable interval and skipping one more interval after each
failed attempt (at most 15).

#### class `AutoConnectPlusPlugin`

Bases: `octoprint.plugin.StartupPlugin`, `octoprint.plugin.ShutdownPlugin`, `octoprint.plugin.AssetPlugin`, `octoprint.plugin.TemplatePlugin`, `octoprint.plugin.SettingsPlugin`, `octoprint.plugin.SimpleApiPlugin`, `octoprint.plugin.EventHandlerPlugin`

Auto-(re)connect the printer over serial or a 2.0 connector.

<details>
<summary>Methods (16)</summary>

_property_ **`serial_port() -> str | None`**

Resolve the serial port to use, re-read on every call so changes
in OctoPrint's connection settings are picked up immediately.

Returns the configured serial port if set and not "AUTO", otherwise
the configured forced port, otherwise None (nothing to connect to
yet).

**`on_event(event: str, payload: dict)`**

Stop the retry timer on connect and start it again on disconnect.

**Parameters**

- `event`: OctoPrint event name.
- `payload`: Event payload (unused).

**`on_after_startup()`**

Log the active configuration and start the retry timer.

**`on_shutdown()`**

Stop the retry timer on server shutdown.

**`do_auto_connect()`**

Attempt a connection via the preferred connector, with backoff.

**`on_api_get(request)`**

Serve the detected connection to the settings dialog, which fetches
it every time it is shown so the display never goes stale.

**`is_api_protected()`**

Restrict the simple API to logged-in users.

**`get_settings_defaults()`**

Return the default plugin settings.

**`get_settings_version()`**

Return the current settings schema version.

**`on_settings_migrate(target, current)`**

Migrate settings between schema versions; there are no migrations yet.

**`get_template_configs()`**

Register the settings template with custom bindings.

**`get_template_vars()`**

Expose the plugin version to the settings header.

**`is_template_autoescaped()`**

Enable autoescaping for the plugin's templates.

**`get_assets()`**

Return the plugin's JavaScript and CSS assets.

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

**`on_settings_save(data) -> dict[Any, Any]`**

Save the settings and restart the retry timer when it is affected.

Toggling ``enabled`` starts or stops the timer; a changed interval restarts it
while the printer is disconnected.

**Returns:** The settings diff returned by OctoPrint's ``SettingsPlugin``.

</details>

## JavaScript

### `octoprint_autoconnectplus/static/js/autoconnectplus.js`

View model for OctoPrint-AutoConnectPlus

The settings template uses custom_bindings=True and is bound to this view
model, which exposes the shared settingsViewModel as `settings` (so inputs
bind to settings.settings.plugins.autoconnectplus.*) plus observables for
the detected connection. The latter are refreshed from the plugin's simple
API every time the settings dialog is shown, so the display never goes
stale after the preferred connection changes.

<details>
<summary>Members (2)</summary>

**`showPortRetryWarning(plugins)`**

Show a permanent error toast about competing reconnect plugins, once per page load.

**Parameters**

- `plugins` (string[]): Names of the enabled PortRetry plugins.

**`checkPortRetryConflict()`**

Ask the plugin API whether PortRetry or PortRetryPlus is enabled and warn if so.

</details>

#### `AutoConnectPlusViewModel(parameters)`

View model behind the settings dialog: shows the detected connection.

**Parameters**

- `parameters` (Array): Injected settingsViewModel.

<details>
<summary>Members (3)</summary>

**`refreshDetected()`**

Reload the detected connection (label, target, warning) from the plugin API.

**`onSettingsShown()`**

OctoPrint callback: refresh the detected connection whenever the dialog opens.

**`onUserLoggedIn()`**

OctoPrint callback: check for competing reconnect plugins after login.

</details>

### `octoprint_autoconnectplus/static/js/settings_help.js`

"?" help icons in the settings. This file and css/settings_help.css are the same in
all of Ajimaru's plugins except for the prefix, which keeps plugins with different
versions of it from getting in each other's way. The icons come from the help()
macro at the top of the settings template.

<details>
<summary>Members (4)</summary>

**`getBubble()`**

Return the bubble that shows the help text, creating it on first use. It sits in
the body, so neither the dialog's scroll area nor a dimmed section affects it.

**Returns (HTMLElement):** The bubble.

**`placeBubble(icon)`**

Place the bubble above an icon, or below it without enough room above, and keep it
inside the window.

**Parameters**

- `icon` (HTMLElement): The icon whose help is shown.

**`hideHelp()`**

Hide the bubble.

**`showHelp(icon)`**

Show the help text of an icon.

**Parameters**

- `icon` (HTMLElement): The hovered, focused or tapped icon.

</details>
