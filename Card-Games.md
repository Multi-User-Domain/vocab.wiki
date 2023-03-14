This is a guide on how to use cards in your game using the MUD cards ontology

## mudcard playable specification

If an object has this property it is indicating that it respects the specifications for being used as a playing card in a game. Set it like so:

```turtle
:myCharacter a mudchar:Character ;
    # ...
    mud:implementsSpecification <https://raw.githubusercontent.com/Multi-User-Domain/vocab/main/mudcard.ttl#playableCard> .
```