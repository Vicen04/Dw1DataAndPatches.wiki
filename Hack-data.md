# Introduction

This page will provide explanations about the hack as well as some offsets that anyone can easily change using a Hex editor to modify the hack itself.
It will be divided in two sections:

* Add an extra playable digimon
* Evolution and other miscellaneous changes


# Add an extra digimon

This is a change that allowed me to add an extra partner digimon, this is not done by adding new data, but rather by using the unused leftover data from WereGarurumon.

It uses the model from a digimon that appears in game but is not able to become a partner. This hack specifically uses Machinedramon, but it can be applied to any digimon that can battle.

## How this was done

As mentioned before, this was mostly done by fixing and adding data to WereGarurumon.

WereGarurumon was planned to be a playable digimon, but the model was never added to the game and the data was left unfinished. This actually meant that data for a extra playable digimon exists, and after being completed and a model was attached to it, an extra partner could be added. 

Code to avoid problems when you load a model using Weregarurumon data was also added, to make sure the game doesn't crash and does load the model properly.

## What can you do with this patch

The code basically lets you decide which digimon model you can use, which would let you play with digimon such as Myotismon, WaruMonzaemon, Machinedramon... 

Of course, you'll have to modify quite a bit of the data on your own to make this work.

The code only needs these two offset to be modified
* 14CCFBA4 which has the value of the model when you evolve (the patch uses 113 which is Machinedramon)
* 14CCF09C which has the value of the model when you load the save data (the patch uses 113 which is Machinedramon)

After that you have to modify the offsets located at the Hack data, which explain the use of them. The patch will contain a document with a list of any necessary changes you may need (Model pointers, audio values...)

Lastly, you will have to add animations to the original digimon model, so it can behave in a correct way, or it will softlock in some situations (such as going to the toilet). I recommend to check the Animations section of this wiki to learn more about them.


### Limitations

* The partner digimon you can use will be limited to digimon that can battle, or the model will just be able to walk and not much else (this means no Jijimon, Master Tyrannomon...).
* The digimon will be limited by the amount of movements it originally had, you cannot add more movements (unless the model lets you, like Machinedramon), but you can try to substitute movements.


# Evolution and other miscellaneous changes

In progress


# Moves/tech boost

This is a change that adds a new mechanic to the game, now each digimon can have a specific tech boosted.

## How this was done

I noticed there was some code inside the game that is never used, but it is always stored in memory for some reason, I decided to just replace that with new code to add a new mechanic. 

The raise data also had 3 bytes that are never used, I decided to give them a use, 1 byte dedicated to select a technique and the other 2 bytes are used to set the amount of boost.

There has been a few tests and the game works correctly; I have not tested everything, but I'm pretty sure that code is not used anywhere, I never found any reference to it.

## How to change this

The code does all the work for you, so you only have to change some of the digimon data to select a tech and the amount of boost you would like, the boost is added to that tech damage. 

All of the offsets for each digimon are listed in the "Moves boost" file inside the "hack data" folder.

There are two changes you can do to the code:

* 14CCFEBC Colour for a Tech you have selected and has a boost
* 14CCFF18 Colour for the Tech data boosted

Both can be changed, I recommend to use either the current value "07"(blue), or use the value "10" (salmon), there are other colours, but are quite difficult to see (such as a lighter white or black). 

![Tech example](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/5064ed12-2b2f-4d14-9273-c44525e0edfc)

_**The tech selected is at the top, the tech data shown at the bottom**_

