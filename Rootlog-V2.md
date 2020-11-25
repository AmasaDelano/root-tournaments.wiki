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
* `V2`=2nd Vagabond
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
`{Suit}#{Card Name}`
* `Suit` = Suit of the card. If empty, it's either any suit or unknown.
* `Card Name` = The name of the card, all lower case with no spaces. If omitted, it's assumed it doesn't matter.

## Clearings
`(Number)`
* `Number` = 1-12, according to the Law of Rootbotics map diagrams.

## Faction Boards
`{Faction}$`
* `Faction` = If omitted, it's the current player's faction.

## Player Hands
`(Faction)`

## Locations
A term for reference in other syntax. Includes Clearings, Faction Boards, Player Hands, and other locations named under Special Faction Syntax.

## Battles
`{Attacker Faction}X(Defender Faction)(Clearing){(Suit)A}{(Suit)A}`
* `Attacker Faction` = If omitted, it's the current player's faction.
* `(Suit)A` = An ambush card. First one is defender's, second one is attacker's.

## Move
`{Number}(Piece or Card){Where it is}=>{Destination}`
* `Number` = How many of the Piece or Card are involved. If omitted, it's one.
* `Where it is` = The Location where the Pieces or Cards are. If omitted, it's the draw pile for a Card or the supply for a Piece.
* `Destination` = The Location where they will be moved to. If omitted, it's the discard pile for a Card or the supply for a Piece.

### Combining Multiple Pieces, Cards, or Clearings (a convenient addition to "Move")
Combine Pieces, Cards, Items, or Clearings with `+` to show simultaneous or immediately sequential movement, for example, with the Marquise's Recruit or Gather Wood actions. If Clearings are combined, that means that the shown number of Pieces went to *each* Clearing.

**Combining Example:**
`//C:t->3+2+11;w->2+6+9+10;t3+t2+t11->;b_s->7;#->C//`

## Revealing
`{Number}{Card}{Faction}^{Target Faction}`
* `Number` = How many cards are revealed. If omitted, it's one.
* `Card` = The card(s) being revealed. If omitted, it's their whole hand.
* `Faction` = The faction revealing the card(s). If omitted, it's the current player's faction.
* `Target Faction` = The faction the card is revealed to. If omitted, it's the entire table.

## Items
* `s` = sword
* `b` = bag
* `c` = coin
* `x` = crossbow ("xbow")
* `h` = hammer
* `t` = tea
* `r` = to"r"ch 
* `f` = boot (for "foot")

### Item States
* `u` = Face-up
* `e` = Exhausted (or face-down)

### Using Item States as Locations
When it's the starting point, choose the item to move that's in that state, esp. when there are similar items to choose from.  
When it's the destination, the item is changed to that state.

## Craft
`Z(Item)`  
`Z(card name or abbreviation, all lowercase)`

## Score or Lose Points
`{Faction}++{Number}` *Score points.*  
`{Faction}--{Number}` *Lose points.*
* `Faction` = The faction scoring points. If omitted, it's the current player's faction.
* `Number` = Number of points to score. If omitted, it's one.

## Game Setup
`(Map name), (Deck name)`  
`(Suit)1, (Suit)2... (Suit)12` *This records the clearing suits. Can be omitted on the Fall map.*  
`Pool: {Faction 1}{Faction 2}...` *Include this line if players will Draft from a limited pool of factions.*  
`(Player Name): (Faction)` *Repeat this line once for each player, in order of draft, if relevant.*  
* `Map name` = `Fall`, `Winter`, `Lake`, or `Mountain`
* `Deck name` = `Standard` or `E&P`

Record faction setup using game notation. Each faction takes a "Setup" turn (in the notation), so the first turn recorded can always be read as the setup.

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
`$_(Decree Column)`
* `Decree Column` = The column cards are being added to or removed from.

### Discard all Cards in the Decree (including Viziers)
`#$_->`

### Leaders
* `A` = Charismatic
* `B` = Builder
* `C` = Commander
* `D` = Despot

### Leader Cards
`#(Leader)`

### Change of Leadership
`(Old Leader Card)->(New Leader Card)`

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
`(Faction Board){Board Area}{Item State}`
* `Board Area` = If omitted, the item stays in the same area it was.
* `Item State` = The state of the item, either before or after a move. If omitted, item stays in the same state it was.

Examples:
`s$se->d` *Damage an exhausted sword.*
`r+t+s$d->su` *Repair three items.*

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
`{Vagabond Faction}$_(Faction)->(Relationship Status)`
* `Vagabond Faction` = The Vagabond whose relationship is changing (`V` or `V2`). If omitted, it's the current player.
* `Faction` = The faction the relationship is with.
* `Relationship Status` = Where the relationship ends up.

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

### Funds at End of Turn
Use this notation only at the end of the turn. If this is omitted, funds are assumed to be at zero.  
`$_f->(Number)`
* `Number` = The number of funds on the Riverfolk's board.

## Lizard Cult
* `b_f` = Fox garden
* `b_r` = Rabbit garden
* `b_m` = Mouse garden

### Outcast
#### Set the Outcast Suit.
`$_O->(Suit)`

#### Set the Hated Outcast Suit.
`$_HO->(Suit)`

## Underground Duchy
* `b_c` = Citadel
* `b_m` = Market
* `0` = Burrow (Clearing Number)

### Ministers
`#(minister name, all lower case no spaces)`

Ministers are swayed to your faction board, in the notation.

Example: `#duchessofmud->$`

## Corvid Conspiracy

* `t` = Facedown plot
* `t_b` = Bomb plot
* `t_s` = Snare plot
* `t_r` = Raid plot
* `t_e` = Extortion plot

### Exposure
`?P(Token)`  
Success or failure of the guess is conveyed by the actions that follow (give card or remove token).

### Flip Plot
`t(Clearing)^(Plot Token)`
* `Plot Token` = The token the plot is revealed to be.

### Trick
`t(Clearing)<->t(Clearing)`

# Example Turns

Notation below: `Game Notation` *Commentary on the game.*

`Fall, E&P` *The board and deck used.*  
`Pool: CDOPW` *Faction pool to draft from.*  
`Guerric: W`  
`Justin: P`  
`Billy: O`  
`Edu: C`

`//C:t_k->2;w->1+2+3+5+6+7+8+9+10+11+12;b_s->2;b_w->5;b_r->10//` *Marquise sets up Keep in the top right corner.*  
`//O:w->10+11;2w->5;$->3//` *Riverfolk spread out warriors a bit, set all prices to 3.*  
`//P:w->4+8+9//` *Corvids place into the bottom left corner of the board.*  
`//W://` *Woodland Alliance setup is included to indicate they're in the game, but is blank because no actions were taken.*

`//C:3w->O$;B#O$->C;t->2;Zrabbitpartisans;t2->;b_r->6;++;w->6+10;M#C->;t->2;B#C->;t2->;b_s->3;++;#->C//` *Buys a Bird card from Riverfolk, Overwork + 4 actions means two Builds this turn.*  
`//O:3#->O;w$->5;2w$->;t_r->5;w->5;++2;$_h->4//` *Fill up their card shop, put a trade post out. Cards get more expensive.*  
`//P:F#P->;w->1+6+12+8;w1->9;2w9->4;w4->;t->4;#->P//` *One plot goes out.*  
`//W:3w->O$;B#O->W;3B#$->;t->12+11+9;++2;Zmurinebroker;Zh;++2;2#W->$;#->W//` *Lucky 3 Bird Supporters stack gives them lots of options.*

*... game was continued ...*