# Introduction

This section will explain how to read and modify the data contained inside the "other data" section of this repository


# Animations

This section will explain how to handle the data shown in the "Animations" text file from the repository.

The animations text file has data that can be used to change the animations that each digimon have linked to an action; this is not about changing the animations themselves, but rather about being able to modify which animations, from the animations the digimon has available, are used by the digimon.

## How to identify and read the data

The data in the text file is basically pointers that will let the game know, which animation is used in the slot for that action, each digimon has at least a few animations, some of them more than others.

Here's a visual representation to help with the explanation:


![Digimon World Animation Count](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/f8ce8e0c-c0af-4926-ad74-301e1847ca28)

_Image showing all of the animation for Digitamamon_ 

When you use a Hex editor to locate the offset for the animations of a Digimon, the first byte will show you the lenght of the animation. The image shows highlighted all of the animations pointers and how the count of the bytes fits the first value from the offset.

![Digimon World Animations example](https://github.com/Vicen04/Dw1DataAndPatches/assets/44115312/70c4d81e-f1cb-4459-b81e-1727a2457cbe) 



# Movements allowed in battle