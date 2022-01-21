## Summary

Visual Editor provides a way to design an interface visually and then generate an application based on this design in different languages

There are currently three different versions of the Visual Editor.  We would like to [unify these designs](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/787):
- Flex Visual Editor ([#6](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/6)).  Convert mockup components to Flex code.  This design is obsolete.
- PrimeFaces Visual Editor ([#165](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/165)).  This was intended to be the main framework, which would be used for different languages.  Currently this only supports PrimeFaces
- Domino Visual Editor - This has new components that are based on the components in HCL Domino Designer.   For now, this is independent of the PrimeFaces Visual Editor components.  The following languages are supported for output:
    - [Domino](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/646) - Generate a Domino database.  Only forms are supported currently:
    - [Apache Royale](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/675) - Generate an Apache Royale UI application.  This will require a backend implementation.

## Repository Overview

### VisualEditorConverterLib

Repository:  https://github.com/Moonshine-IDE/VisualEditorConverterLib

Purpose:  Define object representations of the Visual Editor components, and converters for the different target languages.

Major Classes and Packages:
- [Components](https://github.com/Moonshine-IDE/VisualEditorConverterLib/tree/master/src/components)
    - [Domino components](https://github.com/Moonshine-IDE/VisualEditorConverterLib/tree/master/src/components/domino)
- [Converters](https://github.com/Moonshine-IDE/VisualEditorConverterLib/tree/master/src/converter)
- [DominoConverter](https://github.com/Moonshine-IDE/VisualEditorConverterLib/blob/60dc2fc1ac2baeb383a3c684f1b2bab21482b84d/src/converter/DominoConverter.as)
- TODO:  Describe any other major packages or directories

### MockupVisualEditor

Repository:  https://github.com/Moonshine-IDE/MockupVisualEditor

Purpose:  Implement the mockup editor UI.

Major Packages and Classes:

surfaceComponents class: work for visual components in the visual editor.

propertyEditors class: work for the property of the visual components.

- [Domino](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/domino)
    - [Domino surfaceComponents components](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/domino/surfaceComponents/components)
    - [Domino propertyEditors for components](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/domino/propertyEditors)
- [Flex](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/flex)
    - [Flex surfaceComponents components](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/flex/surfaceComponents)
    - [Flex propertyEditors components](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/flex/propertyEditors)
- [PrimeFaces](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/primeFaces)
    - [PrimeFaces surfaceComponents components](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/primeFaces/surfaceComponents)
    - [PrimeFaces propertyEditors components](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/master/src/view/primeFaces/propertyEditors)

TODO:  Describe any other major packages or directories

### Moonshine-IDE

Repository:  https://github.com/Moonshine-IDE/Moonshine-IDE

Purpose:  Integration and templates.

Major Packages and Classs:
- Domino converter:  [VisualEditorViewer#getMxmlCode()](https://github.com/Moonshine-IDE/Moonshine-IDE/blob/0ef50f9236d4a3d2f296a3b3f729aa0022ba17a9/ide/MoonshineDESKTOPevolved/src/actionScripts/plugins/ui/editor/VisualEditorViewer.as#L409) will identify projects and files, and perform Domino conversions based on the project and file types.
- Apache Royale converter:  [This line](https://github.com/Moonshine-IDE/Moonshine-IDE/blob/86af3b9a00dd79900ba5be7b0cf8505690f53bad/ide/MoonshineDESKTOPevolved/src/actionScripts/plugins/as3project/CreateProject.as#L989)  will convert the current open Domino Visual Editor project to an Apache Royale project.
- TODO:  Describe any other major packages or directories



##  Implementation Guidelines

### Flex Visual Editor

This is obsolete, but we will add documentation if we revisit this later.

### PrimeFaces Visual Editor

Primary Issue: [#165](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/165)

Primary Branches: None Active

Components:
- Template:  TODO
- Mockup Controls:  TODO
- Converter:  TODO

#### How to add a new control

TODO:  guidelines on what classes need to be added and where to add a new control to the mockup

#### How to add a new language

TODO:  guidelines on where to start when adding support for a new output language.  We can keep this as a high-level, theoretical framework for now.


### Domino Visual Editor

Primary Issues
- [Apache Royale](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/675)
- [Domino](https://github.com/Moonshine-IDE/Moonshine-IDE/issues/646)

Major Branches:
- Apache Royale:  `features/issue_675_royale_generate_domino_visual_editor`
    - [Moonshine-IDE](https://github.com/Moonshine-IDE/Moonshine-IDE/tree/features/issue_675_royale_generate_domino_visual_editor)
    - [MockupVisualEditor](https://github.com/Moonshine-IDE/MockupVisualEditor/tree/features/issue_675_royale_generate_domino_visual_editor)
    - [VisualEditorConverterLib](https://github.com/Moonshine-IDE/VisualEditorConverterLib/tree/features/issue_675_royale_generate_domino_visual_editor)
- Domino:  `features/issue_646_ve_notes_domino_support_fresh` (CLOSED)
    - [Moonshine-IDE](https://github.com/Moonshine-IDE/Moonshine-IDE/tree/features/issue_646_ve_notes_domino_support_fresh)
    - TODO:  MockupVisualEditor
    - TODO:  VisualEditorConverterLib

Components:
- Template:  
    - [Royale Template](https://github.com/Moonshine-IDE/Moonshine-IDE/tree/features/issue_675_royale_generate_domino_visual_editor/ide/MoonshineSharedCore/src/elements/templates/projects/Apache%20Royale%20Project%20REST)
    - [Domino Template]:TODO
- Mockup Controls:  TODO
- Converter:  
    - Domino Conversion:  TODO
    - Royale Conversion
        - The conversion is triggered from Project > Generate Apache Royale Project.  This triggers [this method](https://github.com/Moonshine-IDE/Moonshine-IDE/blob/4363a2a14cfb8623d07937c0d2d12ad3fa7b7ccf/ide/MoonshineDESKTOPevolved/src/actionScripts/plugins/as3project/CreateProject.as#L989).  
        - This triggers a chain of methods through MockupVisualEditor:  [CreateProject.as](https://github.com/Moonshine-IDE/Moonshine-IDE/blob/4363a2a14cfb8623d07937c0d2d12ad3fa7b7ccf/ide/MoonshineDESKTOPevolved/src/actionScripts/plugins/as3project/CreateProject.as#L989) > [EditingSurface.as](https://github.com/Moonshine-IDE/MockupVisualEditor/blob/1d01e7a4f15072fd03d7da380d5c99e9977a7ae7/src/view/EditingSurface.mxml#L208) > [EditingSurfaceWriter.as](https://github.com/Moonshine-IDE/MockupVisualEditor/blob/1d01e7a4f15072fd03d7da380d5c99e9977a7ae7/src/utils/EditingSurfaceWriter.as#L271) > [Div.as](https://github.com/Moonshine-IDE/MockupVisualEditor/blob/885d7d4bc462d3a5855fcd3040bcf0b7cf7af0a6/src/view/primeFaces/surfaceComponents/components/Div.as#L446))
        - The root component is converted in [VisualEditorConverterLib, Div.as](https://github.com/Moonshine-IDE/VisualEditorConverterLib/blob/fe765974acb3672f3bcd8bc9606f198f654577a6/src/components/primeFaces/Div.as#L211).  
        - This will iterate through the [components](https://github.com/Moonshine-IDE/VisualEditorConverterLib/tree/features/issue_675_royale_generate_domino_visual_editor/src/components/domino) in the Visual Editor tree and generate a corresponding interface.  

                  

#### How to add a new control

TODO:  guidelines on what classes need to be added and where to add a new control to the mockup

#### How to add a new language

TODO:  guidelines on where to start when adding support for a new output language.  We can keep this as a high-level, theoretical framework for now.
