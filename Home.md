![](https://www.dreamstime.com/grayscale-photo-great-sphinx-giza-public-domain-image-free-127649687)

Eleutheria – a text based game concept created by Brandon Peterson, Peter Baronas, and Jeremy Amsler (version 1.0)

From the Greek word "ἐλευθερία" (capitalized Ἐλευθερία; Attic Greek pronunciation: [eleu̯tʰeˈria]), transliterated as eleutheria, is an Ancient Greek term for, and personification of, liberty. (reference Wikipedia)

Game Overview | Objective: In Eleutheria, you take on the role as Theseus, founder hero of Athens. In this adventure, you must navigate between different locations within the Labyrinth of Daedalus, placing the correct objects you encounter in the correct locations and solve the riddle of Sfinge within a defined number of moves to receive your reward.

Locations within the Labyrinth of Daedalus: There are a total of five  documented locations with the labyrinth and many that are lesser known, known only through hearsay. In order to advance to additional locations, two correct objects must be placed in the correct location. Upon placing the correct objects in the correct locations, the player will be presented with clues to solve the riddle of Sfinge. The well known documented locations within the Labyrinth of Daedalus are named as follows:

I-Metatron | Nowhere
II-Tartarus
III-Cosmos | Light
IV-Elysian Fields
V-Sfinge Treasure Room | thisavrós domátio

vague, lesser known locations of the Labyrinth of Daedalus:

IN -Waiting Room of the Damned
IW -Rothgar's Pit
IE -Kelpsydra
IS -Forest of Oizys | Misery

IIN -Den of Orthrus
IIW -Typhon's Chamber
IIS -Realm of Hades

IIIN -Ladon's Lair
IIIE -Pool of Narcissus
IIIS -Room of Cerberus

Initial objects by Location:
Metatron | Nowhere-Philosopher's Stone, Staff of Wenge, Key of Centaurus
Tartarus-Staff of Bubinga, Platinum Challace, Key of Anubis
Cosmos (Light)-Flower, Gold Talisman, Key of Laburinthos
Elysian Fields-Staff of Paduk, Rod of Asclepius, Ball of Thread

Mapping Correct Objects by Location:
Metatron- Flower, Staff of Paduk
Taratrus- Philosopher's Stone, Ball of Thread
Cosmos (Light)- Staff of Wenge Key of Anubis
Elysian Fields-Key of Centaurus, Gold Talisman

Navigation:

Easter Eggs: idea of adding the ruby (found in Metatron loose brick the wall (description)), placing it in Thisavros Domatio room before answering |  solving the final riddle of Sfinge. The correct loose brick is controlled by a randomized number. If the player starts the game and the randomized number is 1, 25, 50, or 100, the ruby drops out of the wall. 

Code | UML: 

public class Item
{
    // Instance Variables for the game's items
	private String itemName;
	private String itemDescription;

	// Constructor Declaration
	public Item(String itemName, String itemDescription)
	{
	    this.itemName = itemName;
	    this.itemDescription = itemDescription;
	}
	
	// get Method to return itemDescription
	public String getitemDescription()
	{
        return itemDescription;
	}

	
// includes constructor and two arguments per Item (itemName and itemDescription)	
public static void main(String[] args) 
{
	Item PhilosophersStone = new Item ("PS", "a legendary substance allegedly capable of turning inexpensive metals into gold"); 
	Item StaffofWenge = new Item ("SW", "a staff made of wenge. A tropical timber, very dark in color with a distinctive figure");
	Item KeyofCentaurus = new Item ("KC"," a key bearing the name Ixionidae");
	Item StaffofBubinga = new Item ("SB", "a staff made of Bubinga wood");
	Item PlatinumChallace = new Item ("PC", "the base of the challace has an inscription, Swordquest");
	Item KeyofAnubis = new Item ("KA", "the key bears a picture of a jackal");
	Item Flower = new Item ("FW", "a flower, purple in color");
	Item GoldTalisman = new Item ("GT", "the talisman is made of 18K solid gold, studded with 12 diamonds and the birthstones of the twelve zodiac signs");
	Item KeyofLaburinthos = new Item ("KL", "enterance to Daedalus");
	Item StaffofPadauk = new Item ("SP", "a staff with reddish orange coloration");
	Item RodofAsclepius = new Item ("RA", "a serpent entwined rod");
	Item BallofThread = new Item ("BT", "a gift from Ariadne");
	Item RedRuby = new Item ("RB", "a gemstone found in Metatron by the lucky adventurer");
		// TODO Auto-generated method stub

	}

}

User Stories (draft)
-player is provided with objective | description and instructions
-player navigates the various locations and is presented with location name, location details, and available options (i.e. pick up item, drop item, left, right)
-player selects objects and places them in different locations-Two specific objects are required in each location.
-player can inquire on the number of moves available | taken 
-player is presented with a Sfinge's riddle and must answer the riddle
(this user story includes the last statement by Sfinge "you are free, but what is freedom?"

Walkthrough:
The Locations follow the constellation Orion for the well known documented locations. Kelpsydra (Hourglass | Sand Room) displays a clue to the player right before ending the game "Look towards the son of Poseidon to guide your way"

The game starts in I (Nowhere | Metatron), N,S,W,E brings you to one of the vague rooms above, and ends the game. If the player enters
NW-brings you to Tartarus
NE-brings you to Cosmos | Light
SW-brings you to Elysian Fields
SE-brings you to Sfinge's Treasure Room-NOTE, if the correct items are not in locations I through III, a message is displayed stating "this location is not accessible". 

from Tartarus: 

IISW-brings you to Nowhere | Metatron
IIE-brings you to Cosmos | Light
IIN-brings you to the Den of Orthrus
IIW-brings you to Typhon's Chamber
IIS-brings you to Realm of Hades

from Cosmos:
IIIW-brings you back to Tartarus

Clues awarded by location-upon placing the two correct objects in the correct location:
Metatron-ps
Tartarus-a
Cosmos-ble
Elysian Fields-ri
the letters spell out ble psari or "blue fish" translated from Greek. This is the solution to the riddle of Sfinge at the end of the game. Sfinge room description has two pools...with one fish, another pool with another fish, one of the fish is red, so the answer is blue fish (Dr. Seuss).