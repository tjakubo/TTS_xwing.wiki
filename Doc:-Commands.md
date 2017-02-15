This page contains full reference on what commands do.

Commands are a design element in this table mod and the most basic way of interacting with ships. If something happens after a button click, it's probably an underlaying command doing this.

**ENTERING COMMANDS:** To enter a command on a object right click it, click in the lowest box in context menu (that's object description box), delete everything if it is not empty, write your command code there (no apostrophes) and click somewhere on the table or empty space to close the context menu. Command will be performed. [Short image guide here](http://imgur.com/a/yYaHk).

Almost all commands (few exceptions, listed at the end) are performed on ships (technically - objects of 'Figurine' type). Whitespace characters inserted after/before command are ignored. Don't insert spaces in the middle anywhere though.

Command <- description

## I. Movement commands that detect overlaps
    
s# <- Perform a straight, # - speed (0-5 inclusive)  
k# <- Perform a koiogran turn, # - speed (0-5 inclusive)  
br# <- Perform bank right, # - speed (1-3 inclusive)  
bl# OR be# <- Perform bank left, # - speed (1-3 inclusive)  
tr# <- Perform turn right, # - speed (1-3 inclusive)  
tl# OR te# <- Perform turn left, # - speed (1-3 inclusive)  

bl#s OR be#s OR br#s <- Perform Segnor's loop, # - speed, direction like with banks  
tl#t OR te#t OR tr#t <- Perform Talon roll, # - speed, direction like with turns  
bl#r OR be#r OR br#r <- Perform reverse bank, # - speed, direction like with banks  
s#r <- Perform reverse straight, # - speed

**Technical note:**  
Adding 's', 't' and 'r' on the end of the command should work with most moves (s <- turn 180deg at the end, t <- turn 90 deg inward at the end, r <- do the move in reverse). You can use this to e.g. quickly resolve IG-88D ability, entering 'tr3s'/'te3s' instead of doing a turn and rotating model manually. Announcements handle weird moves like this. Adding more than one modifier ('br3ts') or one that doesn't make sense ('s3t') should not go through but if it will, outcome is undefined. Just undo it.

## II. Movement commands that ignore overlaps

xr <- Barrel roll right, no forward/backward wiggle  
xrb <- Barrel roll right while sliding as much backwards as possible  
xrf <- Barrel roll right while sliding as much forwards as possible  
xe OR xl <- Barrel roll left, no forward/backward wiggle  
xeb OR xlb <- Barrel roll left while sliding as much backwards as possible  
xef OR xlf <- Barrel roll left while sliding as much forwards as possible  

cs <- Decloak straight  
cr OR cl OR ce OR [add b/f at the and of any] <- Decloak with direction/slide convention same as with barrel rolls

**Technical note:**
If your ship physcalli lands on something afer you move, you can easily undo it manually. For fine-tuning wiggle or performing highly specialized stuff like "Echo" decloak, unlock the ship and grab a template (see [[Manual movement tips]] for help). Automation of this is planned but not high priority (things like following cursor for adjustments need a lot of workarounds/duct tape/bug prone methods).

## III. Move history related commands
Positions are saved every time your ship finishes a move (rests on the table after an automated movement) or when you use 'keep' command, see below.

q OR undo <- Go to the previous saved position or move to the last saved position if your ship is not already on it (so also undoes accidental nudges)  
z OR redo <- Go to the next saved position (undo an undo you could say)  
keep <- Save current position to ship move history (do 'keep', move it manually and 'undo' if you need to e.g. reassign dials)

**Technical notes:**  
Move history is stored as a "list" that does not allow branching out. If you undo some moves and then perform another move, move history you undid through is thrown away and new position is saved at the end of history that was still there behind.

## IV. Automated dial handling commands
See [[Doc: Automated dials]] for details on what they are and what they do.

sd <- Save the nearest dial layout to this ship. It is fit to work smoothly with layouts that appear when you click Lay out on provided dial stacks. If you didn't scatter the dials manually, it should only assign dials from correct sized area, you can scale the dial stack BEFORE clicking Lay out and have more tight layout and it will work fine. Your ship doesn't have to be perfectly on the middle of a layout for it to work. Assigned dials will be highlighted and appropriate message written in chat, VERIFY if everything went well. 

rd <- Unassign and flip (so you can see which were unassigned) all dials assigned to this ship. Unassigned dials can be flipped back and reused.

cd <- Creates a visualizaton of zone from which dials would be assigned if you used 'sd' command. Remnant from the past, with "smart" dial assignment using 'sd' there's pretty much no use for it anymore.

## V. Other commands

r <- ON A SHIP spawns a range ruler model. Adjusts to small/large based ships, includes aux arcs. Deletes the ruler if used again (this can also be done by clicking a button on it).

r <- ON A BOMB TOKEN spawns range 1 ruler. This obviously only works on bombs that explode in a radius. Delete the ruler by clicking a button on it.