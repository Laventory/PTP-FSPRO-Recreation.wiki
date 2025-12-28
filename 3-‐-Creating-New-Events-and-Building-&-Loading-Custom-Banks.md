# 3a - Project Setup

Now before we go around creating new events willy-nilly, we're going to do some basic setup for our own events.

* Firstly we're going to navigate to the Banks tab of the Event Drawer.   Once inside, we'll be right clicking and selecting "New Folder".  Name the folder after your mod, in the case of this guide we'll be calling it "EX".
<img width="303" height="256" alt="An image of the aforementioned `Banks` tab, inside is an empty folder called `EX` and three banks labelled `Master`, `Music` and `SFX`." src="https://github.com/user-attachments/assets/27cb9c21-a0ca-418a-a399-5f1407d044d1" />

* Right click again once more and click "New Bank" to create some Banks.  These are the "physical" files that FMOD uses to load and playback audio.   We're going to be creating three and naming them the same as the three outside this folder but with "EX-" appended to them.
<img width="296" height="249" alt="A picture of the EX folder in the Banks tab.  There is three banks now sitting inside called `EX-Master`, `EX-Music` and `EX-SFX`." src="https://github.com/user-attachments/assets/65868604-2379-445e-be21-183bb7415634" />

* Right click on our newly created "EX-Master" bank and click the button in the context menu called "Mark as Master Bank".  Our "Master Bank" is what does the heavy lifting of important data within the project, such as mixer data or what parameters are in the project.
<img width="302" height="242" alt="With the `EX-Master` bank being right clicked on, the context menu has appeared and the option `Mark as Master Bank` is highlighted." src="https://github.com/user-attachments/assets/30493459-c669-4104-a9a9-7cdf980262eb" />

* Now that we have our Example banks set-up, we're going to go back to the "Events" tab and create some new folders.  For the purpose of this mod I'm going to be labeling this folder "--EXAMPLE".  Inside the folder I'll be having two more sub-folders called "music" and "sfx".  This will be where we put our new events made for the mod.
> You can also skip out on having a master folder like the "--EXAMPLE" one and just call the music and sfx folders something unique like "example-music" and "example-sfx" or "exmu" and "exsfx".  Anything YOU the mod developer finds easier to work with goes, *as long as it's divorced from the original music and sfx folders*.
<img width="299" height="247" alt="Our newly created folders, `--EXAMPLE` and its sub-directories `music` and `sfx`" src="https://github.com/user-attachments/assets/f40ed90d-1464-414a-b6b9-cd39cb5d1850" />

***

# 3b - Creating Events

Now you may have already noticed a folder called "--DEFAULTS" in our event browser, this is where all the custom Event Defaults I've made have been stored.

When you create a new event, right click on your folder and choose "Event Defaults".  You'll see a selection of about 11 events here, ignore the first four.   The first four here are FMOD's built-in defaults, and will not be helpful.

Instead, choose from the seven underneath those four.   These events are curated to already be linked to the project's Mixer that we went over on the last page.

<img width="505" height="297" alt="The Event Defaults options in our context menu, a red box with the word `DON'T` is circling the top four, meanwhile a green box with the words `USE THESE INSTEAD` are circling the seven options underneath the red box." src="https://github.com/user-attachments/assets/06f3befa-f8dd-467f-b0ca-8b544c403653" />

For the sake of our tutorial, I'll be creating a total of five events, three music events and two SFX events.  We're going to begin by right clicking on our custom music folder and choosing "Music Timeline" from our Event Defaults.   This event will be custom replacement music for the main menu.

<img width="403" height="306" alt="Creating a new event using the `Music Timeline` Event Default." src="https://github.com/user-attachments/assets/345d037c-6d67-413a-b9e6-b0109ec659ce" />
<img width="1271" height="268" alt="Our newly created and unassigned `mainmenu` event." src="https://github.com/user-attachments/assets/af4be1d1-15ea-470f-8aec-45760f2da2cd" />

Before we go editing this event, you may have noticed that the event has the word `#unassigned` next to it.  This is because newly created events won't be assigned to any banks. You can fix this by right clicking on the event and choosing "Assign to Bank".  It's very important to assign your events, especially to the correct banks, otherwise you'll end up with events that don't work.   In the case of this event, we're assigning it to our "EX-Music" bank.

