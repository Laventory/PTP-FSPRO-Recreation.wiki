# 2a - Timeline and Parameter Overview
<img width="960" height="540" alt="The Event Editor screen for FMOD Studio, displaying the PTP-Recreation project." src="https://github.com/user-attachments/assets/09af05c8-3de1-46a2-b626-15591a15a008" />

This right here?  This is the beautiful FMOD Studio Event Editor interface.  You better get used to it, as this is the screen we'll be looking at for a while.

The dock on the left is our Event Browser.  To explain it in short,  events are the actual audio timelines in which FMOD plays back in-game.  In our ideal world, we'll be making brand new folders and events to co-exist with the already existing base game ones in the "music" and "sfx" folders.

Clicking at the small tabs at the top of the Event Browser dock allows us to see the Banks and Assets (our audio files).

For demonstration purposes, we'll be looking at the `mainmenu` event that's stored inside the `music` event folder.

<img width="803" height="226" alt="FMOD Studio, now opened up on the mainmenu music event, showcasing the audio file, loop region and tempo marker inside." src="https://github.com/user-attachments/assets/f3366d07-e618-4715-b653-cac4290d20d2" />

This event is rather simple, the only things inside is an audio file (mu_title), a loop region (the big blue bar above the audio file), and the tempo marker (the small blue tab above the loop region that reads "100 4/4").  

This should be self-explanatory but for posterity's sake, the blue loop region is what determines when a song will loop.  When the audio cursor reaches the end of our loop point, it'll snap back to the beginning of the loop region.

For something a little bit more complex we will now go look inside the `ruin` event that's stored inside of `music/levels/world1`.

<img width="792" height="208" alt="FMOD Studio, this time looking inside of Ancient Cheese's music event." src="https://github.com/user-attachments/assets/4bf84dbb-395a-4f88-8965-f4be081c5013" />

This is a bit more complex, we now have two songs queued up, alongside a loop region, a magnet region, and a tempo marker each.  There is now also a Parameter next to our time display called "state".  It is set to "0.00" at the moment.

Parameters in FMOD are practically like the connective tissue between FMOD Studio and the game's code, the "state" parameter here for example is checked in several places, but most notably for changing what sound is playing.  In the case of Ancient Cheese's and several other music events, it's what dictates what music should play.

Watch what happens when we change the state from 0.00 to 1.00.

https://github.com/user-attachments/assets/56688ead-46be-44ca-a6d2-711d0b4cfeb9

We have now switched from playing "Theatrical Shenanigans" to playing "Put on a Show!".   This transition is controlled by the large red magnet regions above the loop points.  Clicking on a magnet region reveals a "Conditions" tab at the bottom where the audio fader previously was.

<img width="607" height="232" alt="The Conditions tab in FMOD Studio." src="https://github.com/user-attachments/assets/5b7e8681-61ae-48fa-baa5-f510ead31a7a" />

These options control when a magnet region should activate and how they should behave.  
* The "Mode" switches a region from either being a loop region, a magnet region or a destination region.  
* "Offset" controls if it should begin either at the beginning of the audio or relative to the previous audio's position. 
* "Probability" and "Chance" affect the chance of our selected region working, this is best used on audio files, loop points and transition markers instead of magnet regions.

* The "state" check in the middle of this window ensures that the magnet region for "Put on a Show!" will always activate when the state parameter is set to `1` by the game.  Selecting the "Inverted" button would cause it to switch to the magnet region when it's anything *but* our selected range (in this case anything not "1.00").

* The "AND" / "OR" buttons affect what conditions are met, "AND" means it has to meet *all* the conditions set in the options to activate.  "OR" means it only has to meet *ONE* of the conditions to activate.

* Quantization only works if your event has its Tempo Markers properly set.  It will affect if our transition should activate when on beat with the song, either through a set amount of bars or notes.


Now at this point you're probably wondering what the code that handles the state switching looks like, right?

<img width="878" height="275" alt="A screenshot of line 40 to 57 within the obj_music create code, viewed from UNDERTALE Mod Tool." src="https://github.com/user-attachments/assets/ef9f42d0-0e70-4434-b4e8-6f6b4a69fb11" />

It's that last line in the screenshot above.  Well it's actually the whole screenshot but the tl;dr is the last line.
This command, `fmod_studio_event_instance_set_parameter_by_name()` takes the following parameters:

`(The event you're changing the parameter in, "parameter name", state number, override seek speed?)`.   The reason why it uses `fmod_studio_event_instance_set_parameter_by_name()` instead of `fmod_studio_system_set_parameter_by_name()`, is because the "state" parameter used here is "Local" instead of "Global".

A Global parameter, something like the `highcombo` or `character` parameter, will affect every event playing with the parameter included at once, while Local parameters can be set individually,  for example:

