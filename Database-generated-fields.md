## Field Metadata

Jump to sections:
[Identifier](#identifier), [When](#when), [What](#what), [Who](#who), [Where](#where), [Observation details](#observation-details), [Collection data](#collection-data), [Notes](#notes)

Jump to fields: 

### Identifier
#### `IDNUM`
| |`IDNUM`|
| -------------  |-------------|
| **Definition** ||
| **Comments**   |     |
| **Examples**   | |
| **Data type**   | |


### What
#### `MCODE`
|           |    `MCODE`      |
| -------------  |-------------|
| **Definition** | 8 character ‘Museum Code’ (1 to 4 = genus, 5 to 8 = sp+ssp) |
| **Comments**   |       |
| **Examples**   |  |
| **Data type**   | TEXT |
| **Length limit**   | 8 |
| **Internal or external use**   | Internal use |
| **Internal use required**   | No. automatically generated in FM |


#### `NNAME`
|           |     `NNAME`     |
| -------------  |-------------|
| **Definition** | ACCDC use. scientific name of taxon given by reference |
| **Comments**   | Nature Serve Specifications:
Genus + species (+ ssp. or var.), without authors; italics not necessary.|
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   | No. This gets Inherited in FM from the observation’s ELCODE|

