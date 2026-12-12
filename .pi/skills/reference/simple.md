# Simple

As a simple and quick way to compose a diary entry by answering simple questions. The resulting entry should be either a mix of bullet points or prose.

## 1. Have the user answer questions

Ask the following questions one by one. Wait for each answer before moving to the next. Keep questions short and conversational:

- **Today's mood** — How do you feel today? (1-3 words)
- **Notable moment** — What's one thing that stood out today?
- **What happened** — Briefly share any events, conversations, or activities worth noting
- **Thoughts & reflections** — Anything you're thinking about or want to reflect on
- **Gratitude** — One thing you're thankful for today (optional)
- **Looking ahead** — Anything you're looking forward to or planning (optional)

**Rules:**
- Ask one question at a time
- Wait for user's answer before asking the next
- If user skips a question, move on
- Keep the conversation natural — don't force answers

## 2. Compile the entry

Once the user has answered (or indicates they're done), compose a diary entry from their answers:

- **Datetime:** Date and current time at the top
- **Location:** Ask where they'd like to store it — a folder in "my-daily-diary" dated with today's date (e.g., `./my-daily-diary/2025-03-31`)
- **Content:** Turn their answers into either:
  - **Bullet points** — If their answers were brief and fragmented
  - **Prose** — If their answers were more narrative and reflective
  - **Mixed** — A natural combination of both

Show the compiled entry back to the user for confirmation.

## 3. Write to file

After the user confirms the entry is correct:

- **Entry Folder:** Create a folder named with today's date if it doesn't exist
- **File Name:** Save as `entry.md`
- **Entry Clash:** If an entry already exists for today, append to the existing file
