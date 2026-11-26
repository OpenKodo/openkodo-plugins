# OpenKodo Plugins

The first-party plugin catalog for [OpenKodo Code](https://openkodo.dev/download).

`openkodo-catalog.json` is the index OpenKodo reads from Settings to Plugins. Each entry names a
plugin release and the exact commit it installs; the app re-checks those bytes before installing.

The catalog is intentionally empty at launch. Plugins are added here only after they ship with a
signed release and a passing `pnpm validate:plugin` run.
