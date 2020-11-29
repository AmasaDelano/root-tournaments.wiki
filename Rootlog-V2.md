# About

This is a WIP. Current version: V2.1 (updated 29 Nov 2020). Questions and Feedback are greatly appreciated.

Inspired by and heavily drawing on Nevakanezah's [Rootlog](https://boardgamegeek.com/thread/2543149/article/36304225) notation. Parts of this introduction and other sections are copied from his work there.

"Rootlog" is a unified notation system for tracking turn activity in the board game Root, produced by Leder Games inc.

This system is inspired in part by algebraic notation in Chess.

To handle different factions having very different moves and abilities, Rootlog eschews recording the names of each faction-specific action, and instead records the movement of game pieces incurred by those actions; this means that readers must employ a modicum of intuition to understand the choices made during each turn.

# Goals
* To track legal changes to board state.
* To allow quick recording of actions by hand during a game.
* To allow easy reading of actions, by both machines and humans.

# Improvement Space

* There's still no system in place for naming specific cards. Non-item cards must be written out when you want to specify them, all lower case with no spaces.
* Not all Draft systems may be included by this notation.

# General Syntax

## Brackets in Syntax
* `[X]` = optional, can be omitted, often has a default value
* `<X>` = required, but variable
* `X` = write as shown (i.e. an actual "X")

## Separating Actions and Turns
* In syntax, "current player" means the player who's currently taking their turn.
* `/` or `;` separates actions recorded within the same turn.
* Use a line break between each Faction's turn. Optionally, add an extra line after each round (when everyone's taken a turn), to make the game more human-readable.
* Commentary can be put at the end of a line like this: `// [Commentary]`.

### Start Turn
`//<Faction>:`

### End of Game
`Winner: <Factions...>`

## Game Setup (including Draft, if any)
`<Map Name>, <Deck Name>`  
`<Suit>1, <Suit>2... <Suit>12` *This records the clearing suits. Can be omitted on the Fall map.*  
`[Pool: [Faction 1][Faction 2]...]` *Include this line if players will Draft from a limited pool of factions.*  
`<Player Name>: <Faction>` *Repeat this line once for each player, in order of draft, if relevant.*
* `Map Name` = `Fall`, `Winter`, `Lake`, or `Mountain`  
* `Deck Name` = `Standard` or `E&P`  

Record faction setup steps using game notation. Each faction takes a "Setup" turn (in the notation), so the first turn recorded can always be read as the setup.

## Suits
* `B` = Bird
* `F` = Fox
* `M` = Mouse
* `R` = Rabbit

## Factions
* `C` = Marquise de Cat
* `E` = Eyrie Dynasties
* `A` = Woodland Alliance
* `V` = Vagabond
* `G` = 2nd Vagabond
* `L` = Lizard Cult
* `O` = Riverfolk Company
* `D` = Underground Duchy
* `P` = Corvid Conspiracy

## Piece Types
* `w` = warrior
* `p` = pawn
* `b` = building
* `t` = token
* `r` = raft (Lake map only)

## Pieces
`[Faction]<piece type>[_<letter>]`
* `Faction` = If omitted, it's the current player's faction.
* `letter` = Specifies a certain piece of that type. For example, for the Marquise, `b_s` would be a Sawmill.

## Cards
`[Suit]#[card name]`
* `Suit` = Suit of the card. If empty, it's either any suit or unknown.
* `card name` = The name of the card, all lower case with no spaces. If omitted, it's assumed it doesn't matter.

## Item Types
* `s` = sword
* `b` = bag
* `c` = coin
* `x` = crossbow ("xbow")
* `h` = hammer
* `t` = tea
* `r` = to"r"ch 
* `f` = boot (for "foot")

## Item States
* `r` = Face-up ("refreshed")
* `e` = Face-down ("exhausted")

## Items
`%<item type>[_<item state>]`
* `item type` - type of the item
* `item state` - Current state of the item. Omit if there's only one available, for example, if there are only face-up swords.

### Changing Item State
`<Item>[Location]-><item state>`
* `Location` = The Location the item is in. Item states are changed in place. If omitted, it's the current player's faction board.
* `item state` = the new state for the item

