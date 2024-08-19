# Introduction

A hack that increases the difficulty of the game a lot. It comes with multiple changes to the digimon stats, moveset and even increases the amount of boss battles!

# Data Changes

I had to find these on my own, it is not difficult now since all of this data is already in the extracted data spreadsheet made by _**SydMontague**_. I would recommend checking that before you continue.

There is actually a digimon enemy randomizer made by  _**uzuhenry**_  which contains all the offsets for all the enemy digimon in the game, if you want to do a similar project, the offsets should be able to speed up everything. The file with the data is named "battledatanew.csv".

## Digimon stats
Changing the data for the digimon stats was very simple, it can be made with just a hex editor. The following is MAP data, which is used to load a digimon in the map with the correct data:

![Mayo00 ModokiBetamon](https://github.com/user-attachments/assets/eb077ed0-9bfd-42a7-aff6-19f9d754e4b8)

Just remember that all of this is in hex values. I have highlighted the most interesting bits of the data.

Going from top to bottom, left to right:
* _**Light blue:**_ Digimon ID
* _**Green:**_ Digimon postion X in the map
* _**Darker Green:**_ Digimon position Z in the map
* _**Red:**_ Digimon max HP
* _**Blue:**_ Digimon max MP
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

![Explanation 2 colored](https://github.com/user-attachments/assets/9e73a580-0609-4417-9173-e831a58bf2de)

If you search for the digimon name as text using a hex editor, you will find data like the one shown in the image. The technique count always starts with the value "2E" in hex. I have colored the techniques for this digimon to make it easier to understand:
* **_Yellow:_** First digimon tecnique, value 2E in the MAP data. 
* **_Purple:_** Second digimon tecnnique, value 2F in the MAP data.
* **_Green:_** Third digimon technique, value 30 in the MAP data.
* **_Blue:_** Fourth digimon tecnique, while it does not appear in the earlier MAP data, the value of this one is 31.
* **_Red:_** Last digimon tecnique, in this case is a finisher, not all digimon do have a finisher. As before, it does not appear in the earlier MAP data, the value for this one is 32.

Once you reach a value of "FF" or the amount of techniques has reached its maximum (16 techniques max), the count ends. As shown before, to set up a tecnique in the MAP data, you just need to count where the tecnique is located and set that value.



