# Anki Vocabulary Card Creation Instructions

## User Preferences for Anki Vocabulary Cards

### AnkiConnect Integration

When the user requests creating Anki vocabulary cards, use the AnkiConnect API with HTTP requests to `localhost:8765`.

#### Prerequisites
- Anki must be running with AnkiConnect plugin installed
- Verify connection first if uncertain

#### User's Preferred Vocabulary Card Format

Use this template for creating vocabulary cards:

```powershell
$json = '{"action": "addNote", "version": 6, "params": {"note": {"deckName": "Vocabulary by Copilot", "modelName": "Basic", "fields": {"Front": "[WORD]", "Back": "<b>Pronunciation:</b> /[PRONUNCIATION]/<br><br><b>Definition:</b> [DEFINITION]<br><br><b>Etymology:</b> [ETYMOLOGY]<br><br><b>Example sentences:</b><br>• [EXAMPLE_1]<br>• [EXAMPLE_2]<br><br><b>Synonyms:</b> [SYNONYMS]"}, "tags": ["vocabulary", "[PART_OF_SPEECH]", "[ORIGIN]", "copilot-enhanced"]}}}'; Invoke-RestMethod -Uri "http://localhost:8765" -Method Post -Body $json -ContentType "application/json"
```

#### User Preferences:
1. **Default Deck**: "Vocabulary by Copilot"
2. **Card Type**: Basic model
3. **Front Field**: Simple word only (e.g., "attest", not "attest (verb)")
4. **Back Field**: Rich HTML format with:
   - Pronunciation in IPA format
   - Clear definition
   - Etymology when available
   - Multiple example sentences
   - Comprehensive synonyms list
5. **Tags**: Include part of speech, origin, and "copilot-enhanced"
6. **Formatting**: Use HTML tags (`<b>`, `<br>`) for structure

#### Common Actions User May Request:
- Create new vocabulary cards
- Create new decks
- Update existing cards
- Check AnkiConnect connection
- List available decks

#### Important Notes:
- **Duplicate Detection**: Anki prevents duplicate cards based on first field content across the entire collection (not deck-specific)
- **Tool Preference**: Use PowerShell `Invoke-RestMethod` for API calls (not curl or other tools)
- **Error Handling**: Always check the `error` field in responses; `null` indicates success
- **Field Formatting**: User prefers clean, simple front fields with detailed HTML-formatted back content
- **Connection Verification**: Test with version action if uncertain about AnkiConnect status
- **API Version**: Use version 6 for all AnkiConnect requests

### Common AnkiConnect Commands

#### Check Connection
```powershell
$json = '{"action": "version", "version": 6}'; Invoke-RestMethod -Uri "http://localhost:8765" -Method Post -Body $json -ContentType "application/json"
```

#### List Decks
```powershell
$json = '{"action": "deckNames", "version": 6}'; Invoke-RestMethod -Uri "http://localhost:8765" -Method Post -Body $json -ContentType "application/json"
```

#### Create New Deck
```powershell
$json = '{"action": "createDeck", "version": 6, "params": {"deck": "[DECK_NAME]"}}'; Invoke-RestMethod -Uri "http://localhost:8765" -Method Post -Body $json -ContentType "application/json"
```

#### Update Existing Card
```powershell
$json = '{"action": "updateNoteFields", "version": 6, "params": {"note": {"id": [NOTE_ID], "fields": {"Front": "[NEW_FRONT]", "Back": "[NEW_BACK]"}}}}'; Invoke-RestMethod -Uri "http://localhost:8765" -Method Post -Body $json -ContentType "application/json"
```