## Clearings
`<Number>`
* `Number` = 1-12, according to the Law of Rootbotics map diagrams.

## Forest
`<First Clearing>_<Second Clearing>_<Third Clearing>[_<Other Clearings>...]`
* `Clearings` = All clearings adjacent to the forest, in order from lowest number to highest number.

## Faction Boards
`[Faction]$`
* `Faction` = If omitted, it's the current player's faction.

## Player Hands
`<Faction>`
* `Faction` = Faction whose hand this is.

## Locations
A term for reference in other syntax. Includes Clearings, Forests, Faction Boards, Player Hands, and other locations named under Special Faction Syntax.

## Battles
`[Attacker Faction]X<Defender Faction><Clearing>[<Suit>a][<Suit>a]`
* `Attacker Faction` = If omitted, it's the current player's faction.
* `<Suit>a` = An ambush card. First one is defender's, second one is attacker's.

## Move
`[Number]<Piece, Card, or Item>[Where it is]->[Destination]`
* `Number` = How many of the Piece, Card, or Item are involved. If omitted, it's one.
* `Piece, Card, or Item` = See Piece, Card, and Item sections above.
* `Where it is` = The Location where the Pieces or Cards are. If omitted, it's the draw pile for a card, the supply for a warrior, building, or token, or the current player's faction board for an item. It's always omitted for a pawn, and it's the pawn's current location.
* `Destination` = The Location where they will be moved to. If omitted, it's the discard pile for a Card or the supply for a Piece.

## Revealing
`[Number][Card][Faction]^[Target Faction]`
* `Number` = How many cards are revealed. If omitted, it's one.
* `Card` = The card(s) being revealed. If omitted, it's their whole hand.
* `Faction` = The faction revealing the card(s). If omitted, it's the current player's faction.
* `Target Faction` = The faction the card is revealed to. If omitted, it's the entire table.

#### Optional: Combining Multiple Pieces, Cards, Items, or Clearings (a convenient addition to "Move" and "Reveal")
Combine pieces, cards, or items with `+` to show simultaneous or immediately sequential movement, for example, with the Marquise's Recruit or Gather Wood actions. If Clearings are combined, that means that the shown number of Pieces went to *each* Clearing.

**Combining Examples:**
`w->3+2+11` *Place 1 warrior each on clearings 3, 2, and 11.*  
`b3+2w3->` *Remove a building and 2 warriors from clearing 3.*

## Craft
`Z<Item>`  
`Z<card name>`
* `card name` = All lowercase, no spaces.

## Score or Lose Points
`[Faction]++[Number]` *Score points.*  
`[Faction]--[Number]` *Lose points.*
* `Faction` = The faction scoring points. If omitted, it's the current player's faction.
* `Number` = Number of points to score. If omitted, it's one.

## Closed Path Marker (Mountain Map only)
`<Lower Clearing>_<Higher Clearing>->`
* `Lower Clearing` = The lower number of the two clearings adjacent to the Closed Path.
* `Higher Clearing` = The higher number of the two clearings adjacent to the Closed Path.

## Move VP Token to Faction Board (for Dominance or Coalition)
`++-><Faction Board>`
* `Faction Board` = For dominance, it's the current player's faction board. For coalitions, it's the faction board of the player the coalition is with.

# Special Faction Syntax

## Marquise de Cat

* `b_s` = Sawmill
* `b_w` = Workshop
* `b_r` = Recruiter
* `t_k` = Keep
* `t` = Wood

## Eyrie Dynasties

### Decree Columns
* `r` = Recruit
* `m` = Move
* `x` = Battle
* `b` = Build

### Decree
This is a Location.  
`$_<decree column>`
* `decree column` = The column that cards are being added to or removed from.

### Discard the Decree, including Viziers and Leader
That is, discard the whole board: "a" for "all."  
`$_a->`

### New Leader
`#<leader name>->$`
* `leader name` = all lower case

Example: `#commander->$`

## Woodland Alliance
* `b_f` = Fox base
* `b_r` = Rabbit base
* `b_m` = Mouse base

## Vagabond

### Board Areas
* `s` = Satchel (undamaged)
* `d` = Damaged
* `t` = Track (appropriate to the Item)

