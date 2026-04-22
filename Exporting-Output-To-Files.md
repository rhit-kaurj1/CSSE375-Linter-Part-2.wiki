# Milestone 3
## Overview
- Added an Export feature to the GUI so users can save lint results to a file
- The GUI now allows the user to run linters, click Export, choose a file path, and save the output
- After exporting, the system shows a success or error message depending on the result
- The user will run linters, click Export, choose a location, and the program will save the output to a file

## Analysis
#### The previous workflow had the save logic directly inside the GUI (SimpleLinterGui). That created two problems:
1. The GUI was handling both user interaction and file writing
2. The file-writing behavior was hard to test because it depended on the GUI

#### The requirement was to keep the system simple but separate the logic so it is easier to test. The solution needed:
* A way to move file-writing logic out of the GUI
* A simple method to handle exporting
* Minimal changes to the existing GUI flow
* The ability to test file writing without using the GUI


## Design
The design separates responsibilities into two parts:
1. GUI (View + Controller): handles user actions and messages
2. Exporter: handles writing output to a file

Key decisions:
* I created a small helper class called OutputExporter
* The GUI calls the exporter instead of writing the file directly
* I kept the design simple with only one method

Method used:
* export(Path outputPath, String outputText)

Responsibility split:
GUI:
* gets output text
* opens file chooser
* calls exporter
* shows success or error messages

Exporter:
* handles null output safely
* writes text to file in UTF-8
* throws an error if writing fails

## Implementation
Implemented the feature with small and focused changes:
#### Added exporter class
* Created OutputExporter.java
* Added export(Path, String) method
* Used Files.writeString(..., UTF_8)
* Converted null output to empty string
#### Updated GUI
* Added OutputExporter field
* Initialized it in the constructor
* Replaced direct file-writing code with outputExporter.export(...)
* Updated messages to use “Export” instead of “Save”
* Updated file chooser title to “Export Linter Output”

## Testing
I tested this feature in a few ways to make sure it works correctly.
#### Unit Testing
* Tested exporting normal text
* Tested exporting empty output
* Tested failure case (invalid path)
* All tests passed (4 passed, 0 failed)

#### Performance / Load Testing
* Selected multiple linters and ran the system
* Verified the system stayed stable and completed successfully

#### Security / Robustness Testing
* Tested invalid and non-existent file paths
* Verified the system did not crash and showed proper error messages

## Updated Requirement
The system shall allow the user to export lint output to a file from the GUI.
The system shall show a success message when export completes.
The system shall show an error message if export fails.
The export logic shall be separate from the GUI and testable.

## Updated Design Impact
This feature mainly changes how file writing is handled.
* The GUI no longer writes files directly
* A new exporter class handles file writing
* This reduces coupling between UI and file logic
* The design now includes a seam between GUI and exporter
This makes the system easier to test and maintain.

## Main Components Changed
- OutputExporter.java
New class that handles file writing
- SimpleLinterGui.java
Updated to call exporter and handle user messages
- SimpleLinterGuiView.java
Updated button text to “Export”
- SimpleLinterGuiUiSupport.java
Updated file chooser title
- OutputExporterTest.java
Added unit tests for export behavior