# Introduction

A hack that increases the difficulty of the game a lot. It comes with multiple changes to the digimon stats, moveset and even increases the amount of boss battles!

# Data Changes

I had to find these on my own, it is not difficult now since all of this data is already in the extracted data spreadsheet made by _**SydMontague**_.

There is actually a digimon enemy randomizer made by  _**uzuhenry**_  which contains all the offsets for all the enemy digimon in the game, if you want to do a similar project, the offsets should be able to speed up everything. The file with the data is named "battledatanew.csv".

## Digimon stats
Changing the data for the digimon stats was very simple, it can be made with just a hex editor.

![Mayo00 ModokiBetamon](https://github.com/user-attachments/assets/eb077ed0-9bfd-42a7-aff6-19f9d754e4b8)

Just remember that all of this is in hex values. I have highlighted the most interesting bits of the data.

Going from top to bottom, left to right:
* _**Light blue:**_ Digimon ID
* _**Green:**_ Digimon postion X in the map
* _**Darker Green:**_ Digimon position Z in the map
* _**Red:**_ Digimon max HP
* _**Blue:**_ Digimon map MP
* **_Red 2:_** Digimon starting HP
* **_Red 2:_** Digimon starting MP
* **_Red 3:_** Offense
* **_Darker blue:_** Defense
* **_Green:_** Speed
* **_Blue:_** Brains
* **_Yellow:_** Bits reward
* **_Purple 1:_** Technique 1
* **_Purple 2:_** Technique 2
* **_Purple 3:_** Technique 3
* **_Purple 4:_** Technique 4 or finisher
* **_Violet 1:_** Chance of using the technique 1 
* **_Violet 2:_** Chance of using the technique 2 
* **_Violet 3:_** Chance of using the technique 3 
* **_Violet 4:_** Chance of using the technique 4 or finisher

The rest is just the next digimon: 
* _**Light blue:**_ Digimon ID
* _**Green:**_ Digimon postion X in the map
* _**Darker Green:**_ Digimon position Z in the map...

There is more data in between, but this would be the most useful one when it comes to creating a hack like this.

### Tecniques
The value shown in the image is not the technique ID, but rather the technique position in the digimon data:





