> This page is targeted at contributors to [Moonshine IDE](https://moonshine-ide.com/). Most users should go to [Moonshine IDE documentation](https://moonshine-ide.com/docs/moonshine/moonshine_set_sdk.html) instead.

Moonshine IDE implements the [language server protocol](https://microsoft.github.io/language-server-protocol/), which means that it can potentially integrate code intelligence for any language where someone has implemented a _language server_. The instructions below explain how to update Moonshine's bundled third-party language servers.

- [ActionScript & MXML](#actionscript--mxml)
- [Groovy](#groovy)
- [Haxe](#haxe)
- [Java](#java)

## ActionScript & MXML

1. Copy _ide/MoonshineSharedCore/src/elements/as3mxml-language-server/bin/moonshine-as3mxml.jar_ somewhere temporarily.

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/as3mxml-language-server_ to remove the old version of the language server.

1. [Download](https://github.com/BowlerHatLLC/vscode-as3mxml/releases) a new release from Github. You should download a _.vsix_ file. This is an extension file for Visual Studio Code.

    - https://github.com/BowlerHatLLC/vscode-as3mxml/releases

1. Rename the file extension from _.vsix_ to _.zip_.

1. Extract the archive's contents.

1. Copy the contents of the _extension_ folder from the archive to _ide/MoonshineSharedCore/src/elements/as3mxml-language-server_.

1. Copy _moonshine-as3mxml.jar_ back to its original location.

## Groovy

1. Delete _ide/MoonshineSharedCore/src/elements/groovy-language-server/groovy-language-server-all.jar_ to remove the old version of the language server.

1. Build [prominic/groovy-language-server](https://github.com/prominic/groovy-language-server) from source, and find the compiled output at _build/libs/groovy-language-server-all.jar_.

1. Copy the _.jar_ file into _ide/MoonshineSharedCore/src/elements/groovy-language-server_.

## Haxe

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/haxe-language-server_ to remove the old version of the language server.

1. Build [vshaxe/haxe-language-server](https://github.com/vshaxe/haxe-language-server) from source (see the README for instructions) and find the compiled output in the _bin_ folder.

1. Copy the files from _bin_ into _ide/MoonshineSharedCore/src/elements/haxe-language-server_.

1. Copy _LICENSE.md_ into _ide/MoonshineSharedCore/src/elements/haxe-language-server_.

## Java

1. Copy _ide/MoonshineSharedCore/src/elements/jdt-language-server/plugins/moonshine-jdt.jar_ somewhere temporarily.

1. Delete the contents of _ide/MoonshineSharedCore/src/elements/jdt-language-server_ to remove the old version of the language server.

1. [Download](https://download.eclipse.org/jdtls/milestones/) a new milestone from the Eclipse website:

    - https://download.eclipse.org/jdtls/milestones/

1. Extract the archive's contents and add them to _ide/MoonshineSharedCore/src/elements/jdt-language-server_.

    The _jdt-language-server_ folder should contain the following sub-folders:

    - _bin_
    - _config_win_
    - _config_mac_
    - _config_linux_
    - _config_ss_win_
    - _config_ss_mac_
    - _config_ss_linux_
    - _features_
    - _plugins_

1. Copy _moonshine-jdt.jar_ back to its original location.

1. In a text editor, open the _bin/jdtls.py_ script from the language server. Look near the end of this file for the list of command line options used to launch the language server with the Java executable. In Moonshine's `JavaLanguageServerManager` class, update the options before `-cp`, if they have changed (_bin/jdtls.py_ uses `-jar`, but we use `-cp` to avoid some issues with discovering a file name that changes between versions).