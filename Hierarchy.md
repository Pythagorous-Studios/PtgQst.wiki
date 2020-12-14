# Current
## Structure
```
Board #Manages all tiles and pieces on itself
 |
 |---Tiles #Are manged directly by Board
 |    |   
 |-----Pieces #Are managed by Board and Tile

```

## Inheritance
```
Board

Tile

Piece

Container

Items
```
# Planned
## Structure
```
Board #Manages all tiles and pieces on itself
 |
 |---Tiles #Are managed directly by Board
 |    |   
 |----|-Pieces #Are managed by Board and Tile
 |    |
 |    |-Container #Managed by their tiles
 |    |   |
 |    |   |- Item #Managed by their Container
 |    |   |   
 |
 |
 |---Players #Are managed directly by Board
 |    |
 |    |-Item #Are also managed by Players, who inherit from Container
```

## Inheritance
```
Board

Tile

Piece
 |
 |-Container #Special pieces with inventories
 |  |
 |  |-Players, inherit from Piece:Exist physically, and Container: Have inventories, but are managed directly by Board

Items
```
