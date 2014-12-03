Some Magic sets (as provided by mtgjson) include non-standard booster distributions which aren't handled correctly by the default handling as-is. These sets will need to be massaged and stored in the repo. I _believe_ these sets are:

* Time Spiral (fold Timeshifted sheet into main set's JSON; set "slot" on Timeshifts)
* Innistrad (set "slot" on DFC)
* Dark Ascension (ditto)
* Dragon's Maze (setup the gate/shock/Maze's End slot. Can Maze's End appear other than in the Land slot?)
  * *I believe Maze's End only shows up in the land slot. --AC*

Additionally, Planar Chaos may need to be stored locally. Its booster field is `["rare","uncommon","uncommon","common","common","common","common","common","common","common","common","timeshifted common","timeshifted common","timeshifted common",["timeshifted rare","timeshifted uncommon"]]`, which _mostly_ works; but without some editing or code changes the timeshifted rares and uncommons will be picked equally often, rather than in correct proportion.

_Conspiracy itself would also need a slot for draft-matters, because the draft-matters cards come in different rarities. --AC_
***
As an additional question, I need to consider whether we want to make _all_ the sets listed in SetList.json available (it includes things like Duel Decks and the Commander's Arsenal), or just the expansions, or some selected mix (for example, we probably want Conspiracy).

> _"we probably want Conspiracy" - really? Are we proposing to add code to handle Cogwork Spy? Agent of Acquisitions? Cogwork Librarian? **Lore Seeker**? Whispergear Sneak and Paliano? All of them are probably doable, but would need quite a bit of extra coding and testing... --AC_