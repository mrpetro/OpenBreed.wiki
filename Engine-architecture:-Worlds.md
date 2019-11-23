World is a class in engine which consists from **Systems** and **Entities**.

It may represent actual physical world with space, gravity, coordinates and sounds where entities are interacting with each other.

It may be also an abstract world such as HUD (Heads up display) or GUI (Graphical user interface) where each entity is representing part of user interface. Another example of abstract world would be an limbo where entities are going when leaving physical worlds. There could be no gravity and space there.

Generaly world function depends on systems which are running it.