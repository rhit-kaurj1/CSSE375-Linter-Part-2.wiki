# Milestone 3
## Overview
The New Run button is a feature that lets users quickly reset the app so they can start a new linting run. With one click, it clears old results, deselects all linters, and resets the status to “Ready.” It keeps the file list the same so users don’t have to add files again. This makes it easier to run multiple checks in a row without repeating setup steps. It improves the overall experience by making the tool feel faster and more organized.

## Analysis
Before this feature, users had to manually clear results, deselect linters, and check the status. This required multiple steps and could be confusing, especially for new users. It also increased the chance of mistakes, like forgetting to deselect a linter or misreading the status. The main problem was that there was no single way to fully reset the system. Users needed a quick, reliable way to return the app to a clean state without affecting their files.

## Design
The button is placed in the action panel with other main controls like “Run Linters” and “Export.” This makes it easy to find and keeps the layout consistent. The design follows the same pattern used in the GUI, where each button has a clear purpose and a connected action handler. The name “New Run” was chosen because it clearly tells users what the button does. The design also ensures the button is disabled while the program is running to avoid conflicts.

## Implementation
The button is added in the GUI view and connected to an event handler in the main GUI class. When the user clicks it, the handler runs a method that clears the results area, deselects all linters using the existing model, and updates the status label to “Ready.” This reuses existing functions instead of creating new complex logic. The implementation is simple and efficient, and it keeps responsibilities separated between the view and controller.

## Testing
Testing focuses on making sure the feature works in all situations. Unit tests check that the button exists, is enabled at the right time, and correctly updates the UI. Integration tests check that everything works together, including clearing results, updating status, and deselecting linters. Manual testing is also done by running the program and clicking the button in different scenarios, such as after running linters or while they are running. These tests confirm the feature is reliable.

## Updated Requirement
The system now includes a requirement for a New Run button that resets the application state. It must clear all results, deselect linters, and reset the status label while keeping the file list unchanged. The button should be easy to access, respond quickly, and be disabled while the program is running. This ensures the feature is both useful and safe to use.

## Updated Design Impact
This feature improves the overall workflow by reducing multiple steps into one. It makes the system easier to use and lowers the chance of user errors. It also improves consistency since all reset actions are handled in one place. The impact on performance is very small since the operations are simple. The design remains clean and maintainable, and the feature can be extended later if needed.

## Main Components Changed
Changes were made mainly in the GUI classes. The view was updated to include the new button and display it in the layout. The main GUI class was updated to handle the button click and perform the reset actions. No changes were needed in the file model or linter model since existing methods like deselectAll() were reused. This keeps the changes small and avoids adding unnecessary complexity.