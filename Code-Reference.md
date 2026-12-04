# Code Reference

> [!NOTE]
> Generated from the Python docstrings and JSDoc comments at commit [`d341f04`](https://github.com/Ajimaru/OctoPrint-AutoConnectPlus/commit/d341f04c263be4743a990cdd7c67882a199ac483)
> on every wiki sync. Edit the source code, not this page.

**Python:** [`octoprint_autoconnectplus`](#octoprint_autoconnectplus)

**JavaScript:** [`octoprint_autoconnectplus/static/js/autoconnectplus.js`](#octoprint_autoconnectplusstaticjsautoconnectplusjs)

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
<summary>Methods (15)</summary>

_property_ **`serial_port() -> str | None`**

Resolve the serial port to use, re-read on every call so changes
in OctoPrint's connection settings are picked up immediately.

Returns the configured serial port if set and not "AUTO", otherwise
the configured forced port, otherwise None (nothing to connect to
yet).

**`on_event(event: str, payload: dict)`**

_No docstring._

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

_No docstring._

**`get_settings_defaults()`**

_No docstring._

**`get_settings_version()`**

_No docstring._

**`on_settings_migrate(target, current)`**

_No docstring._

**`get_template_configs()`**

_No docstring._

**`is_template_autoescaped()`**

_No docstring._

**`get_assets()`**

_No docstring._

**`get_update_information()`**

Provide the softwareupdate check configuration for this plugin.

**`on_settings_save(data) -> dict[Any, Any]`**

_No docstring._

</details>

## JavaScript

### `octoprint_autoconnectplus/static/js/autoconnectplus.js`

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
