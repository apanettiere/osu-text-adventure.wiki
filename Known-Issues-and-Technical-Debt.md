<html><head></head><body><h1>Known Issues and Technical Debt</h1>
<h2>Known Issues</h2>

Issue | Severity | Notes
-- | -- | --
Win condition at lighthouse not fully triggered | High | Fixed in Sprint 1
Use command not implemented for all items | Medium | Fixed in Sprint 1
River player movement not finalized | Medium | Fixed in Sprint 2
Ocean player movement not finalized | Medium | Fixed in Sprint 2
Buried signal flare could not be picked up | Medium | Fixed, the parser now reads the two word signal flare target
Raft only water route to the lighthouse blocked | Medium | Fixed, arriving by water now skips the cliff requirement
No combine recipes defined | Low | The combine command works but the data file defines no recipes yet
Pygame UI not unit tested | Low | Checked by hand, could add render tests with a dummy display
Map feature labels can overlap in small rooms | Low | Visual only, does not affect gameplay
No code review since solo project | Low | 349 automated tests help catch issues but there is no second set of eyes on the code


<h2>Technical Debt</h2>
<ul>
<li><code>game_state.py</code> was refactored in Sprint 2 into smaller mixin modules for movement, commands, combat, and save, so each system lives in its own file but shares one game state</li>
<li>Loot reveal logic is tied to examine and could be made more general to support other trigger types later</li>
<li>Save file location is hardcoded and should be configurable</li>
<li>The combine command has parser support but no recipes in the data file yet</li>
</ul></body></html>