The music code can have the current event set the "state" parameter to `2`, like in Pizzascape when you reach the Library section of the level.  Meanwhile, sound effects such as the Mach Run or the Ball tumbling sounds can have their "state" parameters set to 3 or 1 at the same time.   A global parameter like "highcombo" or "character" can only be set to one value at a time.

For an example of a global parameter, we're going to look at an event that uses the "highcombo" check, `world1/entry` specifically.

<img width="1406" height="418" alt="image" src="https://github.com/user-attachments/assets/a2237127-6aef-47f8-b6b2-cb1320cb9733" />

You can see that here, unlike the magnet regions used in something like Ancient Cheese's event, Archaic Entry instead has these two green striped regions and empty white regions underneath them.   These are called transition regions.  They work similarly to magnet regions, but instead of always magnetizing to where the magnet region starts and ends when their conditions are met, transition regions will activate only when you get to them, which allows Archaic Entry to change which section of the song it plays when you get a high combo.

There's also a similar marker at the end of the "High Combo" section, called a transition marker.  It works the same, but only transitions to a single point.

Transition regions can be set to point towards multiple things.  Loop regions, magnet regions, destination markers, and in this event's main case, destination regions.   You can create all of these by right clicking, but you can also turn loop and magnet regions into destination regions by setting their mode to "None".

<img width="634" height="716" alt="image" src="https://github.com/user-attachments/assets/d11e4070-d854-4f67-b16e-3ef9ee6f4c95" />

Finally, before we move on to the Mixer, here is a demonstration of the highcombo parameter in action.

https://github.com/user-attachments/assets/cb9ef4ca-dea0-40bb-bbb6-0fb566e79b9a

***

# 2b - Mixer Overview
<img width="960" height="540" alt="The Mixer window of FMOD Studio." src="https://github.com/user-attachments/assets/84cdc635-f128-4694-9f93-0ee63738456c" />


This horrifying looking bastard is the mixer,  it scares me sometimes, but it's pretty simple to understand.

Firstly, where our event browser was once standing is now our Routing tab.  Routing in this case is how the events in the event editor are parsed through the mixer.  We have a few groups I will now have to explain.
* `Master Bus` -- This is the Master, every group below is ran through this.   any group that is inside a group will also apply the containing group's effects.

* * `/Music`  --  The main catch-all group for any music events, the only song this group contains by itself is `music/pause`.  Controlled by the "musicvol" parameter.

* * * `/Pausable`  --  Controlled by the parameters "dynamicmuvol" and "pizzafaceattuation"

* * * * `/(Inverse)JohnFade`  --  These groups contain the main non-level songs (JohnFade) and the Pillar John ambience (InverseJohnFade).  The audio of these two groups is controlled by the "pillarfade" parameter, fading Meatophobia in and out depending on if Pillar John is on screen.  The "pillarfade" parameter has a seek speed, which means that when it's set to 0 or 1, instead of setting immediately, it'll slowly raise from one number to the other.

* * * * * `/stuff that can be pitch shifted`  --  This contains all the level music events, this group is ironically not used for pitch shifting, but instead controls the muffle effect heard when entering PizzaMarts thanks to the parameter "inmart".

* * `/SFX`  --  The main catch-all group for any sound events, the only sounds in this group by themselves are the pause menu sound effects.  Controlled by the "sfxvol" parameter.

* * * `/Pausable`  --  Once more containing two more groups, but also includes the singular sound of Pizzaface's laugh.

* * * * `/(Inverse)PizzafaceFade`  --  Just like the JohnFade groups, this one contains all the normal sound effects (PizzafaceFade) and Pizzaface's moving sounds (InversePizzafaceFace).   Controlled by the "pizzafaceattuation" parameter, this parameter will apply a slight muffle effect on the sound effects and lower the volume of the `Music` group.

Ideally you should not have to touch anything relating to the mixing itself, outside of routing new events made without using the Event Defaults I've already setup in the `--DEFAULTS` folder.

### 2b.A - Why does level music sound like that in-game?

Within the `stuff that can be pitch shifted` mixer bus, the `3-EQ` that controls the muffling effect when inside of a PizzaMart is incorrectly set to a constant -7db on its Mid ranges.

<img width="923" height="174" alt="image" src="https://github.com/user-attachments/assets/3d44b4b8-4ae4-47a6-af8e-4726ca387631" />

You can fix this by right clicking the beginning point of the curve and using the edit function to set it to 0db instead of -7db,  I've already given it a proper curve so you won't need to mess with that outside of lifting the initial value.

<img width="230" height="207" alt="image" src="https://github.com/user-attachments/assets/f83338d0-ab0a-4f3d-9d9c-877d4ac49e57" />
<br><br>
<img width="222" height="166" alt="image" src="https://github.com/user-attachments/assets/8e97d006-1ae1-4fcd-814f-868ee77274df" />
<br><br>
<img width="379" height="199" alt="image" src="https://github.com/user-attachments/assets/bef25e75-a9ae-40f3-af8d-92db46d29883" />
