# Bash library for linux-simracing-utils plugins

Helpers for [linux-simracing-utils](https://github.com/srounce/linux-simracing-utils) plugins written in bash: the plugin protocol, prompts, results, Wine and .Net requirements, and desktop launchers.

It is a library plugin. `lsu` fetches it for the plugins that depend on it, and each plugin gets the version it names.

Name it in your `plugin.toml`:

```toml
depends = ["https://github.com/SimRacingOnLinux/lsu-lib-bash#v1"]
```

Load it at the top of your plugin:

```bash
source "$(lsu helper dep lsu-bash --from "${BASH_SOURCE[0]}")/lsu-common.sh" || exit 1

lsu_plugin_init
```

Then define `plugin_status`, `plugin_install` and whichever of `plugin_fixup` and `plugin_remove` you need, and end with `lsu_plugin_dispatch "$@"`. The example plugin in the linux-simracing-utils repo lists the helpers and documents the contract.
