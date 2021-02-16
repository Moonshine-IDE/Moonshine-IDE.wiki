> This page is targeted at contributors to [Moonshine IDE](https://moonshine-ide.com/). Most users should go to [Moonshine IDE documentation](https://moonshine-ide.com/docs/moonshine/moonshine_set_sdk.html) instead.

Moonshine IDE implements the [debug adapter protocol](https://microsoft.github.io/debug-adapter-protocol/), which means that it can potentially  potentially integrate debugging for any language/runtime where someone has implemented a _debug adapter_. The instructions below explain how to update Moonshine's bundled third-party debug adapters.

- [Chrome](#chrome)
- [Firefox](#firefox)
- [HashLink](#hashlink)
- [HXCPP](#hxcpp)
- [SWF](#swf)

## Chrome

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/chrome-debug-adapter_ to remove the old version of the Google Chrome debugger.

1. [Download](https://github.com/microsoft/vscode-chrome-debug/releases) a new release from Github.

    - https://github.com/microsoft/vscode-chrome-debug/releases

1. Extract the archive's contents and copy them to _ide/MoonshineSharedCore/src/elements/chrome-debug-adapter_.

1. In a terminal, run the following commands in the _ide/MoonshineSharedCore/src/elements/chrome-debug-adapter_ folder.

    ```sh
    npm install
    npm run build
    npm prune --production
    npm dedupe
    rm .gitignore
    rm -r test
    rm -r out/test
    rm -r testdata
    ```

## Firefox

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/firefox-debug-adapter_ to remove the old version of the Mozilla Firefox debugger.

1. [Download](https://github.com/firefox-devtools/vscode-firefox-debug/releases) a new release from Github.

    - https://github.com/firefox-devtools/vscode-firefox-debug/releases

1. Extract the archive's contents and copy them to _ide/MoonshineSharedCore/src/elements/firefox-debug-adapter_.

1. In a terminal, run the following commands in the _ide/MoonshineSharedCore/src/elements/firefox-debug-adapter_ folder.

    ```sh
    npm install
    npm run build
    npm prune --production
    npm dedupe
    rm .gitignore
    rm -r node_modules/.cache
    rm -r testdata
    ```

## HashLink

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/hashlink-debug-adapter_ to remove the old version of the HashLink debugger.

1. [Download](https://github.com/vshaxe/hashlink-debugger/releases) a new release from Github.

    - https://github.com/vshaxe/hashlink-debugger/releases

1. Extract the archive's contents and copy them to _ide/MoonshineSharedCore/src/elements/hashlink-debug-adapter_.

1. In a terminal, run the following commands in the _ide/MoonshineSharedCore/src/elements/hashlink-debug-adapter_ folder.

    ```sh
    npm install
    haxe build.hxml
    npm prune --production
    npm dedupe
    rm .gitignore
    ```

Some libraries may be missing on your system when you try to run `haxe build.hxml`. If this command fails, install the library and try again.

## HXCPP

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/hxcpp-debug-adapter_ to remove the old version of the HXCPP debugger.

1. [Download](https://github.com/vshaxe/hxcpp-debugger/releases) a new release from Github.

    - https://github.com/vshaxe/hxcpp-debugger/releases

1. Extract the archive's contents and copy them to _ide/MoonshineSharedCore/src/elements/hxcpp-debug-adapter_.

1. In a terminal, run the following commands in the _ide/MoonshineSharedCore/src/elements/hxcpp-debug-adapter_ folder.

    ```sh
    npm install
    haxe build.hxml
    npm prune --production
    npm dedupe
    rm .gitignore
    ```

## SWF

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/swf-debug-adapter_ to remove the old version of the SWF debugger for Adobe AIR and Flash Player.

1. [Download](https://github.com/BowlerHatLLC/vscode-swf-debug/releases) a new release from Github. You should download a _.vsix_ file. This is an extension file for Visual Studio Code.

    - https://github.com/BowlerHatLLC/vscode-swf-debug/releases

1. Rename the file extension from _.vsix_ to _.zip_.

1. Extract the archive's contents.

1. Find the _bin_ and _bundled-debugger_ folders in the archive, and copy them to _ide/MoonshineSharedCore/src/elements/swf-debug-adapter_.