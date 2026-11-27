# StyleMiiU RPX

StyleMiiU RPX is a small fork of [StyleMiiU](https://github.com/ThemeCafe/StyleMiiU-Plugin) that adds support for homebrew `men.rpx` themes, such as WiiUNX2.

It keeps the original theme options and adds a way to launch a custom menu from your SD card.

The plugin metadata credits Juanen100 and Wiirizon as developers.

Modified on October 28, 2026 to add RPX theme launching and update the plugin title. The plugin remains licensed under GPLv3; see [LICENSE](LICENSE). This is an unofficial project and is not affiliated with or endorsed by Nintendo.

**No system file is modified by this plugin.**

This plugin's codebase is heavily based on SDCafiine.

## Installation

(`[ENVIRONMENT]` is a placeholder for the actual environment name.)

Copy the file `stylemiiu.wps` into `SD:/wiiu/environments/[ENVIRONMENT]/plugins`.

## Usage

This plugin can detect Men.pack, Men2.pack and cafe_barista_men.bfsar automatically to make the theme have any folder structure you desire. SDCafiine's file structure is still compatible with this plugin. *Additional files like AllMessage.szs do still need to be on their corresponding folder structure, like this: `SD:/wiiu/themes/[ThemeName]/content/[TheLanguageToPatch]/Message/AllMessage.szs`*

Themes will only load from the `SD:/wiiu/themes` directory, it is recommended that you move all your themes from SDCafiine into the themes directory to avoid problems of both plugins trying to patch the Wii U Menu.

A step to step guide on how to use it:
1. Open the WUPS menu (**L + ↓ + SELECT**) and enter the **StyleMiiU RPX** menu. Make sure StyleMiiU RPX is enabled, otherwise it won't do anything.
2. Enter the **Available Themes** option and you should see the folders that are in `SD:/wiiu/themes/`, showing up empty if no theme is present. Once there, set whatever theme you want to Current Theme. If no theme it's set, the Wii U's default home menu will be loaded.
3. Once you exit the WUPS menu, the Home Menu should restart and once it gets restarted, your Home Menu will now have the theme you chose applied to it.

Additional options:
- Shuffle themes: This option tries to mimic the 3DS' option of shuffling themes. Activate it, then in **Available Themes**, enable the themes you want to shuffle through. The theme changes **every time you restart the console or exit back to the menu**. With shuffle disabled, the plugin does not restore the last theme you selected; it uses the first entry in its enabled-theme set. If multiple themes remain enabled, the choice is not guaranteed to be the most recently selected or alphabetically first.
- Mashup themes: This option makes the themes get mixed with each other every time you restart the console or enter and exit to the menu, providing mixes of music, themes and even miscellaneous stuff like the Wii cursor. *Shuffle themes must also be enabled for this to work.*

## men.rpx themes

Put the executable inside its own theme folder, for example:

```text
SD:/wiiu/themes/WiiUNX2/men.rpx
```

Select it under **StyleMiiU RPX > Available Themes**, with **Mashup themes** turned off. The plugin also finds `men.rpx` in subfolders, including `code/men.rpx`. If the selected theme contains an executable, it takes priority over the theme's asset files. Shuffle can select RPX themes; mashup continues to use asset files only.

Only use RPX files from sources you trust: they run as homebrew code and can access your console and SD card.

This needs Aroma's RPXLoadingModule. The executable is launched as homebrew through Aroma's wrapper application, rather than replacing the system menu in memory. Use a homebrew menu built to run this way; a dumped or patched Nintendo menu is not supported. The available WiiUNX2 hardware report does not identify whether it tested this exact RPXLoadingModule launch path; see **Validation status**.

To switch back, open the plugin menu from the custom menu and choose a regular theme, clear the current theme, or disable StyleMiiU RPX. Closing the plugin menu returns to the Wii U Menu. If an executable prevents you from reaching the plugin menu, power off and remove its `men.rpx` from the SD card.

Install this fork in place of the original StyleMiiU plugin. It still builds as `stylemiiu.wps` and uses the same saved settings. No file in your Aroma environment is replaced apart from the plugin you install.

## Troubleshooting

The plugin can be affected by race conditions during Home Menu restarts. The most common cases are described below.

### Bootlooping on Wii U Menu splash

The first reason might be you have both SDCafiine and StyleMiiU trying to patch a theme to the Wii U menu, which can cause issues. Moving themes from SDCafiine's directory to the theme's directory or disabling SDCafiine will usually solve this issue.

This problem might also show up because the theme has not been tested or properly made to support a European/PAL console. European/PAL consoles have more language packs built into the menu, meaning theme files need to be smaller to work properly. This is more likely to happen with animated themes or unoptimized themes.

### My theme isn't loading

The most common issue is a bad or corrupted Men.pack, Men2.pack, or cafe_barista_men.bfsar file, which prevents the plugin from patching the Wii U Menu. The cause may also be the same as the bootlooping problem on European consoles.


## Architecture

- `src/main.cpp` initializes WUPS, loads configuration, discovers theme files,
  and coordinates asset replacement or RPX launching.
- `src/themeSelector.cpp` registers content-redirection layers for Men.pack,
  Men2.pack, cafe_barista_men.bfsar, stream files, and theme content.
- `src/wupsext/` contains the custom WUPS configuration item helpers.
- `external/` contains pinned WUPS, content-redirection, notifications, and
  RPX-loader dependencies.

When a selected theme contains `men.rpx`, the plugin launches it through
RPXLoadingModule instead of applying asset redirection. Mashup mode remains
asset-only by design.

## Building

Install devkitPro's devkitPPC and wut, then clone the repository with `--recurse-submodules`. From the repository folder, run:

```sh
git submodule update --init --recursive
make -j4
```

The output is `stylemiiu.wps`. On Windows, use the devkitPro MSYS2 shell.
For a clean release build, run `make clean` before `make -j4`. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the complete development workflow.

GitHub Actions builds a clean plugin in the project's Docker toolchain on pushes
and pull requests to `main` or `master`. The `stylemiiu-rpx-plugin` artifact
contains the ready `stylemiiu.wps` file. Automated builds verify compilation
only; Wii U Aroma hardware behavior still requires manual validation.

## Validation status

The project has been reported working on real Wii U hardware with WiiUNX2,
multiple regular themes, notifications, shuffle, mashups, and recovery to the
stock Wii U Menu after disabling the plugin. The report does not identify
whether WiiUNX2 was launched through the `men.rpx`/RPXLoadingModule path
described above, so that specific integration remains unverified. These results
are useful compatibility evidence, but they do not guarantee that every theme,
region, system configuration, or future Aroma version will behave identically.

The `men.rpx` and `.bfstm` paths remain experimental and should be tested with
trusted files before wider distribution.

## Release files and licensing

Release packages contain the plugin, installation instructions, and license
notices. Themes and menu executables are supplied separately; no Nintendo
firmware, keys, artwork, music, or themes are included.

The plugin is GPLv3, and its dependencies keep their own licenses. See [THIRD-PARTY.md](THIRD-PARTY.md) for credits and source locations. Each binary release comes with a separate source archive that includes the pinned submodule sources and their licenses. Use that archive to rebuild; GitHub's automatic source archives do not include submodule contents. Keep the license notices and provide the matching source when redistributing the plugin.

## Maintainer and AI workflow

Repository maintenance rules, AI-agent requirements, release safeguards, and
the project context summary are documented in [AGENTS.md](AGENTS.md).
