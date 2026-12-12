# View

View a past diary entry by date.

## 1. Check for Arguments

- **With Argument:** If an argument (date format) is passed, directly show the contents of the diary entry for that date.
- **Without Argument:** Proceed to Step 2.

## 2. List Recent Entries

Show the user the past 7 diary entries in date format:

- **Date Format:** Display dates as YYYY-MM-DD (e.g., 2025-03-31)
- **Entry Count:** Show entries 7 through 1
- **Prompt:** Ask the user which entry they would like to view specifically

Example format:
```
Available entries:
1. 2025-03-31
2. 2025-03-30
3. 2025-03-29
4. 2025-03-28
5. 2025-03-27
6. 2025-03-26
7. 2025-03-25

Which entry would you like to view?
```

- **More Entries:** If the user requests more, extend the list further back and repeat the prompt.

## 3. Display Entry

- **Entry Folder:** Navigate to the diary folder for the selected date (e.g., ./my-daily-diary/YYYY-MM-DD)
- **File Name:** Display the contents of entry.md from that folder
- **No Alterations:** Make absolutely no changes, edits, or alterations to the diary entry.
- **Full Content:** Show the complete diary entry exactly as written, including:
  - **Datetime:** The date and time at the top
  - **Diary Content:** The full diary contents in the middle

- **Entry Not Found:** If no entry exists for the requested date, inform the user and return to Step 2 or 1 respectively.
