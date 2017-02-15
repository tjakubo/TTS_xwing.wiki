Saving and loading games in TTS is tricky scripting-wise. We're not given free game state handling, any information that should carry over has to be handled manually (both save and load side) and creates perfect breeding ground for bugs.  
See [[Undoing things]] page for tips on how to recover without using save-load/rewind.


Because of that:
# **DO NOT USE THE REWIND BUTTON**
* Do not save if loading haven't completed - this save will be probably useless
* If you're playing multiplayer and are not the host, host issues can translate to your game and save and load won't help
* **Only save and continue game in progress from a loaded save if absolutely neccesary (host has to leave or something)**
 * Before save, let all moves finish, return all dials to hidden zones, turn off range rulers
 * After load, verify if dials are still assigned OK, reassign may but (shouldn't) be needed
 * After load, verify if all ships are responsive. A 'keep' command on each for example.
 * Move history is not (yet?) carried over. Keep that in mind.
* If loading a game produces errors or is misbehaving right away, ditch it and proceed to the pseudo-load hack below

### Pseudo-save-load
For when you _really_ need to salvage a broken save or reload stuff and continue playing. Zero guarantees. Well, getting frustrated is the most certain outcome.  
 * Select all ships, obstacles, pilot and upgrade cards, tokens (shield, EM). Only the things you need to carry over to continue though. Don't need to be all at once but do stuff below for each.
 * Lock them by pressing L.
 * Right click them, select Toggles -> check Persistent.
 * (finally) Just press Games, Workshop and load a fresh table, these should (yes!) persist
 * Do 'keep' command on each ship, assign its dials, do 'q' command to put it back where it was, see [[Doc: Commands]]
 * Hopefully continue playing. Have fun if you leave Persistent checked and do some accidental rewind/load.