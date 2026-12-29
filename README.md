# DigiDoc4 Flatpak

This is an unofficial Flatpak package for [DigiDoc4 Client](https://github.com/open-eid/DigiDoc4-Client).

## Building

Install Flatpak and `flatpak-builder`, then add the Flathub user remote if needed:

```sh
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

From the repository root, build and export the app:

```sh
flatpak-builder --force-clean --user --install-deps-from=flathub --repo=repo builddir ee.ria.qdigidoc4.yml
```

This installs required SDK dependencies, writes the local Flatpak repository to `repo`, and retains the `.flatpak-builder` cache. `--force-clean` clears `builddir` before building.

## Updates

Flathub's [external data checker](https://github.com/flathub-infra/flatpak-external-data-checker), run by flathubbot, periodically checks sources configured with `x-checker-data` and opens update pull requests. As configured in `flathub.json`, version update pull requests require an update to an important or main source.
