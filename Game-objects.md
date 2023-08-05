# Zone
Zone is generic game object designed for holding cards. It provides an interface for managing cards inside it, and between other zones.

Zone keeps track of each card in it. It also manages the anchor position of each card.

Zones should be agnostic towards other cards outside the zone, and should never be involved with controlling cards outside it’s respective narrow scope.

# Card
Card is a game object representation of an actual card. Card provides an interface for manipulating the properties of a card.

Card should be agnostic of the Zone it is in.

## Movement mode
Movement of the card is controlled by its movementMode property. It dtermines how quickly it should reach it’s anchor point.

* Instant
* Fast
* Slow

A card will always move towards it’s anchor point and the movement of cards in the game space should be controlled by changing it’s anchor point.