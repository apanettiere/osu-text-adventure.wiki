<html><head></head><body><h1>Known Issues and Technical Debt</h1>
<h2>Known Issues</h2>

Issue | Severity | Notes
-- | -- | --
Win condition at lighthouse not fully triggered | High | Fixed in Sprint 1
Use command not implemented for all items | Medium | Fixed in Sprint 1
River player movement not finalized | Medium | Player can enter river tiles with the raft but controls and transitions between river rooms do not feel smooth yet
Ocean player movement not finalized | Medium | Open waters area is large and movement needs to feel different from walking on land
Map feature labels can overlap in small rooms | Low | Visual only, does not affect gameplay
No code review since solo project | Low | 271 automated tests help catch issues but there is no second set of eyes on the code


<h2>Technical Debt</h2>
<ul>
<li><code>game_state.py</code> is too large and handles movement, gathering, crafting, eating, status, and save/load all in one file. Planned refactor at the start of Sprint 2 to split it into smaller modules for movement, combat, commands, and loot</li>
<li>Loot reveal logic is tied to examine and could be made more general to support other trigger types later</li>
<li>Save file location is hardcoded and should be configurable</li>
<li>River and ocean movement need their own handling logic separate from land movement before more water content is added</li>
</ul></body></html>