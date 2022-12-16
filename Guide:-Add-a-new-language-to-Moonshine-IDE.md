The purpose of this document is to explain to a Moonshine IDE contributor how to add a new programming language to Moonshine IDE, including displaying syntax, adding a new project type, and launching a language server for code intelligence. This is not a trivial set of tasks, so expect this document to be long and complex. Additionally, it may not necessarily be written in an order where someone can follow along step by step. For best understanding, read the document in its entirety at least once before starting implementation. Be ready to refer back to it frequently, and expect to jump around a bit to recall all of the necessary details. Finally, it is also worth remembering that every language has its own unique features and quirks, so there are likely to be important things that this document will not cover for a particular language that may not be implemented for other languages yet. In other words, expect a certain amount of new development where this document simply cannot guide you.

## Notes

- In this document's example code, _XYZ_ is often used in class, method, and variable names. Consider this a generic placeholder for the actual name of the new language being implemented.

- Moonshine IDE originally targeted the ActionScript ecosystem only. It now supports a variety of languages, such as Java, Groovy, and Haxe. Certain features of Moonshine IDE have not yet been cleanly refactored into separate plugins for each language. There are a few remaining places containing `if`/`else` chains or `switch` statements used to identify the current language. This is admittedly _not ideal_, and it _will be refactored_ in the future to make the code less tightly-coupled. One of the purposes of writing this document is to create a record of where exactly all of the remaming unrefactored code can be found.

## Plugins

Adding a new language to Moonshine IDE involves creating one or more _plugins_. Moonshine IDE supports organizing code into plugins to make it possible to add new features and languages while keeping parts of the code separated and organized in a way that makes the whole IDE easier to maintain for contributors.

Generally, each language has three plugins:

- _Syntax_: manages highlighting keywords and other language constants with different colors in the editor.
- _Project_: manages opening, saving, and configuring projects for the language.
- _Language server_: manages launching and communicating with the _language server_ for a language, which provides code intelligence features, such as completion, hover documentation, function signature help, and more.

As the introduction to this document warns, there are some other features currently handled in legacy code that is currently shared by all languages, instead of being cleanly separated into the each language's own plugins.

- _File and project templates_ are handled by `TemplatingPlugin` for all languages.

## Syntax plugin

A language's syntax plugin allows an editor to display the language's keywords and other syntax highlighted in different colors.

