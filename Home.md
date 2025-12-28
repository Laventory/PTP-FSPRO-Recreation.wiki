This wiki is written to act as a tutorial on how to set-up and use FMOD Studio alongside implementing banks and events in-game.   Even if you're well aware of how to work FMOD Studio,  I'd still recommend atleast reading though [Page #3](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks-%5BWIP%5D).

In the event you want to learn more or take a more in-depth read up on FMOD Studio,  I recommend taking a read through of the [FMOD Studio Documentation](https://www.fmod.com/docs/2.02/studio/welcome-to-fmod-studio.html).

# Getting Started

In order to use the project, you'll need the following three applications downloaded.
* [FMOD Studio (Obviously)](https://www.fmod.com/download) (Check the README or Setup 1a)
* [FMOD Bank Tools](https://github.com/Wouldubeinta/Fmod-Bank-Tools/releases/) (Check the README or Setup 1b)
* [UNDERTALE Mod Tool](https://github.com/UnderminersTeam/UndertaleModTool/releases)

# Glossary
In this wiki I'll be going over a few key things.  Each step listed here will link to its page, or use the navigation tabs on the right instead.

* [1 - Setup](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/1.-Setup)
* * [1a - Installing FMOD](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/1.-Setup#1a---installing-fmod)
* * [1b - Extracting Audio](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/1.-Setup#1b---extracting-audio)

* [2 - Editor Guide](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/2-%E2%80%90-Editor-Guide)
* * [2a - Timeline and Parameter Overview](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/2-%E2%80%90-Editor-Guide#2a---timeline-and-parameter-overview)
* * [2b - Mixer Overview](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/2-%E2%80%90-Editor-Guide#2b---mixer-overview)
* * * [2b.A - Why does level music sound like that in-game](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/2-%E2%80%90-Editor-Guide#2ba---why-does-level-music-sound-like-that-in-game)

* [3 - Creating, Building and Loading Custom Banks](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks)
* * [3a - Project Setup](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3a---project-setup)
* * [3b - Creating Events](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3b---creating-events)
* * * [3b.A - Loop Regions and Tempo Markers](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3ba---loop-regions-and-tempo-markers)
* * * [3b.B - Level Music, Referenced and Nested Events](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3bb---level-music-referenced-and-nested-events)
* * * [3b.C - Escape Music](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3bc---escape-music)
* * * [3b.D - Sound Effects](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3bd---sound-effects)
* * [3c - Building and Loading Banks](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3c---building-and-loading-the-banks)
* * [3d - The Test Run](https://github.com/Laventory/PTP-FSPRO-Recreation/wiki/3-%E2%80%90-Creating-New-Events-and-Building-&-Loading-Custom-Banks#3d---the-test-run)