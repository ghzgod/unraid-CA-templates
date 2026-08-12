# ghzgod's Unraid Community Applications templates

Community Applications metadata for the Unraid plugins I maintain. This repository
holds no plugin code. Each entry points at the plugin's own repository, where the
source, README and issue tracker live.

| Plugin | What it does | Source |
|---|---|---|
| [Unraid Modern App Store](plugins/modern.appstore.xml) | A modern, sortable front-end for the Apps page, with GitHub star counts, trending and full-catalog sorting. | [unraid-modern-appstore](https://github.com/ghzgod/unraid-modern-appstore) |
| [Unraid Docker Page Speedup](plugins/docker.page.speedup.xml) | Makes the Docker page load faster on servers with many containers and cuts the CPU and GPU load it generates. | [unraid-docker-page-speedup](https://github.com/ghzgod/unraid-docker-page-speedup) |

## Layout

```
ca_profile.xml            repository profile shown in Community Applications
plugins/<id>.xml          one wrapper per plugin, each with its own PluginURL
LICENSE                   MIT
```

Each wrapper's `<PluginURL>` matches the `pluginURL` inside that plugin's own `.plg`
exactly, which Community Applications requires.

## License

MIT
