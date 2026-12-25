# Brutalist for atomd

[简体中文](README.zh-CN.md)

Brutalist: hard black edges, square corners, orange on yellow.

![Brutalist, light](previews/light.png)

![Brutalist, dark](previews/dark.png)

## Install

In atomd, open **Settings → Community plugins**, find **Brutalist theme** and choose **Install**. Then pick **Brutalist** under **Settings → Appearance → Theme**. It follows the system's light and dark mode.

A theme only changes colours and the window frame (sidebar, tab bar, page cards). It runs no code and asks for no permissions.

## Manual installation

1. Download `plugin.nshpkg` from [Releases](https://github.com/ryzencool/atomd-theme-brutalist/releases/latest).
2. In **Settings → Community plugins**, turn on **Developer mode** and install the file.

## Make your own

Copy this repository, change `themes/brutalist.json` (the keys are in the [theming guide](https://atomd.ai/docs/dev/theming)), and give the plugin its own `id` in `manifest.json` and `nsh.json`.

## License

MIT
