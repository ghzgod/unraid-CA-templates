# ghzgod's Unraid Community Applications templates

Community Applications metadata for the Unraid plugins and containers I maintain.
This repository holds no app code. Each entry points at the app's own repository,
where the source, README and issue tracker live.

| Plugin | What it does | Source |
|---|---|---|
| [Unraid Modern App Store](plugins/modern.appstore.xml) | A modern, sortable front-end for the Apps page, with GitHub star counts, trending and full-catalog sorting. | [unraid-modern-appstore](https://github.com/ghzgod/unraid-modern-appstore) |
| [Unraid Docker Page Speedup](plugins/docker.page.speedup.xml) | Makes the Docker page load faster on servers with many containers and cuts the CPU and GPU load it generates. | [unraid-docker-page-speedup](https://github.com/ghzgod/unraid-docker-page-speedup) |
| [Highbarr](docker/highbarr.xml) (container) | Filters Radarr and Sonarr import lists by ratings. | [highbarr](https://github.com/ghzgod/highbarr) |

## Layout

```
ca_profile.xml            repository profile shown in Community Applications
plugins/<id>.xml          one wrapper per plugin, each with its own PluginURL
docker/<name>.xml         one Docker container template per app
LICENSE                   MIT
```

Each wrapper's `<PluginURL>` matches the `pluginURL` inside that plugin's own `.plg`
exactly, which Community Applications requires.

## License

MIT
