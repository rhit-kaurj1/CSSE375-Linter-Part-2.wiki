# Milestone 2
## Overview
- Added linter selection to the GUI so users can choose exactly which linters run
- The GUI now displays all available linters as checkboxes, plus Select All and Deselect All controls
- Updated the Run action to execute only the user-selected linters instead of always running the full set
- The user will pick a file, select the linters they want, and click Run
- The program will only run the linters that were selected and then show the results

## Analysis
The previous workflow did not let users control which linters were executed per run. That created two problems:
#### 1. Users got extra warnings they did not ask for
#### 2. Running all linters every time made focused debugging slower
The requirement is to keep the existing linter architecture but add user-level control in the GUI. 
To do that cleanly, the solution needed:
- A UI representation of available linters
- A way to map checkbox state back to linter objects
- Validation so users cannot run with no files or no linters selected
- Minimal impact on the backend runner logic


## Design
The design separates responsibilities into three parts:
- Selection part: keeps track of all the linters and which ones are checked
- View (GUI): shows the checkboxes and buttons like Select All / Deselect All
- Run logic: when you click Run, it checks what’s selected and only runs those linters
#### Key decisions:
- I connect each linter to a checkbox so the UI and what actually runs always match
- I still use the existing way the program creates linters, I just pass them into the selection part
- Added simple checks so if no file or no linters are selected, it shows a warning
- I kept it running in the background (SwingWorker) so the GUI doesn’t freeze while it’s running

## Implementation
Implemented the feature with focused GUI side changes and small runner integration updates:
### Checkbox setup for linters
I made a selection model that takes all the linters and creates a checkbox for each one.
## Updated the GUI layout
I added a new section called “Select Linters” in the main GUI. It shows all the checkboxes in order. I also added buttons for Select All and Deselect All.
### Connected the buttons
I wired the Select All and Deselect All buttons to actually update the checkboxes.
### Updated the Run button
When the user clicks Run, it now:
- checks if a file is selected
- checks if at least one linter is selected
- runs only the selected linters
I made sure things like skipped files, readable files, and the run summary still work the same as before.


## Testing
I tested this in a few simple ways to make sure everything works.
### Unit-level runner verification
- I checked what happens if there are no files or no linters selected
- I made sure only the selected linters actually run
- I checked that the output/results look correct
### Factory/config verification
- Confirmed enabled linter sets are built correctly from configuration
- Confirmed threshold-based linter configuration still works as expected
### Full system test
I ran the whole flow like a real user would:
- load files
- load config
- create linters
- run them
Then I checked that the results show the expected issues
### Manual GUI testing
- I made sure all the linter checkboxes show up
- I tested Select All and Deselect All buttons
- I checked that clicking Run with no linters shows a warning
- I checked that when I select specific linters, only those run and the results update correctly

## Updated Requirement
The system shall allow the user to choose which linters to run before starting analysis.

## Updated Design Impact
This feature mainly changes the GUI layer and lightly affects the run flow. The GUI now displays available linters as checkboxes and passes only the selected linters into the run process. The backend linter creation logic stays mostly the same.

## Main Components Changed
- SimpleLinterGUI or main GUI class: displays checkboxes and buttons
- selection model/helper class: tracks which linters are selected
- runner integration: runs only selected linters