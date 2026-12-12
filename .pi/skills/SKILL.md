---
name: my-daily-diary
description: "Help write and manage diary entries. Use when composing, editing, or organizing diary entries. This skill helps with daily reflections, journaling, and maintaining personal memories."
metadata:
  author: "Sunny You"
  version: 1.0.0
disable-model-invocation: true
---

# My Daily Diary

This skill gives you the capability to maintain a diary journal with the help of your AI assistant. 

Core principles:

- You can write a diary entry with AI assisted prompts. You can choose to free write or have AI grill you about the day. Encourages meaningful reflection and prompting deeper thinking about experiences and emotions.
- Making edits to past entries as you remember them
- Viewing your journal and reading through past entries

# CRITICAL: ARGUMENT ROUTER

The arguments supplied after the skill invocation determine which functionality is allowed to execute.

## Step 1: Argument validation (MANDATORY)

Inspect the arguments before doing anything else.

IF arguments are empty or contains only whitespace:

1. Display the Available Commands table.
2. Do not execute any commands.
3. Do not call any tools.
4. Do not inspect files or external resources.
5. Give helpful message on how to invoke the skill. Example `/my-daily-diary write`.
6. STOP immediately after displaying the table.

IF arguments are not empty:

1. Parse the first argument as the command identifier.
2. Match it against the supported commands.
3. Execute ONLY the matching command.
4. Pass remaining arguments to that command.

If the command is unknown:
- Display an invalid command message.
- Display the Available Commands table.
- STOP.

## Commands

| Command | Category | Description | Reference |
|---|---|---|---|
| `write` | Write | Compose a new diary entry by free write | [reference/write.md](reference/write.md) |
| `simple` | Write | Compose a new diary entry by answering a few simple questions | [reference/simple.md](reference/simple.md) |
| `deep` | Write | Compose a new diary entry by having the AI grill you about the day | [reference/deep.md](reference/deep.md) |
| `edit [target]` | Edit | Edit an existing entry | [reference/edit.md](reference/edit.md) |
| `view [target]` | View | List and view past entries | [reference/list.md](reference/list.md) |

## Command Implementations

Only execute these sections when their corresponding
command is explicitly supplied.