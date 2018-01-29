## Inconsistencies
There are a couple of things that are inconsistent or cause inconsistency in the game. The most notable one is the shoot-em-up section at the start and the end. How it acts will vary slightly each time you run a TAS, and it seems to also be tied to the size of game window. I'm not sure why this is, but if you are TASing this section you might want to consistently stay in full-screen, maximized or un-maximized, as changing between them can cause your TAS to act unexpectedly.

You can minimize the amount of of randomness in the opening section by keeping the movement simple, but if you aim to finish it as quickly as possible, then you of course have to have complex movement. The only tip I have is to run through the opening section a couple of times to get a sense of which crash frame occurs most often. Then you can create the rest of the TAS with the assumption that you crash on that frame. You then obviously need to re-run the TAS until you crash on that frame whenever you want to run anything coming after it.

One more thing that can cause inconsistency is pausing. I'm not sure why, but it seems that pausing often will cause the TAS to become desynced. So avoid pausing at all cost.
## Skipping the shmup
Seeing as the shmup is inconsistent you might want to skip it, at least while you're still building your TAS. This can sort of be done. In short you need to find the earliest crash frame, and create a template save file based on that (the game will automatically save after the cutscene). Now you can set the TAS to start moving to the right on the frame right after the earliest crash frame. This means you can run the TAS from the save file you created earlier, and the TAS will still work from the very start (assuming you crash on frame after the earliest crash frame). This does technically loose you a frame overall, but it might be worth it to not have to re-run the opening every time you crash on the wrong frame.
## Tools to make the process much easier
So if you're doing this using no other external tools you are going to have a bad time. You'll be essentially guessing which frames you need to do actions on, and you'll have to re-run the whole thing to check if you got it right. What I suggest instead is to record your TAS at 60fps (using OBS or some other screen recorder) and then use a program like VLC or Kinovea to go through the recording frame by frame. This will give you a much better overview of what is going on, where improvements can be made, and when and what actions need to be taken next.
## Some numbers that could be useful
Just so you don't have to figure it out on your own.
* **Full jump** - for a full jump you need to hold the jump button for about 24 frames
* **Boosted jump** - for a boosted jump (assuming you are just slightly over a tile away from the wall) you need to shoot the teleshot at most 14 frames after you started your jump. Any later and you will not be boosted
* **Yuri's speed** - Yuri takes about 12-13 frames to travel the distance of a tile (slightly longer if you start by standing still)
* **Teleshot speed** - the teleshot takes about 4 frames to travel the distance of a tile
* **Teleshot reload** - if you shoot a teleshot the next time you can shoot a teleshot or a gauss shot is the frame you shot at plus 16
* **Gauss (no upgrade)** - same as above, but it's plus 35
* **Gauss (upgraded)** - same as above, but it's plus 12
* **Jump exception** - you can jump up to 7 frames after being teleported, or walking of a ledge (assuming you where standing on the ground before doing so)