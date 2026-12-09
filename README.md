# Import RTF file in Blazor Rich Text Editor

Sample showing how to import RTF files into the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) using a file uploader and the uploader success event.

## Overview

This sample demonstrates reading an uploaded RTF file via the file uploader component, extracting the RTF content on upload success, and importing the resulting content into the Rich Text Editor for editing or display.

## Features

- **RTF file import support** - Demonstrates how to import Rich Text Format (RTF) documents into the Rich Text Editor.
- **Rich content conversion** - Converts RTF document content into editable Rich Text Editor format while preserving document structure.
- **Formatted content rendering** - Maintains text styles, fonts, paragraphs, lists, and other formatting elements during import.
- **File upload integration** - Allows users to select and upload RTF files directly into the editor.
- **Seamless content editing** - Enables imported RTF content to be viewed, modified, and formatted within the Rich Text Editor.
- **Document migration support** - Facilitates the transition of content from existing RTF documents into web-based editing applications.
- **Improved content management** - Simplifies the process of importing and managing externally created documents.
- **Cross-format compatibility** - Supports RTF files generated from applications such as Microsoft Word and other compatible editors.
- **Syncfusion Rich Text Editor integration** - Showcases document import capabilities using the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Import_RTF_File.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Import_RTF_File.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

Start the app, open the importer page, use the file uploader to pick an RTF file, and on upload success the sample imports the RTF content into the editor.

## Troubleshooting

- Ensure NuGet packages are restored and the project builds before running.
- If export fails, check browser console and server logs for errors and confirm any required licenses are configured.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## See also

- [Online examples](https://blazor.syncfusion.com/demos/rich-text-editor/overview?theme=fluent2)
- [Documentation](https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/import-export#import-to-rtf-file)

>Looking for the full Blazor Rich Text Editor component overview, features, pricing, and documentation? Visit the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) page.
