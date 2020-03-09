> This page is targeted at contributors to [Moonshine IDE](https://moonshine-ide.com/). Most users should go to [Moonshine IDE documentation](https://moonshine-ide.com/docs/moonshine/moonshine_set_sdk.html) instead.

Moonshine IDE implements the [debug adapter protocol](https://microsoft.github.io/debug-adapter-protocol/), which means that it can potentially  potentially integrate debugging for any language/runtime where someone has implemented a _debug adapter_. The instructions below explain how to update Moonshine's bundled third-party debug adapters.

- [Chrome](#chrome)
- [Firefox](#firefox)
- [SWF](#swf)

## Chrome

1. Delete the contents of *ide/MoonshineSharedCore/src/elements/chrome-debug-adapter* to remove the old version of the Google Chrome debugger.

1. [Download](https://github.com/microsoft/vscode-chrome-debug/releases) a new release from Github.

    * https://github.com/microsoft/vscode-chrome-debug/releases

1. Extract the archive's contents and copy them to *ide/MoonshineSharedCore/src/elements/chrome-debug-adapter*.

1. In a terminal, run the following commands in the *ide/MoonshineSharedCore/src/elements/chrome-debug-adapter* folder.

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

1. Delete the contents of *ide/MoonshineSharedCore/src/elements/firefox-debug-adapter* to remove the old version of the Mozilla Firefox debugger.

1. [Download](https://github.com/firefox-devtools/vscode-firefox-debug/releases) a new release from Github.

    * https://github.com/firefox-devtools/vscode-firefox-debug/releases

1. Extract the archive's contents and copy them to *ide/MoonshineSharedCore/src/elements/firefox-debug-adapter*.

1. In a terminal, run the following commands in the *ide/MoonshineSharedCore/src/elements/firefox-debug-adapter* folder.

    ```sh
    npm install
    npm run build
    npm prune --production
    npm dedupe
    rm .gitignore
    rm -r node_modules/.cache
    rm -r testdata
    ```

## SWF

1. Delete the contents of *ide/MoonshineSharedCore/src/elements/swf-debug-adapter* to remove the old version of the SWF debugger for Adobe AIR and Flash Player.

1. [Download](https://github.com/BowlerHatLLC/vscode-swf-debug/releases) a new release from Github. You should download a *.vsix* file. This is an extension file for Visual Studio Code.

    * https://github.com/BowlerHatLLC/vscode-swf-debug/releases

1. Rename the file extension from *.vsix* to *.zip*.

1. Extract the archive's contents.

1. Find the *bin* and *bundled-debugger* folders in the archive, and copy them to *ide/MoonshineSharedCore/src/elements/swf-debug-adapter*.