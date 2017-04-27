This guide is intended to lead you step-by-step from no TTS knowledge to finishing an X-Wing TMG game on TTS alone (singleplayer). If you have that figured out, you can follow the [[Setting up a multiplayer game]] or [[Joining a multiplayer game]] mini-tutorials to face off against someone else!

# The Guide:

PREAMBLE: **DO NOT USE REWIND BUTTON IN TTS IF YOU PLAY X-WING**  
This is the arrow in top left, or what happens if you click Ctrl+Z by default.  
Just don't, EVER. There are other mechanisms to undo bad things, see the [[Undoing things]] page. Built-in rewind will break things semi-randomly and pretty much invalidate any bug report. Sorry, there's just too much to handle if we wanted to keep things sane and working through rewinds.
See [[TTS configuration and you]] for settings help (useful stuff, really).

[This image album](http://imgur.com/a/j5a9s) contains pics that will be linked ahead (it may be easier to scroll through it rather than click each).


## I. Creating the game
1. Make sure you perform the steps from [[Getting started]] page. This is the very basics and prerequisites to know what we're talking about later.  
2. Start up Steam and then Tabletop Simulator.   
3. Since we're going solo, we can just click Singleplayer in the main menu.
4. Click the blue Workshop tile on the left, then choose the "Unified X-Wing mod" to load it up.  
5. Wait for loading to complete! It is very important, if it is still loading or stuck for some reason (try restarting if it's going for more than 5 minutes), YOU CANNOT CONTINUE! ([pic](http://imgur.com/9ncRKLM))    
7. Click your name in the upper right corner -> Change Color. Then click any of the four colored circles by the colored zones (Green/Red/Teal/Blue). After you do this, zone of your color becomes translucent - this is your hidden zone. You can see things inside, others cannot, same goes for other colors zones and players ([pic1](http://imgur.com/GGfMKJT), [pic2](http://imgur.com/ZUqcKDu)).  
8. [optional, if you want to simulate an opponent in front of you] Select the Zone Tool (fourth from top on the left bar, F4 shortcut) and either left click the hidden zone (colored rectangle zone) opposite of you to delete it, or right click it and change its color to same as the one you chose. This will allow you to play both sides without color switching ([pic1](http://imgur.com/plbBKUX), [pic2](http://imgur.com/E376Fzi)).

## II. Building a list
Building a list basically means getting all the ships, cards and other elements you need to play the game ready.  
*If you want to simulate both sides of the battle (not need to get the hang of the game), either copy and paste the objects you get after the step 12. to have an "opposing" squad or you just go through this part twice*  
We will use the built-in list spawner to greatly speed up the process. To make this as painless as possible, you are able to assemble your squad online (in a browser, outside the game) using some of the great, free tools available like [xwing-builder.co.uk](http://xwing-builder.co.uk/) or [Geordanr github.io builder](http://geordanr.github.io/xwing/), and then quickly make this squad appear in game, ready for use.  

Right now we will use pre-made snippets for both squads. You can look at the [[Doc: Squad Building]], "Squad Builder" section to see how these snippets are made using any of the supported building sites.

1. Focus your view on the side tray that has "Collection, Builder, None" options (bigger one).  
2. Click Squad Builder button, wait for things to complete loading ([pic](http://imgur.com/i6yMCFB)).  
3. Select and copy **the whole line** (triple-click in most browsers) under **one** of the LIST headers below ([pic](http://imgur.com/9oLWWuE)):  
LIST 1 (do not select this line):  
```Red Squadron Veteran + R2 Astromech (27) Jess Pava + Weapons Guidance (27)```  
LIST 2 (do not select this line):  
```Epsilon Squadron Pilot (15) “Epsilon Leader” (19) “Zeta Leader” (20)```  
4. Go back to the game, click Initialize button near the big bag.  
5. Right click the Spawn Me note that appeared, click inside the **lowest** textbox in the context menu (last element of it, empty by default, dim "Description" text inside), paste the copied text there ([pic](http://imgur.com/fXYfXtD)).  
6. Click somewhere on the table or empty space to close the context menu.
7. See if everything you have copied and pasted appeared under the Spawn Me title on the note.  
8. If it looks OK, click Spawn Me button.  
9. Things should spawn, let them load ([pic](http://imgur.com/csjXYwH)).  
10. The Spawn Me note should change its title to **SUCCESS**. No red text errors or notes highlighted red should appear. If this is not the case, something went wrong, reload, try again, contact us if this persists ([pic](http://imgur.com/vcfrbxD)).
11. Select (hold click, drag) all the things that appeared and are sitting on the inset part of the tray.
12. Click and hold on any selected thing until everything lifts up, then drag it somewhere on your half of the playing table (near hidden zone of your color).  
13. You can click "None" on the side tray to get rid of unnecessary things and make it available for use to others. Also right click and click Delete on the "Spawn Me" note. 
14. Start laying out the pieces you got on your play area. ([This pic](http://imgur.com/3M372Ap)) shows an example of a convenient layout. Keep in mind that bags and decks (stacked cards) need to be clicked and held until they lift to move them. If you accidentally pull something out of the bag, you can safely select it and then hit delete key to remove it. If you pull from a card deck, drag and drop the card on top if it to put it back there.  
15. If you're satisfied, you can either repeat the process to have an "opposing" squad in front of you that you'll simulate a battle against, or just leave it there and play versus an imaginary opponent or fight between your ships.  
16. [optional, if you're experienced with X-Wing TMG] If you want to grab some obstacles for use later, you can draw them from the three locked obstacle-shaped bags on the edge of the table. Just click and quickly drag away to grab one, then you can click numbers on your keyboard while mousing over the obstacle to switch between its shapes. Don't shake it around too much while moving it, it randomizes the shape (which you can change any time). Later, after placing an obstacle on the play area, click 'L' key while mousing over it to lock it.    

## III. Game setup  
This is a nice saving point. Right now all we did is get some elements laid out, scripts we used to get that done are finished. If you want to have a point to revert to if you screw up later during this guide (or for whatever other reason), you can click Games button at the top, then Create button at the top of new window, name it and click Save. If you want to load it up, click Games, then Saved Games tile on the left and click on the savegame your created. Keep in mind that you can't just save and load at any point, see the [[Save & Load basics]] page.  

1. Draw dial decks from the small red/blue "[Ship name] Dials" bags. You want one deck drawn from appropriate bag for each ship you will be playing. Our lists are simple now so it's just few guys piloting ships of one, same type (it's written under pilot name on pilor cards). Therefore we have one bag to draw from, and we take as much decks from it as we have pilots ([pic](http://imgur.com/mXKsZML)). Again, once decks are drawn, hold click on them until a small lift if you want to move them. You have to click while the deck is highlighted (outlined) - if you accidentally click the button on it instead, individially delete cards it expanded into and draw another deck.  
2. Place the first deck in the lower-left corner of your hidden zone and click Lay Out button ([pic1](http://imgur.com/zgiqdvz), [pic2](http://imgur.com/SgXL5hU)). You can now see how big the layout is after expansion.  
3. Place another deck in the lower left corner of whatever free space you have in the hidden zone, click Lay Out button ([pic](http://imgur.com/o8fEJI5)). Repeat until you have as much layouts as pilots ready ([pic](http://imgur.com/rO9uj2p)).  
4. Make sure non of the cards lay on others. Delete and re-do whole layouts if they are. If you still have free space, you can select and move whole layouts, spacing them out in your hidden zone neatly ([pic](http://imgur.com/y8Whzgt)).
5. Grab each ship model and place it roughly on the middle of one of the dial layouts ([pic](http://imgur.com/zhN894u)).  
6. **For each ship model:**
6.1 Right click the ship model, opening context menu, MAKE SURE NOTHING ELSE IS SELECTED (highlighted) WHEN YOU RIGHT CLICK IT.  
6.2 Click in the lowest text box, under pilot name, empty by default (same one we pasted the list on the notecard in).  
6.3 Type in 'sd' without the apostrophes ([pic](http://imgur.com/ZIlE5ye)).  
6.4 Click somewhere on the table or empty space to close the context menu.  
6.5 Verify that ship was moved on a center of the layout, layout was highlighted green and there were no errors or warnings displayed in chat - success message says "XXX had YYY dials assigned (YYY total)" ([pic](http://imgur.com/CaxlS6Z)).  
6.6 Move the ship outside the zone somewhere.  
7. Please note that you cannot move your dial layouts after you assign them (that's what we just did). If you're unhappy with assignment, right click the ship and type in 'rd' in the lowest box to unassign dials (they are flipped as a indicator, you an flip back and re-use them). You shouldn't bother with any of that if you're following the steps though.  
8. This is the point where game-specific setup starts and you would decide initiative with your opponent (see generic X-Wing TMG guides). Rule-wise, obstacle setup happens now if you use them.  
9. [optional, if using obstacles] Click the Toggle Rulers button near obstacle bags to toggle between states until GREEN rulers are out, depicting a box with boundaries range 2 away from playmat edges. Alternate placing obstacles with your opponent, click L on an obstacle if it is where you want it to be, locking it.  
10. Ship setup takes place now. Click the Toggle Rulers button near obstacle bags to toggle between states until RED rulers are out, depicting areas range 1 from each player edge. Follow the ship setup rules (standard: by pilot skill ascending).  
11. Click Toggle Rulers button again until playmat is cleared of rulers.

## IV. Standard game flow
This part will show you how to go through standard game phases efficiently.  
From now on, I'll say "perform/use XXX command on a ship", which will mean to right click it and type in XXX in the lowest box, then clicking away to close the context menu, as we did before and is described on [[Doc: Commands]] page.

### 1. **Planning phase**
To assign a dial to ship, first locate which dial layout is his. Mousing over any dial should show you the name of pilot this layout is assigned to ([pic](http://imgur.com/FELKvDC)). If no dial layout shows the pilot name you are looking for, something must've gone wrong during the assignment.

Each dial card in a layout represents a move just like a position on a real dial would. To choose a dial for the ship it is assigned to, pick it up, click F or middle mouse button while holding it to flip it (do it while it is still in your hidden zone so opponent doesn't see the move), and drag it out, placing anywhere on the table. When you drop it, dial owner name and Flip/Delete buttons should appear. You can lift and move this dial any time or click Delete to return it to your hiden zone (goes back like before you picked it up). Simply picking up another dial while one is out makes the former automatically return as if you clicked Delete on it. You're set to proceed when each of your ships in play has a dial set on the table. When you're playing multiplayer, you should indicate to the other guy that you're set and wait for him to do the same.

Assign a dial to each ship ([pic](http://imgur.com/zwMYlmZ)).

### 2. **Activation phase**
In standard play, ships activate by pilot skill ascending. The usual way of activating a ship is clicking Flip on his dial, revealing it. Then you simply click Move to perform the move you dialed in. After yor ship is moved, it is time to perform actions. Quick rundown below will show you how you can quickly perform most common actions.  
 * **Focus** - press F button on the dial or draw a focus token from middle of the table and drop it next to your ship.  
 * **Evade** - press E button on the dial or draw an evade token from middle of the table and drop it next to your ship.  
 * **Target Lock (measure)** - press A, then R on the dial to bring up a range ruler.  
 * **Target Lock (acquire)** - press A, then TL on the dial or grab a TL token from the middle of the table and drop it on your ship. Then pick up the token and dropped it on the ship you locked on.  
 * **Barrel roll** - press A, then one of the buttons starting with X to roll that direction.
 * **Boost** - press A, then one of the buttons starting with B to boost that direction.
 * **Undoing move actions** - press Q on the dial.
 * **Assigning stress** - press S on the dial or draw a stress token from middle of the table and drop it next to your ship.  

Once you're done with the actions, press Delete on the dial and proceed to another ship. For more on actions, see [[Performing actions]] page.

**NOTE:** This is all free-form. You can do (use the dial to do) actions before moving, skip them completely, whetever you need. The A button on dial expands and collapses additional shorthands if what you want is not yet visible.

### 3. Combat phase
When activating ship in combat, simply perform the 'r' command on it to bring up range ruler, measure range and proceed with attacking ([pic](http://imgur.com/V70WiZT)). That part is not automated at all - you simply communicate, draw dice, roll em, signal your opponent what you do and so on. 

Your damage decks are shuffled automatically when the table is loaded. If you want a replacement deck, you can always draw a new one from the damage deck bag on the middle. Newly drawn decks are shuffled too. Manual shuffle is done by clicking R on the deck.

### 4. End phase
No automation here (yet). Manually scoop up tokens to remove them from play.

## V. General game tips
This concludes the guide! You should now have a hang of how X-Wing play elements translate to TTS. Toy with your single-player game a bit even if you didn't simulate an opponent. Make laser noises and familiarize yourself with the thing - you can't get comfortable without practice. If something common is REALLY annoying to do, there are chances that you're missing some solution - check out other pages or ask other players (basic game activities are pretty well streamlined by now, shouldn't be problematic).

The game is there to learn it, find an opponent and try a casual game!

Tips:
 * When drawing dice, hold left click over a bag and tap right click to draw multiple.
 * To rollng dice, put them on the table, select them with hold and drag and tap R (while NOT having them picked up, holding).
 * To modify dice, press a number on keyboard when mousing over it. 1-blank, 2-eye, 3-result, 8-critOnRed.
 * To view any card from any angle, hold ALT and mouse over it. You can then scroll to zoom it.
 * Undo command is 'q', redo commmand is 'z'. You can go all the way back and forth using this.
 * If your ship was unintentionaly moved, 'q' command will get it back to last saved position.
 * Set your "Physics" setting to Semi-lock in Options -> Options to have a more stable environment. [[TTS configuration and you]] page is your friend.
 * In mutiplayer games, uncheck stuff in Options -> Permissions to prevent grief unless you click on someones name and then Promote.
 * While holding an object, press right click to lower it to ground level. Useful for e.g. pushing up templates to ships precisely. [[Manual movement tips]] for more on it.
