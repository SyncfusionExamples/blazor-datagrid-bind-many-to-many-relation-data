# Blazor DataGrid - Bind Many-to-Many Relation Data

## Overview

This sample demonstrates how to display and edit many-to-many relational data in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid). Since the DataGrid does not provide built-in support for directly binding many-to-many relationship properties, the implementation uses `ColumnTemplate` and `EditTemplate` to render related values and provide editing capabilities within the grid. The sample also demonstrates CRUD operations while managing relationship data, making it a useful reference for applications that need to present and maintain complex relational datasets in a DataGrid interface.

## Key Features

- Demonstrates display of many-to-many relational data in the Syncfusion Blazor DataGrid.
- Uses the `ColumnTemplate` feature to render related values within DataGrid columns.
- Uses the `EditTemplate` feature to provide a customized editing experience for many-to-many relationships.
- Demonstrates CRUD operations while maintaining relationship data.
- Shows how relationship information can be presented when direct DataGrid support for many-to-many binding is unavailable.
- Provides a practical implementation pattern for displaying related collections within a grid column.
- Demonstrates template-based customization for both display and edit scenarios.
- Maintains standard DataGrid functionality while extending support for relational data visualization and editing.
- Serves as a reference implementation for applications working with many-to-many entity relationships.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Grid-ManyToManyRelation.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Grid-ManyToManyRelation.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid Column Template documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/column-template

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
