This issues are known and can't be readily fixed. If you want issues from "TTS issues" section fixed faster, post about it at [Berserk forums](http://www.berserk-games.com/forums/). If you want stuff from "Table issues" done, you'd probably have to contribute since I have no idea how to get it done properly and swiftly yet (without tons of duct tape and weeks spent on it).

If there's a way to mitigate an issue, it will be listed here too.

## I. TTS issues
 * ~~**On Mac/Linux** - **some things aren't loading**, throwing an error like "*WWW Error: error: 14077438:ssl routines:SSL23_GET_SERVER_HELLO:tlsv1 alert internal error*" or similiar, they fall through the table or stay as a colored dot (or both).~~
   * ~~This is beacuse of Unity stock WWW class bug. This **should not happen** on this table unless you/someone brought stuff from outside (chest, saved objects). If that happens to someone ships/cards/whatever, use the elements avaialable on the table instead, they will work ([[Feedback]] if they don't).~~ 
   * (fixed in TTS v9.0)

 * ~~**On Mac/Linux - tablets aren't working!**~~
   * ~~No idea why, see [Berserk forums](http://www.berserk-games.com/forums/) bug reports. Two tablets can appear on the table, one linking to this wiki and another to [this official X-Wing video tutorial](https://www.youtube.com/watch?v=PuhwSma960Y). Just watch it in regular browser I guess.~~
   * (fixed in TTS v9.0)

 * **Calculator isn't working!**
   * Knil (dev) had to break it to keep vital functions working (Unity RPC limit), [details here](http://www.berserk-games.com/forums/showthread.php?2958-Game-crash-on-(presumably)-removing-a-button-v8-specific)

 * **I can see buttons on things that shouldn't have any** or a **button didn't disappear** when it should have.
   * This is a weird visual bug going on forever. Host never has these issue so probably network sync going wrong. Re-joining the table fixes it 99% of the time. Usually you'll be fine just ignoring these though. If the host can see them too, send [[Feedback]].

 * ~~**I can see weird very small floating things**, can't be interacted with, they maybe look like dial stacks?~~
   * ~~Another visual bug going on with infinite bags. Their "inside preview" feature is completely broken with bags we use for dials. Harmless and pretty much zero impact on comfort though. Rejoin can change their position if you REALLY hate them.~~
   * (fixed in TTS v9.2)

 * ~~**My loading is stuck!**~~
   * ~~Leave, re-join. If it happens often, may be connection issues. If it happens to others too, send [[Feedback]].~~
   * (seems fixed somewhere along the way, rejoin if neccesary)

## II. Table (this mod) issues

 * ~~**Some movement templates seem weird**, not symmetrical when flipped and placed on same one.~~
   * ~~They are indeed slightly crooked in the case of speed 3 banks and turns templates. I wouldn't reccomend using them to move, that's what automated movement commands are for (their movement is based on [this article data](https://teamcovenant.com/general/the-road-to-4-6-0-and-better-firing-arcs)). Straight and all low-speed templates are OK (so bombs, rolls etc are safe). I'm working on new templates models/textures but it's low priority.~~
   * Fixed in v1.1

 * ~~**I made a move using a command and it looks different from what a template would designate!**~~
   * Issue above this one.

 * **When I have two ships touching parallel sides and perform identical straight/turn manuever, they bump each other.**
   * Collision calculation is not micrometer-perfect, just do as the rules instruct, adjust ships position manually if needed, treat as not touching. 

 * **Range ruler on the auxiliary arc of Firespray-31 models seems wrong, inset.**
   * It's actually their texture that was screwed up a little, arc lines are not pointing to the corner of cardboard base part. Range ruler is correct in this case. Compare their aux arc with VCX-100 (Ghost) models speacial arc lines for example.

 * **Some ships are flat, wtf?**
   * ~~We're lacking 3D models and/or people able to do 3D modelling and texturing. That's the best we could do and well, it's totally playable. See [[How to contribute]] if you'd like less flat ships.~~
   * (not applicable at the moment thanks to content creators from [[Credits]])

 * **This thing that recently came out or was previewed is not in.**
   * Content needs to be ported which takes people effort and time. Wait or help us - [[How to contribute]].