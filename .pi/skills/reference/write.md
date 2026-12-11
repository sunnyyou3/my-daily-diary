# Write

Compose a diary entry by free write. 

## 1. Have the user write

Wait for the user to finish composing their diary entry.

- **Continuous Write:** Have the user continuously write until a 'Done' is submitted.
- **No Interference:** Do not alter, edit, or interfere with the user. 
- **Reiterate:** Show back to the user exactly what they have written so far, DO NOT omit anything. 
- **Completion:** The user explicitly lets you know that they have finished writing the diary entry.

## 2. Confirm Completion

Make no changes to the user's diary entry and draft the entry to be written into a md file.

- **Datetime:** Date the current day and time to the top
- **Diary Content:** Have the diary contents in the middle
- **Location:** Confirm with the user where the diary entry will be stored: A folder inside the "my-daily-diary" folder dated with today's date. For example: ./my-daily-diary/2025-03-31.

## 3. Write to file

Write exactly what you have shown the user in Step 2 to the file.

- **Entry Folder:** Create a folder named with today's date if it does not exists.
- **File Name:** They diary entry will be saved as entry.md.
- **Entry Clash:** If an entry already exists for today's date. Append to currently existing file.