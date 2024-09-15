# Introduction
This is a tutorial to change textures to digimon, so you can play with something like "BlueMeramon" or "ToyAgumon". Just remember that this is just a skin change of an existing digimon.

# Changing the texture
Well, you will not really change the texture, but the colour of the texture. Here is a simple way to do it

## Locate the texture data
You can use a program like TimViewer to do that, just scan the entire BIN file to locate the textures you want to change.

![Meramon position](https://github.com/user-attachments/assets/c070d918-a681-43f5-97b9-4b010bfe6549)

_Meramon texture position_

![BlueMeramon position](https://github.com/user-attachments/assets/e2e07a5d-5685-48bb-b426-287cd841cbc7)

_BlueMeramon texture position_


Take note of those values, you will need them later. You may need to change them to hex values or if it is a sector, to locate the sector.

## Change the texture colour
Now you have to use a hex editor and open the BIN file. Then follow these steps

0. If you need to, make sure to change the value to hexadecimal

![image](https://github.com/user-attachments/assets/6111a599-838b-4054-9327-6de9dff92ba2)


1. Go to the offset (position) of the texture you want to copy (in this case BlueMeramon):

![image](https://github.com/user-attachments/assets/6179b895-d27b-4787-be7c-52c259d09d75)



2. Ignore the amount of bytes show in the earlier image, then select about 200 hex bytes (512 in decimal) and copy them:

![image](https://github.com/user-attachments/assets/3966a3c8-51ee-4ea3-9d41-b5fbaf23064b)


3. Go to the offset of the texture you want to recolor, ignore the same amount of bytes again:

![image](https://github.com/user-attachments/assets/f9796be3-e0d4-4795-b3a3-e9d6d854dc37)

4. Modify the same amount of bytes, either manually of just paste-write:

![image](https://github.com/user-attachments/assets/38941a35-9b3e-4971-806b-bb8c33eea591)


5. Save and keep a backup just in case. Then test your game, now Meramon should have BlueMeramon texture:

![image](https://github.com/user-attachments/assets/d7920ea7-bec9-4e07-b6d2-729435d2e771)

_Transparency depends on the model, so some digimon like Agumon with a ClearAgumon texture or this one will not have the transparency effect_



# Other changes

## You can change the name of the digimon if you want

1. It is as easy as just writing the name and looking for it:

![image](https://github.com/user-attachments/assets/614e4da1-c631-497c-90b0-ea2d2f804785)

_Searching_


2. Make sure you select the option just below the "Digivolve to" text

![image](https://github.com/user-attachments/assets/9055abeb-a165-4dcd-af0b-de90f3885728)


3. Then just change the name:

![image](https://github.com/user-attachments/assets/3eae9208-b738-4a8d-9ace-e0b2fc365d00)


## You can change the techniques of the digimon

1. First, check this spreadsheet to make sure the digimon is compatible with the technique:

[Tech allowed spreadsheet](https://docs.google.com/spreadsheets/d/1vHHa8ynxtnFuwiQst09I0L4jDMKb8ZLdyxXYkoMi_UA/edit?usp=sharing)


2. In the same place as before, starting from the name, ignore 23 hex bytes (35 in decimal), the values after that are the techniques:

![image](https://github.com/user-attachments/assets/ef1a3dd0-d76a-4eab-a686-b5c0bd8345b7)

_Do not change an "FF" value since those are just invalid animations spaces_ 


3. Change those values with a different technique that is compatible, for example, Meramon can use GigaFreeze and IceStatue: 

![image](https://github.com/user-attachments/assets/18957a8b-a2e2-4028-82c9-bbe68b0782fe)

_Values changed_ 



## Change the evolutions of a digimon

By going to the offset 14D6CE04 you will reach the evolution/preevolution data, the first one being Botamon:

![image](https://github.com/user-attachments/assets/fec07469-b54a-48c8-ab45-82b78b28ec03)

_Evolution data_


You can change those values to make a digimon evolve to a different one, make sure the changes make sense and it is a possible evolution (trying to evolve to NPCs in any version or any of the extra digimons in vanilla would crash the game).

All the digimon have 5 preevolutions and 6 evolutions. A value of "FF" just means no digimon. Panjyamon, Gigadramon and MetalEtemon do not have data here, the list ends with "Weregarurumon" which does not exists.

I would recommend to check SydMontague spreadsheet before doing any changes there.