- The [Moonshine-IDE repo](https://github.com/Moonshine-IDE/Moonshine-IDE) includes a number of syntax plugins in [_ide/MoonshineSharedCore/src/actionScripts/plugin/syntax_](https://github.com/Moonshine-IDE/Moonshine-IDE/tree/master/ide/MoonshineSharedCore/src/actionScripts/plugin/syntax).
- Create an implementation of `ILineParser` for the language.
    - The [moonshine-feathersui-text-editor repo](https://github.com/Moonshine-IDE/moonshine-feathersui-text-editor) includes a number of line parsers in [_src/moonshine/editor/text/syntax/parser_](https://github.com/Moonshine-IDE/moonshine-feathersui-text-editor/tree/master/src/moonshine/editor/text/syntax/parser).
    - Most languages can extend `LineParser` as a base class. Some more complex languages (such as those based on XML) may need to extend `ContextSwitchLineParser` instead. 
    - A line parser regular expressions to identify language syntax, such as keywords, comments, strings, numeric values, etc.
- Create a syntax format builder for the language. [Examples](https://github.com/Moonshine-IDE/moonshine-feathersui-text-editor/tree/master/src/moonshine/editor/text/syntax/format)
    - Maps syntax identified by the `ILineParser` to `TextFormat` objects that are used by the `TextEditor` for coloring/styling.
    - Uses `SyntaxFontSettings` and `SyntaxColorSettings` passed in from Moonshine IDE to determine which fonts and colors to use.
- The syntax plugin should listen for a few events.
    - EditorPluginEvent.EVENT_EDITOR_OPEN is dispatched when any new editor is opened by Moonshine. Check its file extension to see if the syntax plugin should handle the new editor. It will apply font and color styles, and also "smart" editor features such as bracket identification, auto-closing character pairs, and strings to use for single and multiline comments (all of these features are optional, and some languages may not support one or more of them).
    - TextEditorSettingsEvent.SYNTAX_COLOR_SCHEME_CHANGE is dispatched when Moonshine changes its color scheme (such as light, dark, or monokai). When the color scheme changes, the syntax plugin should update the text editor's styles.
    - TextEditorSettingsEvent.FONT_SIZE_CHANGE is dispatched when Moonshine changes the editor font size. The syntax plugin should update the text editor's styles.

## File Templates

>  **Warning:** File templates are currently managed by `TemplatingPlugin` for all languages. This is one of the places where Moonshine still needs a bit of refactoring to decouple this functionality into separate plugins for each language.

- The Moonshine-IDE repo includes a number of **file** templates in [_ide/MoonshineSharedCore/src/elements/templates/files/](https://github.com/Moonshine-IDE/Moonshine-IDE/tree/master/ide/MoonshineSharedCore/src/elements/templates/files/).

An object-oriented language will probably need templates for a _class_ and an _interface_, at the minimum. Some OOP languages may have more types that might be considered just as prominent (such as enums or structures), and it's certainly possible to add more file templates for those too. For scripts and other languages where types are not commonly placed into seperate files, a generic _XYZ File.xyz_ template may be more appropriate instead. It depends on the language. The examples below show how to add _class_ and _interface_ templates, but the example code is easy to modify to add more or different file templates.

A template file will include _tokens_, which will dynamically replaced when the file is created. Tokens start with the `$` character and are usually followed by a word or phrase in camel-case.

The following is the contents of the _Java Class.java.template_ template file:

```
package $packageName;

$imports
$modifierA $modifierB class $fileName $extends $implements
{
    public $fileName()
    {
    }
}
```

It contains several tokens that Moonshine IDE will replace when creating a concrete class, including:

- `$packageName` is the package where the class is located. For instance, `com.example`.
- `$imports` is a list of imports that should be added for subclasses or implemented interfaces.
- `$modifierA`, `$modifierB`, and `$modifierC` (the last one isn't used in this template) is used for keywords that modify the class, such as `public` and `final` for Java. 
- `$fileName` is the name of the file, without the extension. It is also used for the class name.
- `$extends` will contain the `extends` keyword and the superclass, if there is a superclass.
- `$implements` will contain the `implements` keyword and interfaces, if any were chosen by the user.

The following is the contents of the _Java Interface.java.template_ template file:

```
package $packageName;

$imports
$modifierA interface $fileName $extends
{
    
}
```

It's very similar, but fewer tokens are required.

Every language has different syntax, so it is up to the reader to create appropriate templates for the language being added. However, since most OOP languages are very similar, it's often possible to copy and modify these templates to create _XYZ Class.xyz.template_ and _XYZ Interface.xyz.template_ using different syntax.

In `TemplatingPlugin`, add member variables to store the file location of the file templates.

```as3
private var templateXYZClass:FileLocation;
private var templateXYZInterface:FileLocation;
```

Then, in `TemplatingPlugin.readTemplates()`, assign those static variables:

```as3
files = templatesDir.resolvePath("files/XYZ Class.hx.template");
if (!files.fileBridge.isHidden && !files.fileBridge.isDirectory)
   templateXYZClass = files;

files = templatesDir.resolvePath("files/XYZ Interface.hx.template");
if (!files.fileBridge.isHidden && !files.fileBridge.isDirectory)
    templateXYZInterface = files;
```

These values will be passed to the `NewXYZFilePopup`, which we'll create in the next section.

Create a new file named _NewXYZFilePopup.mxml_ in _ide/MoonshineSharedCore/src/components/controls/popup/newFile/_. This will be used to create a view that allows a user to customize the file.

Copy the contents from _NewJavaFilePopup.mxml_ and replace references to `Java` with the new language name, such as `XYZ`. Further changes may be necessary, but this is a good starting point.

In `TemplatingPlugin`, add a member variable for the new file view:


```as3
private var newXYZComponentPopup:NewXYZFilePopup;
```

In `TemplatingPlugin.handleNewTemplateFile(), add one or more new cases for the new language.

```as3
case "XYZ Class":
    openXYZTypeChoose(event, false);
    break;
case "XYZ Interface":
    openXYZTypeChoose(event, true);
    break;
```

Copy the entire `TemplatingPlugin.openJavaTypeChoose` and `TemplatingPlugin.handleJavaPopupClose` methods, and replace references to `Java` with the new language name, such as `XYZ`.

In `TemplatingPlugin.onNewFileCreateRequest()`, you may need to customize how the package/module name in the new language is replaced.

## Project Templates

- The Moonshine-IDE repo includes a number of **project** templates in [_ide/MoonshineSharedCore/src/elements/templates/projects/](https://github.com/Moonshine-IDE/Moonshine-IDE/tree/master/ide/MoonshineSharedCore/src/elements/templates/projects/).

- Create a directory with the name of the project template. For instance, if the new language is named _XYZ_, an appropriate name might be _XYZ Project_.

- Inside the new directory, create a file inside the template directory named _$Settings.xyzproj.template_ (replace _xyzproj_ with the project file extension that is used by the new language).

> In this case `$Settings` in the file name is a special _token_ that will be replaced dynamically by Moonshine when the new project is created.

Using the XML project file format designed for the new language, populate this file with sensible defaults. Values that need to be populated dynamically (such as the name of the project, or specific file paths, or any other configuration options available to the user) may include tokens starting with the `$` character as placeholders. Later, we'll create a view that Moonshine will display for the user to customize these values, and we'll write the code that populates the values of these tokens. As an example, AS3 and Haxe projects have a `$SourcePath` token that Moonshine populates with a specific path at the time of project creation.

```
<classpaths>
  <class path="$SourcePath" />
</classpaths>
```

- Inside the project template directory, create a subdirectory for the project's primary classpath. For many languages, it might be called _src_, but some languages may have a different naming convention (we should aim to follow the convention that each particular language community prefers).

- Inside the classpath directory, create a file named _$ProjectName.xyz.template_. Replace _xyz_ with the appropriate file extension for source files in the new language. `$ProjectName` is another token that Moonshine typically uses. However, some languages may have different naming conventions for the main class or file. For instance, maybe it should always be called _Main.xyz_. That's fine. Again, the aim is to follow common naming conventions for each particular language. 

Populate this file with an appropriate _Hello World_ style of content for the new language. For a simple Haxe project, that looks like this (notice the use of the `$ProjectName` token again):

```hx
class $ProjectName
{
    static function main():Void {
        trace("Hello, Haxe!");
    } 
}
```

_XYZ Project.xml_

<?xml version="1.0" encoding="UTF-8" ?>
<templates>
    <template displayHome="true">
        <title>XYZ Project</title>
        <homeTitle>XYZ Project</homeTitle>
        <name>XYZ Project</name>
        <icon>XYZ Project.png</icon>
        <description>Create a XYZ project.</description>
    </template>
</templates>

_icons/XYZ Project.png_

## Project File Format

Adding a new language to Moonshine involves creating a file format for the projects using that language.

Moonshine IDE's existing project files are derived from from project files created by the FlashDevelop and HaxeDevelop editors. Generally, Moonshine IDE can open existing projects from these editors, but Moonshine may also extend these formats with additional fields that don't exist in the other editors.

For a new language, The file extension should start with an abbreviation of the language (or the full name, if short enough) followed by _proj_. ActionScript 3.0 is typically abbreviated as AS3 and The Haxe file extension is _.hx_, so we get _.as3proj_ and _.hxproj_, respectively.

These existing project files contain XML. Generally, when adding a new language, developers are encouraged to create a similar format to the existing project types, for consistency.

Include the XML header. Then, the root element should be `<project>`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<project>
</project>
```

> If the new language's project file format ever needs to change in the future, it may be appropriate to add a version number at that time, like `<project version="2"/>`. However, for the first version, the version may be omitted.

Most compilers allow developers to specify a directory containing source files for the language, commonly called a classpath.

```xml
<?xml version="1.0" encoding="utf-8"?>
<project>
  <classpaths>
    <class path="../OtherProject/src"/>
    <class path="src"/>
  </classpaths>
</project>
```

If Moonshine should expose compiler or linker options for the user to configure, include a `<build>` element. Each option should be exposed as an `<option>` element with the option name specified using an attribute, formatted in camel-case.

Boolean values should use `True` and `False` with the first letter capitalized.
Strings and numeric values need only be valid XML values. For instance, if a string contains &, it will become &amp;.

If Moonshine exposes a free-form field for more advanced options, it is common to add a final `<option additional=""/>` element

```xml
<?xml version="1.0" encoding="utf-8"?>
<project>
  <build>
    <option optionOne="False" />
    <option anotherOption="123" />
    <option theThirdOption="string" />
    <option additional="--abc --def=true" />
  </build>
</project>
```

## Project plugin

A project plugin adds new project types to Moonshine

- Extend ProjectVO for the new project type.
- Choose a file extension, like .javaproj, .hxproj, etc.
- Create a project importer and exporter. (see classes like JavaImporter and JavaExporter)

- Add a create project class (see CreateJavaProject, CreateHaxeProject)
- Add a build plugin (see MavenBuildPlugin, HaxeBuildPlugin)
- Handle new project type in CleanProject

- The project plugin should extend `PluginBase` and implement `IProjectTypePlugin`.
- The project plugin should listen for at least one event.
    - NewProjectEvent.CREATE_NEW_PROJECT

- Add a new type to ProjectMenuTypes for the language.

```as3
public static const XYZ:String = "XYZ";
```

In `TemplatingHelper.getTemplateMenuType()`, add the names of the file templates to the `switch` body, and limit those templates to the new `ProjectMenuTypes.XYZ` type.

- In `ProjectMenu.getProjectMenuItems()`, customize the **Project** menu items for the language. This typically includes build, clean, and other tasks.

```as3
if (project is XYZProjectVO)
{
    return getXYZMenuItems();
}
```

The method `getXYZMenuItems()` will return a `Vector.<MenuItem>`.

## Language server plugin

A language server plugin launches a language server when a project for the new language is opened. It requires a project plugin to be implemented first.

- The language server plugin should extend `PluginBase` and implement `ILanguageServerPlugin`.

## Other

Add `else if` for `XYZProjectVO` to `UtilsCore.setProjectMenuType()`

Add `ProjectMenuTypes`

```as3
public static const XYZ:String = "xyzproject";
```


## Integration

To include all of the new plugins in Moonshine, they should be referenced by the `IProjectBridgeImpl` class.

- Add references to each of the three plugins to the array returned by `IProjectBridgeImpl.getDefaultPlugins()`.
- Add references to any of the plugins that don't have any settings to the array returned by `IProjectBridgeImpl.getPluginsNotToShowInSettings()`. In other words, if the plugin has some settings, don't add it here.