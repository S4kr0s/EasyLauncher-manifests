# EasyLauncher manifests

The hub that [EasyLauncher](https://github.com/S4kr0s/EasyLauncher) opens with on a
fresh install. Served by GitHub Pages at
`https://s4kr0s.github.io/EasyLauncher-manifests/hub.json`.

```
hub.json            list of projects (written by `ezl hub`)
<pack-id>/
  pack.json         one version of one project (written by `ezl build`)
  icon.png
  files/<sha1>      self-hosted files: configs, scripts, our own mods
```

Mods on Modrinth are only linked; CurseForge mods are downloaded by each player
in their browser. Only files we may share live in `files/`. Format:
[docs/MANIFEST.md](https://github.com/S4kr0s/EasyLauncher/blob/main/docs/MANIFEST.md).

## Publishing an update

```bash
ezl build <instance>/minecraft -c <pack-id>.toml -o <pack-id>
ezl hub . --name "Sakros' Servers"
git add -A && git commit -m "<pack-id> <version>" && git push
```

Players get the update the next time they press Play (Pages takes about a minute).
