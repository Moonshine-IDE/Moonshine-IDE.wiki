> This page is targeted at contributors to [Moonshine IDE](https://moonshine-ide.com/). Most users should go to [Moonshine IDE documentation](https://moonshine-ide.com/docs/moonshine/moonshine_set_sdk.html) instead.

Moonshine IDE implements the [language server protocol](https://microsoft.github.io/language-server-protocol/), which means that it can potentially integrate code intelligence for any language where someone has implemented a _language server_. The instructions below explain how to update Moonshine's bundled third-party language servers.

* [ActionScript & MXML](#actionscript--mxml)
* [Groovy](#groovy)
* [Haxe](#haxe)
* [Java](#java)

## ActionScript & MXML

1. Copy *ide/MoonshineSharedCore/src/elements/as3mxml-language-server/bin/moonshine-as3mxml.jar* somewhere temporarily.

1. Delete the contents of *ide/MoonshineSharedCore/src/elements/as3mxml-language-server* to remove the old version of the language server.

1. [Download](https://github.com/BowlerHatLLC/vscode-as3mxml/releases) a new release from Github. You should download a *.vsix* file. This is an extension file for Visual Studio Code.

    * https://github.com/BowlerHatLLC/vscode-as3mxml/releases

1. Rename the file extension from *.vsix* to *.zip*.

1. Extract the archive's contents.

1. Find the *bin* and *bundled-compiler* folders in the archive, and copy them to *ide/MoonshineSharedCore/src/elements/as3mxml-language-server*.

1. Copy *moonshine-as3mxml.jar* back to its original location.

## Groovy

1. Delete *ide/MoonshineSharedCore/src/elements/groovy-language-server/groovy-language-server-all.jar* to remove the old version of the language server.

1. Build [prominic/groovy-language-server](https://github.com/prominic/groovy-language-server) from source, and find the compiled output at *build/libs/groovy-language-server-all.jar*.

1. Copy the *.jar* file into *ide/MoonshineSharedCore/src/elements/groovy-language-server*.

## Haxe

1. Delete the contents of *ide/MoonshineSharedCore/src/elements/haxe-language-server* to remove the old version of the language server.

1. Build [vshaxe/haxe-language-server](https://github.com/vshaxe/haxe-language-server) from source and find the compiled output in the *bin* folder.

1. Copy the files into *ide/MoonshineSharedCore/src/elements/haxe-language-server*.



## Java

1. Delete the contents of *ide/MoonshineSharedCore/src/elements/jdt-language-server* to remove the old version of the language server.

1. [Download](https://download.eclipse.org/jdtls/milestones/) a new milestone from the Eclipse website:

    * https://download.eclipse.org/jdtls/milestones/

1. Extract the archive's contents and add them to *ide/MoonshineSharedCore/src/elements/jdt-language-server*.

    The *jdt-language-server* folder should contain the following sub-folders:

    * *config_win*
    * *config_mac*
    * *config_linux*
    * *features*
    * *plugins*

1. Inside the *plugins* folder, look for a file with a name similar to this (the version number will be different):

    *org.eclipse.equinox.launcher_1.5.200.v20180922-1751.jar*

1. Open *ide/MoonshineDESKTOPevolved/src/actionScripts/languageServer/JavaLanguageServerManager.as*.

1. Find the constant named `LANGUAGE_SERVER_JAR_PATH` and update the name of the file with the new version number:

    ``` actionscript
    private static const LANGUAGE_SERVER_JAR_PATH:String = "plugins/org.eclipse.equinox.launcher_1.5.200.v20180922-1751.jar";
    ```