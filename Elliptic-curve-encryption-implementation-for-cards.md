>  A concern that came up during the beginning stages of this project was how we can assure the players that each hand is dealt out fairly and was not modified or viewed by the sysadmins or a third party for any reason. The solution to this is a system that uses something called Elliptic-Curve Cryptography (EEC).

* The server will generate a list of 52 points randomly on an elliptic curve, representing 52 cards in the deck. Each card will be assigned to a point. 
For example say Points[0] = (5,2) was assigned to the Ace of Spades. 

_**We will call this deck D**_
  
* Player1 will then generate a random key "a" client side (only they know their key) and multiply each point on the curve with their privately generated key (for example 2).
Now, Points[0] = (10,4).
D[0] = a*D[0]

* Player1 will then shuffle this encrypted deck.
Points[33] = (10,4).

* This new deck is then passed to Player2. Player2 has no way of knowing what each point really is because they do not know what the points were multiplied by by the other player before him. Player2 will then encrypt each point once again with their own privately generated key "b", say 10. They will then shuffle it. 
Before shuffle: Points[33] = (300,40).
After shuffle: Points[51] = (300,40).
D[0] = a*b*D[0]

* This process is repeated by all players involved and eventually returned to Player1 who will then remove their key from the encypted deck.
D[0] = b*D[0]
* Player1 will then generate 52 unique keys in the same way and multiply each index of the Deck by that key.
D[0] = a1bD[0].. D[1] = a2bD[1].. D[2] = a3bD[2] ... 

* This process is repeated by all other players until each index of the deck is encrypted by each player.
D[0] = a1b1D[0].. D[1] = a2b2D[1].. D[2] = a3b3D[2] ...

* Now, player1 is dealt say D[0] and D[23] nobody, not even the server, could possibly know what the cards in Player1's hand are because the points have been multiplied by a private number each time it was passed around.

* At this point every other player on the table gives Player1 their private key for the index's D[0] and D[23], Player one then multiplies the encrypted points by the multiplicative inverse of each private key they received, and then their own. The points are now fully decrypted and now the player can see what the cards are.

* This is repeated until every player has 2 fully decrypted cards in their hand. 

* The keys for the index's that are shown on the board are shared between players so that everybody can see what those are. 

> keys and points will be a very large number, not just a single digit multiplier. ex. 49308248309320043324266633 * (434001394968, 3023404358886)