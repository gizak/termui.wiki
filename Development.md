## Development Manual

_For the happiness of programmer, termui tries to keep things simple. While there's dumb way and there's smart way. termui now is trying to be smart out of its dumbness ;)_

### Dependencies

termui depends (heavily) on [termbox](https://github.com/nsf/termbox-go). termbox does all the low-level heavy lifting, it also well defined how to present a cell and how to handle events. termui benefits a lot from it.

### Terminal cells
A cell in terminal is a single length character space with assigned foreground colour, background colour and a rune as its content. With knowing that, it is basically turn terminal displaying into a grid filling game (think of crossword).

Modern terminal can display unicode character. Unicode is the core of this ascii-art like magic, bet you will be surprised by its capacity and the possibilities it gives us.  

### Widgets
W.I.P.

### Define your own widget
`Bufferer` interface defines the renderable objects in termui, which returns a sequence of `Point`. `Point` contains everything that displaying needed, including position, colours and character.

`termui.Render(bs ...Bufferer)` is the only way to get things rendered. It works very straight forward, collects all Bufferer's returning value and then iterates each `Point` to put it on the right spot on screen. It's up to you how and when to call `termui.Render`, just be aware of that it is not a threat-safe function.

Defining a custom widget then becomes very simple, as long as it is implements `Bufferer` interface (not the case in grid layout, see [Layout]()).

### Caveat
Please be warned that termui evolves fast, and some breaking changes may be introduced, so in order to keep you projects away from any unwanted features, it's better to keep an eye on the progress.;)