<img width="816" height="276" alt="image" src="https://github.com/user-attachments/assets/56bcc290-00c9-4ff1-aacb-4754bcf49b24" />

Now it's time to start importing our audio.  Click on the Assets tab, and create a new folder, I'd recommend naming it similarly to our Bank and Event folders.   You can organize them the same, because what we need to really worry about right now is dragging our audio files in.   I'm going to be working with some of the Kirby Air Ride soundtrack for our tutorial. 

***
## 3b.A - Loop Regions and Tempo Markers
<img width="1172" height="280" alt="Our mainmenu event, an audio file called Menu is sitting in it." src="https://github.com/user-attachments/assets/069f65b1-23eb-45d9-9b9e-dd8794f0e461" />

Looks rather barren at the moment right?  Plus the bleedin' thing doesn't even loop!  We're going to fix this by introducing a loop region.

Right click on the "Logic Tracks" section above our audio file and select "Add Loop Region".  We're going to stretch it out to cover the audio track.

https://github.com/user-attachments/assets/d41ed531-8b6d-404e-955b-1c0d3205e658

It's looping now, but our loop choice is rather sloppy at the moment.  How shall we go about figuring out the best loop point?

This is where I introduce the Tempo Marker.  A tempo marker is used for setting the current BPM and time signature, this sounds rather advanced but it can really just be more tedious than anything.   When using tempo markers correctly, you'll be able to snap your loop regions to the bars and beat.

Right click on the Logic Tracks and make sure your loop point is out of the way, from the context menu, click "Add Tempo Marker".

In the case of our custom song, the Menu music from Kirby Air Ride, we're going to have to displace our tempo marker off by a small bit to account for when the beat actually starts.

<img width="1029" height="354" alt="image" src="https://github.com/user-attachments/assets/467a48d9-04ea-4aa9-a576-c822d3d50e8e" />

Now that we have our tempo marker in the right spot, it's time to figure out the BPM.   This can be kind of tricky sometimes but my best advice is to use a BPM Tap tool, I recommend using [this web based one from All8](https://www.all8.com/tools/bpm.htm).  All you have to do is tap along to the beat of the song to figure out the BPM.   In our case the BPM for this song is 150 in 4/4.

Double clicking on a tempo marker allows you to edit the BPM and Time Signature.  You must always declare a time signature.

<img width="118" height="224" alt="image" src="https://github.com/user-attachments/assets/9d8ebfbf-0584-4e97-8136-046d7395f781" />

Now that we have a tempo marker set, on our timer display, click on "BEATS" if it's set to "TIME".  This will show us the bars on the timeline instead of relying on timestamps.

https://github.com/user-attachments/assets/96c9f29b-460e-4313-881e-b14633690313

As you can see and hear, our BPM is timed with the drumbeat in the song.

Now that we've got our tempo marker set up, we can finally set our loop region to correctly be on beat with the song, this way it'll sound as natural as possible.  In our case, our loop region is at beat 5 and ends at beat 29.

https://github.com/user-attachments/assets/dd5fe9f9-b87c-480b-9b2d-308783bcccf6

With this, our music is now presentable.   Now I should mention, all this hubbub with tempo markers and being on beat is somewhat optional;  You can always just eyeball loop points for your songs.   I personally recommend doing all this though, as it'll make for a better listening experience.

To implement this song in-game, we shall open up the data.win and edit the `obj_music` create code, specifically changing the path string that refers to the original mainmenu event to instead refer to our custom one.

If you right click on an event in the event browser, the context menu has an option called "Copy Path to Clipboard".  This is self-explanatory, giving us the following string: `event:/--EXAMPLE/music/mainmenu`.

<img width="739" height="25" alt="image" src="https://github.com/user-attachments/assets/38f2b66a-72eb-4481-9107-2c9f246460bc" />

***
## 3b.B - Level Music, Referenced and Nested Events.

Alright then, this time we're now going to make some custom level music.   For this example I'm going to be creating an event using the "Music Level Timeline" Event Default.

