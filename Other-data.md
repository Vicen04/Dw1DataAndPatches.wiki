# Introduction

This section will explain how to read and modify the data contained inside the "other data" section of this repository


# Animations

This section will explain how to handle the data shown in the "Animations" text file from the repository.

The animations text file has data that can be used to change the animations that each digimon have linked to an action; this is not about changing the animations themselves, but rather about being able to modify which animations, from the animations the digimon has available, are used by the digimon.

## How to identify and read the data

The data in the text file is basically pointers that will let the game know, which animation is used in the slot for that action, each digimon has at least a few animations, some of them more than others.

I'll add a few visual representations to help with the explanation:


![Animation Count](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/c10846dc-22aa-485f-a608-5500afe3945a)

_Image showing all of the animation pointers for Digitamamon_ 

When you use a Hex editor to locate the offset for the animations of a Digimon, the first byte will show you the length of the animation. The image shows highlighted all of the animations pointers and how the count of the bytes fits the first value from the offset.

![Digimon World Animations example](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/70c4d81e-f1cb-4459-b81e-1727a2457cbe) 

_Image with some pointers from Digitamamon highlighted_

Each pointer uses 4 bytes, the animation count starts at 0.

From the image you can see:
* Highlighted in **blue** the first animation pointer, numbered 0 and being a pointer to the idle animation, which also serves as a reference to know how many animations the model has.
* Highlighted in **green** the second animation pointer, numbered 1 and being a pointer to the idle tired animation.
* Highlighted in **yellow** the third animation pointer, numbered 2 and being a pointer to the walk animation.
* Highlighted in **red** all of the combat animation pointers, these follow the same order the digimon movements have: Spit Fire being the first one, and the finisher being the last one.
Not all the digimon have the finisher as the last animation pointer, some may have an extra pointer after the finisher (Machinedramon and MegaSeadramon).

The text document has a list of each animation pointer and their possible uses, as well as a list with the start of all of the digimon animations pointer offset.


Just be careful, because sometimes the animation pointer data will be split by the EDC/ECC:

![Digimon World Animations EDC/ECC](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/e21dd623-c346-4292-8a7c-0a9409cb270a)

_Image showing some of Agumon's animations_

The image has the animations from Agumon highlighted in **yellow**, while the EDC/ECC highlighted in **blue**.

The EDC/ECC will always have a lenght of 130, it is also always split in the same way, the data at the end of the EDC/ECC will also look similar.


## How to use the data

There are multiple ways to use this data, I'll show a couple of examples from my hack:

* You can add animations to actions that did not have an animation before:

![image digitamamon curling original](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/9f390afc-4e2d-4b4a-96d9-750c7cee5261)

_An image showing Digitamamon original animations_ 


![image](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/be64ed4d-ffd6-4c4b-9725-66aaa89685df)

_An image showing Digitamamon animations with the curling patch_ 


This is the way I added animations to the digimon that did not have anything set for curling, the patch uses movement from the digimon as animations for curling too.


* You can swap/overwrite animations:

![image](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/e05794c5-5049-46c3-bc3f-8235c3e4a8d3)

_Original movement animation pointers from Panjyamon_ 


![image](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/ac4f7951-5998-4692-bee5-53d9d888e30a)

_My hack movement animation pointers from Panjyamon_


In this example, I overwrote the animations pointers used by "Sonic Jab" and "Tremar" with the animations pointers for "Static Elec" and "Dynamite Kick" to fit better the movement changes I did to Panjyamon.





# Movements allowed in battle

Each movement has a list with data, this data is used to check if a digimon is allowed to use the movement and how to spawn the movement. 

Even if you change a movement from a digimon in its own data, if the digimon is not present in the list of the movement, the digimon will be fully unable to use that movement (the animation will play since it is not linked to that).

## How to read the data

When you look at any of the offsets from the list inside the "other data" folder, you may see something like this:

![Movement list bug](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/1fa76142-3ce3-446a-ab22-1632eac54201)

_An image with data from the "Bug" list_


Each section of the list uses 10 bytes, which are separated in pairs of 2 bytes for each kind of data.

The way it is read, is the following:

![Digimon World movement list example](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/8b009ded-1ef2-4476-8ddc-c1e30b41a03a)

_Image with the data of one digimon highlighted from the movement "Bug" list_


* In **yellow** the digimon value, in the case of that image, that's 111, which is Tentomon.
* In **green** the node where the movement will get the relative position from, or to put in a simpler way, the body part where the movement will try to spawn at.
* In **orange** the "position X" relative to the node.
* In **light blue** the "position Y" relative to the node.
* In **red** the "position Z" relative to the node.

Some movement list do not need positions or even the node at all, since the movement is just an full area attack:

![DG dimension list](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/d07ac4b0-e06e-46b6-9a0a-ad79564ed6d8)

_An image with data from the "DG Dimension" list_


Also, the moves "Fire tower" and "Infinity burn" spawn using the enemy rather than the digimon that used the move.

The list will keep reading data until it reaches a "FF" value when it tries to get a digimon value.

Some lists have repeated digimon, it can even have digimon that never uses the move anywhere: the lists in the examples have both Betamon, which never learns that moves in the game.


Finishers also have their own list, but that ones are a bit different and mostly contain the digimon that uses the finisher, the animation of each finisher is also pretty much exclusive to each digimon.

To end with this section, there's an extra list that you should be careful about:

![Movement copy list](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/7169fec9-bcca-4d6e-8fa1-12c98beac2ff)

_Image from the movement allowed copy list_


This list will make the digimon use the value in the list rather than their own numeric value, this list starts with Botamon, it ignores the Player.

Each value is 2 bytes long and it works as follows:
* If a digimon has a "FF FF" it will use its own number when the movement list checks for it.
* If a digimon has a different number there, it will use that value as the digimon value when it checks the list (for example, Snow Agumon uses Agumon's value).

This makes the lists shorter since the copies and the enemies that are mostly reskins of a digimon can just use the same data as the original digimon.

## What can you do with this data

You can modify the moves from a digimon and then modify these lists to make sure it works. 

Before doing that, you also have to make sure that you're not adding a movement after the finisher in the digimon data or it will not play any animation (with the exceptions of Machinedramon and MegaSeadramon which can have 1 move after the finisher), also make sure that the animation playing does not break the movement, you can always check the "Animations" section if you need to modify that.