### Item Locations
These are Locations.  
`<Faction Board>[_<board area>]`
* `_<board area>` = If omitted, it's the Satchel (undamaged).

Examples:  
`%s_e$_d->r` *Refresh an exhausted, damaged sword.*  
`%r+%t+%s$_d->$` *Repair three items.*  

### An Evening's Rest (repair and refresh all damaged items)
`$_d->$_s_r`

### Available Quests
This is a Location.  
`Q`

### Relationship Marker
`[Vagabond Faction]_<Faction>`
* `Vagabond Faction` = The Vagabond whose relationship is changing (`V` or `G`). If omitted, it's the current player.
* `Faction` = The faction the relationship is with.

### Relationship Status
This is a Location, on the `Vagabond Faction`'s board (see Relationship Marker).  
* `h` = Hostile
* `0` = Indifferent
* `1` = One to the right of Indifferent
* `2` = One to the left of Allied
* `a` = Allied

## Riverfolk Company

* `t_f` = Fox trade post
* `t_r` = Rabbit trade post
* `t_m` = Mouse trade post

### Price Type
* `h` = Hand card
* `r` = Riverboats
* `m` = Mercenaries

### Set Prices
`$_[price type]-><New Price>`
* `price type` = If omitted, all prices are set to the new price.
* `New Price` = 1-4, the new price of the service

### Funds
Don't use this to record changes in funds *during* the Riverfolk's turn. Only use this at the end of their turn and when their funds are removed on others' turns. If this action is omitted at the end of the Riverfolk's turn, funds are assumed to be at zero.  
`$_f-><Number>`
* `Number` = The number of funds on the Riverfolk's board.

## Lizard Cult
* `b_f` = Fox garden
* `b_r` = Rabbit garden
* `b_m` = Mouse garden

### Outcast
#### Set the Outcast Suit.
`$_o-><Suit>`

#### Set the Hated Outcast Suit.
`$_ho-><Suit>`

## Underground Duchy
* `b_c` = Citadel
* `b_m` = Market
* `0` = Burrow (Clearing Number)

### Sway a Minister
`#<Minister Name>->$`
* `Minister Name` = all lower case, no spaces

## Corvid Conspiracy

* `t` = Facedown plot
* `t_b` = Bomb plot
* `t_s` = Snare plot
* `t_r` = Raid plot
* `t_e` = Extortion plot

### Exposure
`?P<plot token><Clearing>`  
* `plot token` = The type of plot token guessed by the current player, for example, `t_e`.
* `Clearing` = The clearing the plot token is in
Success or failure of the guess is conveyed by the actions that follow (give card or remove token).

### Flip Plot
`t<Clearing>^<plot token>`
* `plot token` = The token the plot is revealed to be

### Trick
`t<Clearing><->t<Clearing>`

# Example Turns

```Fall, E&P // The board and deck used.  
Pool: CDOPA // Faction pool to draft from.  
Guerric: A
Justin: P  
Billy: O  
Edu: C

//C:t_k->2/w->1+2+3+5+6+7+8+9+10+11+12/b_s->2/b_w->5/b_r->10 // Marquise sets up Keep in the top right corner.
//O:w->10+11/2w->5/$_->3 // Riverfolk spread out warriors a bit, set all prices to 3.  
//P:w->4+8+9 // Corvids place into the bottom left corner of the board.  
//A:3#->$ // 3 supporters

//C:3w->O$/B#O->C/t->2/Zrabbitpartisans/t2->/b_r->6/++/w->6+10/M#C->/t->2/B#C->/t2->/b_s->3/++/#->C // Buys a Bird card from Riverfolk to Overwork, Recruit, and do two Builds.  
//O:3#->O/w$->5/2w$->/t_r+w->5/++2/$_h->4 // Fill up their card shop, put out a trade post. Cards get more expensive.  
//P:F#P->/w->1+6+12+8/w1->9/2w9->4/w4->/t->4/#->P // One plot goes out.  
//A:3w->O$/B#O->A/3B#$->/t->12+11+9/++2/Zmurinebroker/Zh/++2/2#A->$/#->A // Lucky 3 Bird Supporters stack gives them lots of options.
```

*... game was continued ...*