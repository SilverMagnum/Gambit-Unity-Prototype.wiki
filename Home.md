Welcome to the Gambit-Unity-Prototype wiki!

_What is the Gambit System?_
The Gambit System is an AI priority list of actions. It is inspired from Final Fantasy 12 and follows the same style, but will be entirely new code.

_How does it work?_
Every entity in a game will have an AI attached to it. This AI has a priority list of actions (gambits in FF12) with prerequisite conditions that need to be met (if [tank] [health] [<] [50%] then [heal] [tank]). Each action can be ordered by priority (always heal the tank to 50%, then buff the DPS). There is a required default action every entity must make and this is automatically last in the priority list (that way, the entity this AI is attached to is always able to do something).

_What are the goals of this implementation?_
Ideally, this system will be great for developing AI and for players in game, where programming ally units is applicable. There will be an interface for developing the priority list of an AI, then saving that list to be used by code. In most instances, where programmable allies isn't applicable, when starting a new game, the list will only need to be loaded once when spawning an AI. In games where the player can interact with the Gambit interface, the list should be reloaded within entities every time their priority list is edited. I'm not sure at what level this should be done on. That's a future goal though.