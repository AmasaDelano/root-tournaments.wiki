# About

This is a WIP. Questions and Feedback are greatly appreciated.

Inspired by Nevakanezah's [Rootlog](https://boardgamegeek.com/thread/2543149/article/36304225) notation.

The following introduction (from Rootlog link above) applies to Rootlog V2 as well:

"Rootlog" is a unified notation system for tracking turn activity in the board game Root, produced by Leder Games inc.

This system is designed to record turn actions in a concise manner that can be quickly recorded by hand, and is inspired in part by algebraic notation in Chess. Rootlog aims to remain somewhat human-readable while trying to minimize the complexity of automated parsing in the future.

To achieve this, Rootlog eschews recording the names of each faction-specific action, and instead records the movement of game pieces incurred by those actions; this means that readers must employ a modicum of intuition to understand the choices made during each turn.

# General Syntax

## Brackets
* `{X}`=optional
* `(X)`=required, but variable
* `X`=constant (i.e. no brackets, an actual "X")

## Separating Actions and Turns
* In the syntax that follows, "current player" means the player who's currently taking their turn.
* `;` separates actions recorded within the same turn.
* Use a line break between each Faction's turn.

### Start Turn
`//(Faction):`

### End Turn
`//`

## Suits
* `B`=Bird
* `F`=Fox
* `M`=Mouse
* `R`=Rabbit

## Factions
* `C`=Marquise de Cat
* `E`=Eyrie Dynasties
* `W`=Woodland Alliance
* `V`=Vagabond
* `L`=Lizard Cult
* `O`=Riverfolk Company
* `D`=Underground Duchy
* `P`=Corvid Conspiracy

## Piece Types
* `w`=warrior
* `p`=pawn
* `b`=building
* `t`=token

## Pieces
`{Faction}(Piece Type){_(letter)}`
* `Faction` = If omitted, it's the current player's faction.
* `letter` = Specifies a certain piece of that type. For example, for the Marquise, `b_s` would be a Sawmill.

## Cards
`{Suit}#`
* `Suit` = Suit of the card. If empty, it's either any suit or unknown.

## Clearings
(Number)
* `Number` = 1-12, according to the Law of Rootbotics map diagrams.

## Faction Boards
`{Faction}$`
* `Faction` = If omitted, it's the current player's faction.

## Player Hands
`(Faction)`

## Locations
For reference in other syntax. Includes Clearings, Faction Boards, and Player Hands.

## Battles
`{Attacking Faction}X(Defending Faction)(Clearing){(Suit)A}{(Suit)A}`
* `Attacking Faction` = If omitted, it's the current player's faction.
* `(Suit)A` = An ambush card. First one is defender's, second one is attacker's.

## Move
`{Number}(Piece or Card){Where it is}=>{Destination}`
* `Number` = How many of the Piece or Card are involved. If omitted, it's one.
* `Where it is` = The Location where the Pieces or Cards are. If omitted, it's the draw pile for a Card or the supply for a Piece.
* `Destination` = The Location where they will be moved to. If omitted, it's the discard pile for a Card or the supply for a Piece.

### Convenient addition to "Move": Multiple Pieces, Cards, or Clearings
Combine Pieces, Cards, or Clearings with + to show simultaneous or immediate sequential movement, for instance, with the Marquise's Recruit or Gather Wood actions. If Clearings are combined, that means that the shown number of Pieces went to *each* Clearing.

**Example:**
`//C:t->3+2+11;w->2+6+9+10;t3+t2+t11->;b_s->7;#->C//`

## Items
* `s` = sword
* `b` = bag
* `c` = coin
* `x` = crossbow ("xbow")
* `h` = hammer
* `t` = tea
* `f` = boot (for "foot")

## Craft
`Z(Item)`  
`Z(card name or abbreviation, all lowercase)`

## Score Points
`{Faction}++{Number}`
* `Faction` = If omitted, it's the current player's faction.
* `Number` = Number of points to score. If omitted, it's one.

## Lose Points
`{Faction}--{Number}`
* `Faction` = If omitted, it's the current player's faction.
* `Number` = Number of points to lose. If empty, it's one.

## Game Setup
`(Map name), (Deck name)`  
`(Suit)1, (Suit)2... (Suit)12` *This records the clearing suits. Not necessary on the Fall map.*
* `Map name` = `Fall`, `Winter`, `Lake`, or `Mountain`
* `Deck name` = `Standard` or `E&P`

*Record faction setup using the regular notation. Each faction takes a "Setup" turn, in the notation, so the first turn can always be read as the setup.*

# Special Faction Syntax

## Marquise de Cat

* `b_s` = Sawmill
* `b_w` = Workshop
* `b_r` = Recruiter

* `t_k` = Keep
* `t` = Wood


## Riverfolk Company

* `t_f` = Fox trade post
* `t_r` = Rabbit trade post
* `t_m` = Mouse trade post

### Price Type
* `h` = Hand card
* `r` = Riverboats
* `m` = Mercenaries

### Set Prices
`${_(Price Type)}->(New Price)`
* `_(Price Type)` = If omitted, all prices are set to the new price.

# Example Turns

Notation below: `Game Notation` *Commentary on the game.*

`Fall, E&P` *The board and deck used.*

`//C:t_k->2;w->1+2+3+5+6+7+8+9+10+11+12;b_s->2;b_w->5;b_r->10//` *Marquise sets up Keep in the top right corner.*  
`//O:w->10+11;2w->5;$->3//` *Riverfolk spread out warriors a bit, set all prices to 3.*  
`//P:w->4+8+9//` *Corvids place into the bottom left corner of the board.*  
`//W://` *Woodland Alliance setup is included to indicate they're in the game, but is blank because no actions were taken.*

`//C:3w->O$;B#O$->C;t->2;Zrabbitpartisans;t2->;b_r->6;++;w->6+10;M#C->;t->2;B#C->;t2->;b_s->3;++;#->C//` *Buys a Bird card from Riverfolk, Overwork + 4 actions means two Builds this turn.*  
`//O:3#->O;w$->5;2w$->;t_r->5;w->5;++2;$_h->4//` *Fill up their card shop, put a trade post out. Cards get more expensive.*  
`//P:F#P->;w->1+6+12+8;w1->9;2w9->4;w4->;t->4;#->P//` *One plot goes out.*  
`//W:3w->O$;B#O->W;3B#$->;t->12+11+9;++2;Zmurinebroker;Zh;++2;2#W->$;#->W//` *Lucky 3 Bird Supporters stack gives them lots of options.*

*... game was continued ...*