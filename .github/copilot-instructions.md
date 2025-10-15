# GitHub Copilot Instructions

## Overview

This document serves as the main entry point for GitHub Copilot instructions in this workspace. For specific tasks, consult the dedicated instruction files referenced below.

## Specialized Instructions

### Anki Vocabulary Cards

When the user requests creating Anki vocabulary cards, refer to the detailed instructions in:
- **File**: `.github/instructions/anki-vocabulary.instructions.md`
- **Summary**: Use AnkiConnect API with user's preferred format (simple front field, rich HTML back field with pronunciation, definition, etymology, examples, and synonyms)
- **Default Deck**: "Vocabulary by Copilot"
- **Tool**: PowerShell with `Invoke-RestMethod` to `localhost:8765`

## Chat Modes

### Anki Vocabulary Assistant

For dedicated vocabulary card creation sessions, use the specialized chat mode:
- **File**: `.github/chatmodes/anki-vocabulary-assistant.chatmode.md`
- **Purpose**: Focused assistant for creating comprehensive vocabulary cards
- **Features**: Automated card creation, deck management, connection verification
- **Personality**: Efficient vocabulary tutor focused on educational content

## General Coding Preferences

- Use clear, well-commented code
- Prefer PowerShell for Windows automation tasks
- Explain what actions are being performed
- Provide verification steps when possible