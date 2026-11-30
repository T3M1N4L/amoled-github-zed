# AMOLED GitHub for Zed

A pure black Zed theme based on my [AMOLED GitHub theme for VS Code](https://marketplace.visualstudio.com/items?itemName=T3M1N4L.amoled-github).

<p align="center">
  <img src="assets/zed-rust-preview.png" alt="AMOLED GitHub theme in Zed showing a Rust observatory demo" width="960">
</p>

## Install on macOS or Linux

From this repository's root:

```sh
mkdir -p ~/.config/zed/themes
cp themes/amoled-github-zed.json ~/.config/zed/themes/
```

In Zed, run **theme selector: toggle** from the command palette and pick **AMOLED Github Theme**. If it doesn't appear, restart Zed to load the new theme. See the [Zed theme docs](https://zed.dev/docs/themes).

## Optional editor settings

`settings.example.json` includes my Zed settings for fonts, the cursor, minimap, autosave, panel layout, and more. Run **zed: open settings file** and merge the options you want into your existing settings.

The icon theme and Codex agent server entries are optional and depend on your Zed setup. The color theme works on its own.
