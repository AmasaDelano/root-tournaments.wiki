# About

This is a WIP. Questions and Feedback are greatly appreciated.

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
* `/` separates actions recorded within the same turn.
* Use a line break between each Faction's turn.
* Comments can be put at the end of a line like this: `// [Comment]`.

### Start Turn
`//<Faction>:`

### End of Game
`Winner: <Faction(s)>`

## Suits
* `B` = Bird
* `F` = Fox
* `M` = Mouse
* `R` = Rabbit

## Factions
* `C` = Marquise de Cat
* `E` = Eyrie Dynasties
* `W` = Woodland Alliance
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

## Faction Boards
`[Faction]$`
* `Faction` = If omitted, it's the current player's faction.

## Player Hands
`<Faction>`
* `Faction` = Faction whose hand this is.

## Locations
A term for reference in other syntax. Includes Clearings, Faction Boards, Player Hands, and other locations named under Special Faction Syntax.

## Battles
`[Attacker Faction]X<Defender Faction><Clearing>[<Suit>a][<Suit>a]`
* `Attacker Faction` = If omitted, it's the current player's faction.
* `<Suit>a` = An ambush card. First one is defender's, second one is attacker's.

## Move
`[Number]<Piece, Card, or Item>[Where it is]->[Destination]`
* `Number` = How many of the Piece, Card, or Item are involved. If omitted, it's one.
* `Piece, Card, or Item` = See Piece, Card, and Item sections above.
* `Where it is` = The Location where the Pieces or Cards are. If omitted, it's the draw pile for a Card or the supply for a Piece.
* `Destination` = The Location where they will be moved to. If omitted, it's the discard pile for a Card or the supply for a Piece.

#### Optional: Combining Multiple Pieces, Cards, Items, or Clearings (a convenient addition to "Move")
Combine Pieces, Cards, Items, or Clearings with `+` to show simultaneous or immediately sequential movement, for example, with the Marquise's Recruit or Gather Wood actions. If Clearings are combined, that means that the shown number of Pieces went to *each* Clearing.

**Combining Example:**
`//C:t->3+2+11/w->2+6+9+10/t3+t2+t11->/b_s->7/#->C//`

## Revealing
`[Number][Card][Faction]^[Target Faction]`
* `Number` = How many cards are revealed. If omitted, it's one.
* `Card` = The card(s) being revealed. If omitted, it's their whole hand.
* `Faction` = The faction revealing the card(s). If omitted, it's the current player's faction.
* `Target Faction` = The faction the card is revealed to. If omitted, it's the entire table.

## Craft
`Z<Item>`  
`Z<card name>`
* `card name` = All lowercase, no spaces.

## Score or Lose Points
`[Faction]++[Number]` *Score points.*  
`[Faction]--[Number]` *Lose points.*
* `Faction` = The faction scoring points. If omitted, it's the current player's faction.
* `Number` = Number of points to score. If omitted, it's one.

## Remove Closed Path (Mountain Map only)
`c<Clearing>_<Clearing>->`
* `Clearing` = The two clearings adjacent to the Closed Path.

## Game Setup (including Draft, if any)
`<Map Name>, <Deck Name>`  
`<Suit>1, <Suit>2... <Suit>12` *This records the clearing suits. Can be omitted on the Fall map.*  
`[Pool: [Faction 1][Faction 2]...]` *Include this line if players will Draft from a limited pool of factions.*  
`<Player Name>: <Faction>` *Repeat this line once for each player, in order of draft, if relevant.*
* `Map Name` = `Fall`, `Winter`, `Lake`, or `Mountain`  
* `Deck Name` = `Standard` or `E&P`  

Record faction setup steps using game notation. Each faction takes a "Setup" turn (in the notation), so the first turn recorded can always be read as the setup.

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
`<Faction Board>_[board area]`
* `board area` = If omitted, it's the satchel.

Examples:  
`%s_e$_d->r` *Refresh an exhausted, damaged sword.*  
`%r+%t+%s$_d->$_s` *Repair three items.*

### An Evening's Rest (repair and refresh all damaged items)
`$_d->$_s_r`

### Available Quests
This is a Location.  
`Q`

### Relationship Status
* `h` = Hostile
* `0` = Indifferent
* `1` = One to the right of Indifferent
* `2` = One to the left of Allied
* `a` = Allied

### Relationship Changes
`[Vagabond Faction]$_<Faction>-><relationship status>`
* `Vagabond Faction` = The Vagabond whose relationship is changing (`V` or `G`). If omitted, it's the current player.
* `Faction` = The faction the relationship is with.
* `relationship status` = Where the relationship ends up.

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

### Funds at End of Turn
Use this notation only at the end of the turn.  
If this action is omitted, funds are assumed to be at zero.  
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

### Ministers
`#<Minister Name>`
* `Minister Name` = all lower case, no spaces

#### Swaying Ministers
`#<Minister Name>->$`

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
Pool: CDOPW // Faction pool to draft from.  
Guerric: W
Justin: P  
Billy: O  
Edu: C

//C:t_k->2/w->1+2+3+5+6+7+8+9+10+11+12/b_s->2/b_w->5/b_r->10 // Marquise sets up Keep in the top right corner.
//O:w->10+11/2w->5/$_->3 // Riverfolk spread out warriors a bit, set all prices to 3.  
//P:w->4+8+9 // Corvids place into the bottom left corner of the board.  
//W: // Woodland Alliance setup is included to indicate they're in the game, but is blank because no actions were taken.

//C:3w->O$/B#O->C/t->2/Zrabbitpartisans/t2->/b_r->6/++/w->6+10/M#C->/t->2/B#C->/t2->/b_s->3/++/#->C // Buys a Bird card from Riverfolk to Overwork, Recruit, and do two Builds.  
//O:3#->O/w$->5/2w$->/t_r+w->5/++2/$_h->4 // Fill up their card shop, put out a trade post. Cards get more expensive.  
//P:F#P->/w->1+6+12+8/w1->9/2w9->4/w4->/t->4/#->P // One plot goes out.  
//W:3w->O$/B#O->W/3B#$->/t->12+11+9/++2/Zmurinebroker/Zh/++2/2#W->$/#->W // Lucky 3 Bird Supporters stack gives them lots of options.
```

*... game was continued ...*

# Example Games

Click below to study entire games written in Rootlog.

* [Root Winter Tournament, Round 2, Game 3](https://github.com/AmasaDelano/root-tournaments/wiki/(Rootlog-Example)-Winter-Tournament,-Round-2,-Game-3)
* [Root Winter Tournament, Round 2, Game 4](https://github.com/AmasaDelano/root-tournaments/wiki/(Rootlog-Example)-Winter-Tournament,-Round-2,-Game-4)