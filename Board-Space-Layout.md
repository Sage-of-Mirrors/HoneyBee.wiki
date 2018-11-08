The data for **board space layouts** is stored in the archives for each board, along with the board's model data. The data consists of the number of spaces followed by an array of space data.

| Offset |  Length  |    Name     |
|--------|----------|-------------|
|  0x00  | 4        | Space count |
|  0x04  | Variable | Space data  |

# Space data

Each space contains a variety of data, including a transform (position/rotation/scale), the space type, and the number of links the space has to other spaces on the board.

| Offset | Length | Name |
|--------|--------|------|
|  0x00  |   12   | Position |
|  0x0C  |   12   | Rotation |
|  0x18  |   12   | Scale    |
|  0x24  |   2    | ?        |
|  0x26  |   2    | ?        |
|  0x28  |   2    | Space type |
|  0x2A  |   2    | Link count |
|  0x2C  |   2 * link count | Link indices |

## Space types

### Mario Party 5

| Type | Name |
|------|------|
|  0   | Invisible |
|  1   | Blue |
|  2   | Red  |
|  3   | Bowser |
|  4   | Event space |
|  5   | Star space |
|  6   | Invisible (Map shows event space) |
|  7   | VS space |
|  8   | DK space |

## Links

Spaces are linked together by indices. If a space only has one link, the games will automatically move a character to the space pointed to by the link. If there are more links, the games will display arrows to allow the user to select which path to take.
