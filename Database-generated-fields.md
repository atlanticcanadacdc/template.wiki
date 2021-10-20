Jump to sections:
[Identifier](#identifier), [When](#when), [What](#what), [Who](#who), [Where](#where), [Observation details](#observation-details), [Collection data](#collection-data), [Notes](#notes)

Jump to fields: 

## Identifier
### `IDNUM`
| |`IDNUM`|
| -------------  |-------------|
| **Definition** ||
| **Comments**   |     |
| **Examples**   | |
| **Data type**   | |


## What
### `MCODE`
|           |    `MCODE`      |
| -------------  |-------------|
| **Definition** | 8 character ‘Museum Code’ (1 to 4 = genus, 5 to 8 = sp+ssp) |
| **Comments**   |       |
| **Examples**   |  |
| **Data type**   | TEXT |
| **Length limit**   | 8 |
| **Internal or external use**   | Internal use |
| **Internal use required**   | No. automatically generated in FM |


### `NNAME {SCNAME}`
|           |     `NNAME {SCNAME}`     |
| -------------  |-------------|
| **Definition** | ACCDC use. scientific name of taxon given by reference |
| **Comments**   | Nature Serve Specifications:
Genus + species (+ ssp. or var.), without authors; italics not necessary.|
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   | No. This gets Inherited in FM from the observation’s ELCODE|

### `COMNAME`
|           |     `COMNAME`     |
| -------------  |-------------|
| **Definition** | English common name |
| **Comments**   | Nature Serve Specifications|
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   | No. This gets Inherited in FM from the observation’s ELCODE|

### `NOMCOMMUN`
|           |     `NOMCOMMUN`     |
| -------------  |-------------|
| **Definition** | French common name |
| **Comments**   | Nature Serve Specifications. Accents...|
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   |No. This gets Inherited in FM from the observation’s ELCODE|

## Where
### `SUBNAT`
|           |     `SUBNAT`     |
| -------------  |-------------|
| **Definition** | Province|
| **Comments**   | Nature Serve Specifications. Accents...|
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | 2 |
| **Internal or external use**   | Internal use |
| **Internal use required**   |No. This gets added to record by data manager with script (based on coordinates)…but required if checking whether ELCODE-PR exists in EST|

## Observation details
### Accuracy/Quality Attributes
#### `CONFEATYPE`
|           |     `CONFEATYPE`     |
| -------------  |-------------|
| **Definition** | Conceptual Feature Type. Geometry representing the observation|
| **Comments**   | |
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   |No. Added by Data Manager|

#### `LOCUNCTYPE`
|           |     `LOCUNCTYPE`     |
| -------------  |-------------|
| **Definition** | Location Uncertainty Type. "Areal - Delimited" = contained within a specified landscape feature.|
| **Comments**   |{Negligible, Areal - Estimated, Areal – Delimited, Linear}
 
When LOCUNCM <=15 = Negligible
When LOCUNCM >15 = Areal – Estimated |
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   |No. Added by Data Manager|

#### `REPRACCU`
|           |     `REPRACCU`     |
| -------------  |-------------|
| **Definition** | |
| **Comments**   |{very high, high, medium, low, very low}
 
Under 15 m = very high
16-56 m = high
57-399 m = medium
400-2800 m = low
2800+ m = very low
 |
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   |No. Added by Data Manager|

#### `CONFCOMP`
|           |     `CONFCOMP`     |
| -------------  |-------------|
| **Definition** | |
| **Comments**   | {unknown} is the only value we use.|
| **Examples**   | |
| **Data type**   | TEXT |
| **Internal or external use**   | Internal use |
| **Internal use required**   |No. Added by Data Manager|

### Environmental Attributes
#### `GENDESC`
|           |     `GENDESC`     |
| -------------  |-------------|
| **Definition** | Compiled General Description data|
| **Comments**   | compiled from Habitat, ecology (3 entries), LocUseCls (2011), SOILcode (added to all recs) |
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | 255 |
| **Internal or external use**   | Internal use |
| **Internal use required**   |No. |

### Reference Attributes
#### `RUID`
|           |     `RUID`     |
| -------------  |-------------|
| **Definition** | |
| **Comments**   | a unique ID to help trace back to the source record as follows:
ID_BESTSOURCE_LOAD DATE, using the formula:
=B2&"_"&AI2&"_LOADDATE"
 where:
- ID is any ID the record originally came with. If the provided IDs are not unique or the data didn't come with any identifier I add another column called [line], then just give each record a sequential identifier then use that in the formula above. Concatenating this info makes the RUID unique across all datasets in the database (mostly) which helps when needing to check records
- LOADDATE is the day it gets loaded (yymmdd)
 |
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | 255 |
| **Internal or external use**   | Internal use |
| **Internal use required**   |Yes. Added by Data Manager |