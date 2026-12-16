# mide-ext-toml

TOML: coloring, the language server and format. A [mide](https://github.com/briar-systems/mide) extension.

It may start: taplo. mide names these when it asks before installing.

## Installing

From the Extensions panel in mide (`Extensions: Show`).

## Checking

`test/` holds coloring samples. Beside each sample, its `.paint` file puts a letter under every byte for the class it is colored as. `mide ext paint . test/<sample>` must print the same.

## Releasing

A tag, `v` and the version in `extension.toml`, is a release. The [index](https://github.com/briar-systems/mide-ext) pins it within the hour.

## License

MIT, see `LICENSE`.
