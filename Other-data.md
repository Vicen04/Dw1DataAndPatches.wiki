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

Each pointer uses a byte, the animation count starts at 0.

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

Even if you add a movement to a digimon it did not have before in its own data, if the digimon is not present in the list of the modified movement, the digimon will be fully unable to use that movement (the animation will play since it is not linked to that).

