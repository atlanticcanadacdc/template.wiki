Jump to sections:
[Identifier](#identifier), [When](#when), [What](#what), [Who](#who), [Where](#where), [Observation details](#observation-details), [Environmental attributes](#Environmental-Attributes), [`Notes`](#Notes)

Jump to fields: 
[`IDNUM`](#IDNUM), [`MCODE`](#MCODE), [`GNAME`](#GNAME), [`NNAME {SCINAME}`](#nname-sciname), [`COMNAME`](#COMNAME), [`NOMCOMMUN`](#NOMCOMMUN), [`SUBNAT`](#SUBNAT), [`CONFEATYPE`](#CONFEATYPE), [`LOCUNCTYPE`](#LOCUNCTYPE), [`REPRACCU`](#REPRACCU), [`CONFCOMP`](#CONFCOMP), [`GENDESC`](#GENDESC), [`GENCOM`](#GENCOM)

# Identifier
## `IDNUM`
| |`IDNUM`|
| -------------  |-------------|
| **Definition** ||
| **Comments**   |     |
| **Examples**   | |
| **Data type**   | |
| **Length limit**   | |
| **Internal or external use**   |Internal use only |
| **Required field**   | |


# What
## `MCODE`
|           |    `MCODE`      |
| -------------  |-------------|
| **Definition** | 8 character ‘Museum Code’ (1 to 4 = genus, 5 to 8 = sp+ssp) |
| **Comments**   |       |
| **Examples**   |  |
| **Data type**   | TEXT |
| **Length limit**   | 8 |
| **Internal or external use**   | Internal use only |
| **Required field**   | No. Automatically generated in FM |

## `GNAME`
| |`GNAME`|
| -------------  |-------------|
| **Definition** |Nature Serve name|
| **Comments**   |     |
| **Examples**   | |
| **Data type**   | |
| **Length limit**   | |
| **Internal or external use**   | |
| **Required field**  | |

## `NNAME {SCINAME}`
|           |     `NNAME {SCINAME}`     |
| -------------  |-------------|
| **Definition** | ACCDC use. Scientific name of taxon given by reference |
| **Comments**   | Nature Serve Specifications:
Genus + species (+ ssp. or var.), without authors; italics not necessary.|
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | |
| **Internal or external use**   |  Internal use only |
| **Required field**   | No. This gets Inherited in FM from the observation’s ELCODE|

## `COMNAME`
|           |     `COMNAME`     |
| -------------  |-------------|
| **Definition** | English common name |
| **Comments**   | Nature Serve Specifications|
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | |
| **Internal or external use**   |  Internal use only |
| **Required field**   | No. This gets Inherited in FM from the observation’s ELCODE|

## `NOMCOMMUN`
|           |     `NOMCOMMUN`     |
| -------------  |-------------|
| **Definition** | French common name |
| **Comments**   | Nature Serve Specifications. Accents...|
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | |
| **Internal or external use**   | Internal use only  |
| **Required field**  |No. This gets Inherited in FM from the observation’s ELCODE|

# Where
## `SUBNAT`
|           |     `SUBNAT`     |
| -------------  |-------------|
| **Definition** | Province|
| **Comments**   | |
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | 2 |
| **Internal or external use**   |  Internal use only  |
| **Required field**  |No. This gets added to record by data manager with script (based on coordinates)…but required if checking whether ELCODE-PR exists in EST|

# Observation details
## Accuracy/Quality Attributes
### `CONFEATYPE`
|           |     `CONFEATYPE`     |
| -------------  |-------------|
| **Definition** | Conceptual Feature Type. Geometry representing the observation|
| **Comments**   | |
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | |
| **Internal or external use**   |  Internal use only  |
| **Required field**   |No. Added by Data Manager|

### `LOCUNCTYPE`
|           |     `LOCUNCTYPE`     |
| -------------  |-------------|
| **Definition** | Location Uncertainty Type. "Areal - Delimited" = contained within a specified landscape feature.|
| **Comments**   |{`Negligible`, `Areal - Estimated`, `Areal – Delimited`, `Linear`} <br/>When LOCUNCM <=15 = Negligible <br/>When LOCUNCM >15 = Areal – Estimated |
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | |
| **Internal or external use**   |  Internal use only |
| **Required field**  |No. Added by Data Manager|

### `REPRACCU`
|           |     `REPRACCU`     |
| -------------  |-------------|
| **Definition** | |
| **Comments**   |{`very high`, `high`, `medium`, `low`, `very low`} <br />Under 15 m = very high <br />16-56 m = high<br /> 57-399 m = medium <br />400-2800 m = low <br />2800+ m = very low|
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | |
| **Internal or external use**   |  Internal use only  |
| **Required field**  |No. Added by Data Manager|

### `CONFCOMP`
|           |     `CONFCOMP`     |
| -------------  |-------------|
| **Definition** | |
| **Comments**   | {`unknown`} is the only value we use.|
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | |
| **Internal or external use**   |  Internal use only  |
| **Required field**  |No. Added by Data Manager|

## Environmental Attributes
### `GENDESC`
|           |     `GENDESC`     |
| -------------  |-------------|
| **Definition** | Compiled General Description data|
| **Comments**   | compiled from Habitat, ecology (3 entries), LocUseCls (2011), SOILcode (added to all recs) |
| **Examples**   | |
| **Data type**   | TEXT |
| **Length limit**   | 255 |
| **Internal or external use**   | Internal use only  |
| **Required field**   |No. |

## Notes
### `GENCOM`
| |`GENCOM`|
| -------------  |-------------|
| **Definition** |Compiled General comments data|
| **Comments**   |Compiled from `NOTETAX, NOTELOC, NOTE1, NOTE2, NOTE3`     |
| **Examples**   | |
| **Data type**   |TEXT |
| **Length limit**   |255 |
| **Data validation restrictions**   | |
| **Internal or external use**   |Internal use only|
| **Required field**   | No. automatically generated in FM|
