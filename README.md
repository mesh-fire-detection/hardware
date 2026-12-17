# Hardware

Printable parts of the Mesh Fire Detection node. Every part has a code, and its
file is named by that code and a version: `E_001.stl` is the first version of
the enclosure base `E`. [PARTS.md](PARTS.md) lists every part with its code,
file and whether it is modeled yet; an empty file is a placeholder.

```
stl/
  enclosure/base/    small case bases: E, EAL, ES, EI …
  enclosure/large/   large case bases: EL, ELAL, ELS …
  lid/               lids: L, LL
  gasket/            gaskets: G, GL, antenna gasket GA
  other/mount/       brackets BA, BAL and buckles BUM, BUF
  other/solar/       solar panels SP, SPL
  other/cutters/     threaded insert cutters IN
  other/rak/         RAK19007 base board, for fit checks
```

## File names

`<CODE>_<VERSION>.stl`: the part's code in capitals, then a three-digit
version. A new version of the same part gets the next number (`E_002.stl`);
a part that fits differently gets a new code.

Enclosure base codes are built from letters, always in this order:

| Letter | Means                                 |
| ------ | ------------------------------------- |
| `E`    | enclosure base, small case            |
| `L`    | large case                            |
| `AL`   | large antenna hole (N-type)           |
| `S`    | open bottom for the particle sensor   |
| `I`    | holes for threaded inserts            |

So `ELALS_001.stl` is the first version of the large base with the large
antenna hole and the sensor opening. Without `L` the case is small; without
`AL` the antenna hole is the small one.

Other parts use the same `L` suffix for the large size:

| Code         | Part                         |
| ------------ | ---------------------------- |
| `L`, `LL`    | lid, large lid               |
| `G`, `GL`    | gasket, large gasket         |
| `GA`         | antenna gasket               |
| `BA`, `BAL`  | bracket, large bracket       |
| `SP`, `SPL`  | solar panel, large panel     |
| `IN`         | threaded insert cutters      |
| `BUM`, `BUF` | buckle, male and female      |

The parts can be seen assembled at https://meshfiredetection.org/assemble.

# TODO
1. Solar panels models
2. STL/CAD RAK enclosure files and links
3. .3mf files
4. CAD files
5. Links for makerworld.com and printable.com
6. Description of models
7. Description of 3d printing settings for models