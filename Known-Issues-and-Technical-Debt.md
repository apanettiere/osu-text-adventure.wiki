# Known Issues and Technical Debt

## Known Issues

| Issue | Severity | Notes |
| --- | --- | --- |
| Win condition at lighthouse not fully triggered | High | Examine works but end game sequence is incomplete |
| Use command not implemented for all items | Medium | Movement gating works but use verb does nothing for some items |
| Map feature labels can overlap in small rooms | Low | Visual only, does not affect gameplay |

## Technical Debt

- The `game_state.py` file is getting large and could be split into smaller handlers for movement, commands, and loot
- Loot reveal logic is tied to examine and could be made more general to support other trigger types later
- Save file location is hardcoded and should be configurable