You may be wondering, "Why do we have a separate default for level music?".   As I went over in the [Mixer Overview](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/2-%E2%80%90-Editor-Guide#2b---mixer-overview), level music is stored in a separate group bus in this project, this group allows level music to get affected by the Pizzamart's muffle effect.

Now we're going to get a little funky with it, I think.  I'm going to be making the Bloodsauce Dungeon music switch to a new song once you leave the shadowed rooms (dungeon_7 onwards).

To start, we're going to open up the `music` event directory that comes with the banks, not our custom one.  Once in here we're going to open up the levels folder and find the event `dungeon`.

<img width="281" height="154" alt="image" src="https://github.com/user-attachments/assets/decdddc7-0b78-4539-8b1e-779d23aa786e" />

With our custom level event open, click and drag the `dungeon` event into the timeline.  You should see it appear as a big yellow instrument.

<img width="1091" height="537" alt="image" src="https://github.com/user-attachments/assets/597286b3-afe2-4557-af6a-b17af5d7c995" />

As you can see in the image, the `dungeon` event is now labelled as `#referenced`.  This means the event is being referenced by another event (obviously).   You can reference events from other banks as long as the GUIDs match up, which is what we're doing with the dungeon event here.

From here, we're going to give the dungeon event a loop region and a magnet region.

<img width="783" height="251" alt="image" src="https://github.com/user-attachments/assets/47bf6dfc-6f77-4b8c-8742-0304c135e24f" />

Now that we have that done, we're going to right click on the audio track and select "Add Event Instrument".

<img width="1012" height="192" alt="image" src="https://github.com/user-attachments/assets/24427816-4ba8-4502-ab18-37c6a1a5912a" />

What this has done is created a brand new nested event.  A nested event is like a referenced event but it's instead stored within the already existing event itself.  You can rename nested events but I shall elect not to for the sake of the tutorial.

Double clicking on a referenced or nested event will bring you inside of them, so we're going to do this and setup some custom music inside.

<img width="1005" height="299" alt="image" src="https://github.com/user-attachments/assets/e725a2bc-b02a-4344-a988-c0950cdc48a2" />

Now that we have our custom music inside, let's return back to the main event and give it the same treatment as the `dungeon` event.

We're going to have to give the magnet regions some "state" parameter conditions in order for them to not be constantly switching.

<img width="583" height="220" alt="image" src="https://github.com/user-attachments/assets/a6e6ea34-22d9-4627-8584-5489ea370a3d" />

Now if we run the state parameter, our song will be able to switch.

https://github.com/user-attachments/assets/544c4a77-81ce-40c4-8f75-0d9b775c5543

A little abrupt at the moment...  We can fix this by giving the magnet regions Transition Timelines.  You can give *any* region or transition markers a transition timeline by double clicking on them, or right clicking them and then choosing "Add Transition Timeline".

<img width="332" height="215" alt="image" src="https://github.com/user-attachments/assets/33176184-082c-427a-87f2-74f4267bd358" />

The length a transition timeline is generated with is dependant on how zoomed in you are on the timeline, but you can manually change the length by either right clicking the region and setting its length, or by manually dragging the top of the timeline closer to the beginning.

From here you can drag the outlined "tabs" of the audio track to create a timeline transition.

<img width="209" height="260" alt="image" src="https://github.com/user-attachments/assets/b4f472d5-953f-4b0e-a572-4a6a711f7b9a" />

<img width="456" height="261" alt="image" src="https://github.com/user-attachments/assets/a1cb0daa-12b6-4330-ab5c-6c8c6a7bce9c" />

You can also adjust the way that it'll cross-fade by dragging the small white points on the curves within the "Source" and "Destination" tracks.

This is what I've ended up with.

https://github.com/user-attachments/assets/ea5564dd-92b1-4a81-b966-3d148ffd7d0c

A small unfortunate thing with referenced events is that they'll always restart from the beginning like as if the event got reset when you transition to them again, but it's not too heavy a sacrifice for most usages of referenced events.

Now then:  all that's left is the matter of making it play in-game.

Having now opened the data.win in UNDERTALE Mod Tool, we're going to navigate our way to the obj_music create code.  In here we can see how every level has its music set up.  In the case of Bloodsauce Dungeon, you can see that there is no room state function declared.

<img width="877" height="314" alt="image" src="https://github.com/user-attachments/assets/3e9d1b45-7b4c-42bd-ac13-bf294de7ddc7" />

Thankfully, we can just cross-reference what the other levels in here are doing.

basically what we're doing here is appending a function that checks the room and sets a variable depending on the room you're in.

In our case we're setting the local `s` variable to 0 if you're in `dungeon_1` or `dungeon_6`, and setting it to 1 upon entering `dungeon_7`. This will allow our music to work as intended.

In the end, this is what our newly added code looks like.

<img width="857" height="284" alt="image" src="https://github.com/user-attachments/assets/9eb64860-b90f-4978-80c0-3a381058f2c9" />

***
## 3b.C - Escape Music

It's mostly the same principles as before but with some extra steps taken.

Escape music in this mod uses two local parameters, "state", which controls whether you're in the escape or Lap 2, and "escapestate", which does nothing more than set the music to the pinch section when the escape timer hits 1:01 remaining (I'm pretty sure it's meant to actually get set at 1:00 but they biffed it).

For example, this is what It's Pizza Time! looks like in the original events.

<img width="947" height="308" alt="image" src="https://github.com/user-attachments/assets/b861c32d-c423-4fc0-a394-6d7e4040af3d" />

As you can see, It's Pizza Time! is a rather complex song:  it contains several tempo changes and a pinch section at the end.  The song loops on beats 32 and 116.

When the "escapestate" parameter is set to 1 (Pinch) and the "state" parameter is still 0, the first magnet region activates.

Unlike normal Pizza Tower where the main escape song stops completely when you run out of time, '19 Plus instead loops the clock ticking at the end until you either leave the stage (through either getting caught by the cracked out mess of pixels or by making it to the exit gate) or enter Lap 2.

When you enter Lap 2, the "state" parameter gets set to 1, this activates our second magnet region and brings us to The Death That I Deservioli, I don't think this song is meant to loop but due to how magnet regions work it loops regardless.  

To create a custom escape theme, we're going to once more create a new event with the "Music Timeline" default.  The escape music is technically not counted as level music and is thusly not affected by the Pizzamart muffle.

I have personally chosen out three different songs for this, one for the main section, one for the pinch and a final one for Lap 2.  Here's how we're looking so far:

<img width="1057" height="296" alt="image" src="https://github.com/user-attachments/assets/97fb9160-98b1-4b97-bbdf-5709da9b87c3" />

Now, I'm going to set up my event a bit differently rather then using two magnet regions.  Instead, I'm going to make use of a transition region for the pinch music.  This'll make it easier on me when setting up as I won't have to apply more than one parameter to the transition region, only needing to check for "escapestate" being 1 instead of both that and "state" being 0.

<img width="702" height="244" alt="image" src="https://github.com/user-attachments/assets/73b4964a-4aa9-4685-9bae-c66468a2916c" />

As you can see here, we're using a destination marker, so we still getting the beginning part of the Pinch section's music, instead of targeting the loop region only.

We're going to keep the Lap 2 magnet region as it's not really too bothersome.  Although, make sure that if you're giving the Lap 2 music a loop point like I have, ensure that the magnet region doesn't overwrite your loop region. 

https://github.com/user-attachments/assets/a2f3769c-76ca-41ee-83ca-ac80c4833f08

The higher up a region in the Logic Track is, the more priority you're giving it.  So as a result, if your magnet region ends at the same point as your loop region, it'll overwrite your loop and restart the magnet region.  You can combat this by giving the loop region higher priority, or by extending when the magnet region ends.

https://github.com/user-attachments/assets/a0908617-ad6f-4332-bc3a-dd80030f5baf

Just like the previous songs, implementing this is as simple as replacing the string referring to the original track with ours.

<img width="647" height="32" alt="image" src="https://github.com/user-attachments/assets/c625cb4f-d7dc-4f2f-a642-b58d36c004c1" />

***
## 3b.D - Sound Effects

Alright, let's spice it up a little bit.  We're going to create two new sound effects, one 2D and one 3D.

What's the difference?  A 2D sound effect will have its volume stay the same regardless of where it's spawned from.  A 3D sound effect, on the other hand, abides by positional audio:  3D sound effects will be made quieter the further away the source of the sound goes from the center of the camera.  They're also panned from the direction the sound was made, to give the impression of a 3D space.

We're going to use a 2D SFX Action default and a 3D SFX Timeline default.  Unlike our previous events, we're going to be assigning these to the EX-SFX bank, to keep things tidy.

First we'll cover our 2D SFX Action.   We're naming this event "pillarimpact".

<img width="296" height="70" alt="image" src="https://github.com/user-attachments/assets/0a16ecc8-d86f-412e-a3e2-4e88a592d285" />


In '19 Plus, not every sound made the cut for the FMOD Project.  This includes the sound that plays when you break Pillar John to initiate Pizza Time in the original game.  So we're going to be re-implementing the sound effect.

<img width="865" height="619" alt="image" src="https://github.com/user-attachments/assets/116a4f8a-8d84-46cc-896d-55c2cbef6f87" />

This is about all it takes really, putting your singular sound effect on a sheet should be just fine.

We're gonna fancy it up a little bit though.  On the bottom dock where it says "Master Track", you can right click to apply fader effects.  These range from pitch shifting to reverb to EQ.

We're going to apply a delay and a good ol' meaty reverb to it.

<img width="665" height="129" alt="image" src="https://github.com/user-attachments/assets/94ab3a7d-8488-40cd-bfba-ee3f6fdc97c8" />

It's getting rather loud now though, right?  You can tell with the "Out" monitor.  It's peaking above the amber shades and going straight into the reds.  This won't do us any good as in-game it'll end up deafening us.

We're going to have to bring the fader down quite a bit.  A good -8 db will work.  This is what we got.

https://github.com/user-attachments/assets/972c1840-61ca-452f-97e1-3073f17a4749

In order to make this sound effect play in-game, we're going to have to do a little tinkering.

Open the data.win again and navigate to the `obj_pillarjohn` Destroy code.

<img width="1128" height="88" alt="image" src="https://github.com/user-attachments/assets/c7fd94ca-bd86-43d0-8f46-913cff32400a" />

As you can see, the already existing code plays the "punched" sound effect.  We're going to add a new line here and use the `event_play_oneshot()` function.

<img width="1141" height="78" alt="image" src="https://github.com/user-attachments/assets/bdd13ab9-f2b4-46ae-89f7-9682d8604167" />

Wonderful!  Now let's move onto our 3D sound effect.

We're going to be putting together a rather silly sounding Mach Run sound.

We shall create a new event using the "3D SFX Timeline" default, name it `machrun` and then assign it into the EX-SFX Bank.

<img width="720" height="515" alt="image" src="https://github.com/user-attachments/assets/32cc0ebd-d822-42ae-aaf9-401f674f24b9" />

Unlike our 2D SFX event, 3D events contain an effect called the Spatializer, this is what enables the effect to be directionally panned and faded.  If we apply any new effects, we're going to make sure they get moved to the left of the Spatializer.

Within this event, we'll be making use of a lot of magnet regions, five in total, all using the "state" parameter.  Peppino's Mach Run sounds range from 0-4, each number corresponding with the Mach animation.

https://github.com/user-attachments/assets/1339f134-d4c1-4147-adf8-ec4f01fdb945

Isn't it beautiful.

We're now going to return to our data.win, this time we're searching for the `obj_player` create code.  This is where almost all of the player related sounds are established, which includes our desired Mach sound effect.   We're going to be editing line 198 here to refer to our new sound effect.

<img width="713" height="69" alt="image" src="https://github.com/user-attachments/assets/75904b47-9b79-4359-8465-bda3396fd6c1" />

***
# 3c - Building and Loading the Banks

We are finally out of the gutter that is making new events for the tutorial.  We can now finally do a check up and ensure everything is in place to build our banks!

Firstly, we're going to go into the Banks tab in the Explorer dock on our left.  You'll notice that the Banks have the dropdown arrow next to them.  Open them up to check inside and make sure that all our custom banks are properly assigned.

<img width="301" height="362" alt="image" src="https://github.com/user-attachments/assets/fa818ba8-8e8d-40ef-b32e-550b9d11aa9a" />

As you can see, we have all our custom events we've made throughout this page properly assigned.  You can also use the search bar above to search up folders:  this is a good way to make sure you haven't accidentally assigned anything to the original non-mod banks.

Now, before we build our banks, we're going to check our Preferences under "Edit" on the top hotbar.

<img width="307" height="465" alt="image" src="https://github.com/user-attachments/assets/4afb5da9-0a76-403b-8a88-1f723eded9e5" />

Ensure that the "Build" tab inside our Preferences looks like this.  The main thing to highlight is "Build banks to folders mirroring the banks browser hierarchy".

<img width="745" height="596" alt="image" src="https://github.com/user-attachments/assets/4cd1ed40-f517-4182-88ce-2c90aff91489" />

Now that we have all of this checked, we can now build our banks.   We can build our banks by either pressing F7, or highlighting the banks you want to build and using the right click context menu to build them.

<img width="389" height="329" alt="image" src="https://github.com/user-attachments/assets/b7bc6210-a87a-41b0-b9b8-a8016cc3d024" />

Right click the banks we just built once more, and this time select "Open in Explorer".

<img width="301" height="57" alt="image" src="https://github.com/user-attachments/assets/b2b1c4e9-4028-46a1-9206-6b2bfb5167d6" />

We should now be able to see our `Build\Desktop` folder inside the Repository.  You'll see the four main banks and a folder (which in our case is called EX).

<img width="466" height="237" alt="image" src="https://github.com/user-attachments/assets/f72617dc-86d5-43a1-94c8-8a02e8fd16e9" />

Copy the EX Folder and bring it over to your '19 Plus installation's Audio folder.

<img width="497" height="257" alt="image" src="https://github.com/user-attachments/assets/0762185e-332a-48db-9cc2-b2581181aa0f" />

We are now going to return to our data.win.  Inside here, we're going to go to the `obj_fmod` create code.  In here we'll see an array called "banks".

<img width="1149" height="67" alt="image" src="https://github.com/user-attachments/assets/cf9ddac3-438b-425e-92bc-59fb6195afb0" />

I'm going to write out an unfurled Array for easy access here.
```
var banks = 
[   
    "Data/Audio/Master.strings.bank", 
    "Data/Audio/Master.bank", 
    "Data/Audio/Music.bank", 
    "Data/Audio/SFX.bank"
];
```
Now, I'm going to point out the `var i = array_length(banks) - 1;` statement.

The `- 1` here is causing these banks to get loaded in reverse, which means that unlike how you'd load your banks in normal Pizza Tower, we're going to have to list our modded banks at the top of this list instead of at the bottom.

That means that adding our modded banks to the array is going to look like this

<img width="466" height="225" alt="image" src="https://github.com/user-attachments/assets/92120af2-5d68-4451-9fd3-a9cc77f544f6" />

With this, there is but one more thing left to adjust here.  We're going to re-enable Live Update.

<img width="495" height="150" alt="image" src="https://github.com/user-attachments/assets/d15d36b6-c664-4ae3-b440-4d8101ab7cc3" />

At the top of the obj_fmod create code, is two flags being defined as `UnknownEnum.Value_0`.
These dictate what extra bells and whistles are enabled with FMOD when the game is running.  Thankfully, we won't have to add much, and all we have to do is edit the enum at the bottom of the code.

<img width="236" height="130" alt="image" src="https://github.com/user-attachments/assets/ba623bfe-cb6e-4e0b-ae32-f1a84c8877eb" />

Simply add a comma and `Value_1` after it, and then return to the top and change both flags to be `UnknownEnum.Value_1`.

With this, we can now edit sound effects in real time.

***
# 3d - The Test Run.

It's time to finally open the game and see if our custom audio is working.

If you're still hanging around in UNDERTALE Mod Tool with the data.win open, you can press F5 to do a test run of the current modded data.win, although this *will* require you to rename the game's executable file to `Pizza-Tower-Plus-Mod.exe`.

Our sign for if the original banks are properly loaded is the disclaimer and SRB2 "Pure Fat" opening having sound, our sign for our mod will be the new title music and mach sfx.

https://github.com/user-attachments/assets/550754ca-2bfa-44a5-83d3-cfd8c92f342c

We've done it, our music and sounds are working...  But they're rather loud (at least in comparison to the base game sound effects), right?  This is where having Live Update enabled comes in handy.  In FMOD Studio, while the game is still running, press F5 or click on the button at the bottom right of your window that proclaims "Live Update Off".

> Small warning, enabling Live Update while running both the modded and base game banks can have some unintended side effects (such as some sounds stopping playback), so it's recommended to also run the banks that get built outside of the EX folder alongside it for testing purposes.  Just make sure to not package those in with your mod.

https://github.com/user-attachments/assets/8ee32eae-2d6f-4b09-b29e-d10eafa496b7

As you can see in my clip, Live Update is a very useful tool for mixing.  A restart is only required if you need to change out banks or create new events.

Our final clip and showcase is below,  click on the image to load the video in Youtube!
[<img width="787" height="415" alt="image" src="https://github.com/user-attachments/assets/6e0e5d3f-f3bb-422d-a118-3090fce59135" />](https://youtu.be/2WAkE3ZN42M)