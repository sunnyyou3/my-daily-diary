# Edit

Edit an existing diary entry by date.

## 1. Check for Arguments

- **With Argument:** If an argument (date format) is passed, use that date to locate the diary entry.
- **Without Argument:** Proceed to Step 2.

## 2. Select Entry

- **Ask User:** If no date argument was provided, show the user a list of available entries and ask which one they would like to edit.
- **Display Entry:** Show the contents of the selected diary entry so the user can review what currently exists.

## 3. Gather Changes

- **Ask User:** Ask the user what they would like changed or updated in the diary entry.
- **Clarify:** If the user's request is ambiguous, ask for clarification before proceeding.

## 4. Apply Changes

- **Exact Changes:** Make the changes exactly as the user has requested.
- **No Alterations:** Do not add, remove, or modify any content beyond what the user has specifically asked for. Make absolutely no other changes to the diary entry.
- **Reiterate:** Show back to the user the updated diary entry exactly as it will appear after the edit. Confirm that they are satisfied with the changes before proceeding.

## 5. Update File

- **Entry Folder:** Navigate to the diary folder for the selected date (e.g., ./my-daily-diary/YYYY-MM-DD)
- **File Name:** Update the contents of entry.md with the edited version.
- **Entry Clash:** If no entry exists for the requested date, inform the user and return to Step 2 or 1 respectively.
