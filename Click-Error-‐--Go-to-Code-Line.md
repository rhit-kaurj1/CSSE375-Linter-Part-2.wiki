# Milestone 4
## Overview
The “Go to Error” feature was added to make the results pane interactive. Instead of only reading an error message, the user can now click a “Go to error” link, which opens the correct source file, jumps to the exact line, and highlights it. This makes fixing errors much faster because the user no longer has to manually search through files. The overall flow is that the user runs the linter, clicks the link next to an error, and immediately sees where the issue is in the code.

## Analysis
Before this feature, the workflow had a few issues. Users had to manually find the file and line number, which took extra time and made debugging harder. The results pane was also static, so there was no direct interaction with the errors. The goal of this feature was to improve usability without breaking any existing behavior. The solution needed to support clickable error messages, correctly open files and jump to lines, and handle errors like missing files or invalid line numbers. It was also important to keep the original lint output unchanged and make sure the export feature continued to work the same way. Finally, the design needed to separate GUI logic from file-handling logic to keep the code clean and testable.

## Design
The design separates the system into three main parts: the GUI, a formatter, and a navigator. The GUI handles user interaction, such as displaying results and responding to clicks. The formatter is responsible for converting plain lint output into HTML with clickable “Go to error” links. The navigator handles opening the file, validating the line number, and highlighting the correct line. One key design decision was to keep the raw lint output separate from the HTML display version, so exporting would not include any HTML. Another decision was to use a simple HTML-based approach with a JEditorPane instead of building a more complex UI component. This keeps the implementation beginner-friendly and easier to maintain.

## Implementation
The implementation was done with small and focused changes. A new class, LintResultHtmlFormatter, was created to scan the lint output and add clickable links next to each error. It also handles cases where the linter only provides a class name by matching it to selected files. Another class, SourceFileNavigator, was added to handle file operations such as reading the file, validating the line number, and highlighting the correct line in a simple dialog. 

The GUI was updated to use a JEditorPane so it can display HTML and detect clicks. A hyperlink listener was added to capture click events, extract the file path and line number, and pass them to the navigator. The GUI also keeps both a raw text version of the output for exporting and an HTML version for display.

## Testing
This feature was tested in multiple ways to make sure it works correctly. Unit tests were added to verify that the formatter correctly creates clickable links and that the navigator properly handles file operations. Boundary value testing was used for line numbers, including testing the first line, last line, and values outside the valid range. Additional robustness testing was done to check behavior when files are missing or when line numbers are invalid. In all cases, the system showed clear error messages instead of crashing. Existing tests were also run to ensure that the export feature and other functionality were not affected.

## Updated Requirement
- The system shall allow users to click an error in the results pane and open the corresponding file. 
- The system shall jump to the correct line and highlight it for easy visibility. 
- The system shall display clear error messages when the file does not exist or the line number is invalid. 
- The system shall not modify the original lint output, and the export feature shall continue to produce plain text output without HTML.

## Updated Design Impact
This feature changes how results are displayed and interacted with in the GUI. The results pane now uses HTML instead of plain text to support clickable links. A formatter layer was added to transform output into a clickable format, and a navigator class was introduced to handle file operations. These changes reduce coupling between the GUI and file-handling logic, making the system easier to test, maintain, and extend in the future.

## Main Components Changed
LintResultHtmlFormatter.java
- New class that creates clickable “Go to error” links

SourceFileNavigator.java
- New class that opens files and highlights lines

SimpleLinterGui.java
- Updated to handle click events and connect components

SimpleLinterGuiView.java
- Updated to use JEditorPane for clickable results

LintResultHtmlFormatterTest.java
- Added tests for link generation

SourceFileNavigatorTest.java
- Added tests for file navigation and error handling