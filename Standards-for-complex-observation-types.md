# Absence Data/Negative Data 
**Note: this standard is in progress**
 
## Temporary solution

## Field standards
| Field Name|AC CDC Standards and Notes|Examples|
| -------------  |-------------|-------------|
| `NAMEtemp`   |  `Genus species [ABSENT]`<br/>If the observation is tied to an existing record:`Genus species [ABSENT; old record IDNUM]`| <br/>`Platanthera hookeri [ABSENT; old record 625173]`   |
| `OBDESC`  | If the observation is tied to an existing record, enter this text in the existing record OBDESC field:<br/>`[site searched by observer on OBDATE but species not seen. DM_INITIALS DATE_OBDESC_NOTE_ADDED]`|`[site searched by Don McLelland on 2021 06 19 but species not seen. JEP 2021 09 20]`|



# Bird Observations - non-eBird Data
**Note: this standard is in progress**

_e.g., point counts, incidental observations_
 
**Case 1. True location of bird:**
_Coordinates _– location of bird
[`Locuncm`] - the estimated magnitude of error in the coordinates assigned to the true location (i.e., error in GPS + error in correctly plotting position)
[`NOTEloc`] – “coordinates are location of bird”
 
**Case 2. Bird detected within some distance of a known location (e.g., point count survey)**
_Coordinates _– location of a survey station
[`Locuncm`] - the estimated distance of the bird from the survey station
[`NOTEloc`] – “coordinates are location from which bird was observed, not the location of bird” – or – “coordinates are of survey station”
 
 

# Ecological Communities
**Note: this standard is in progress**
| Field Name|Description|Required?|
| -------------  |-------------|-------------|
|`ELCODE` |If the observation pertains to a defined community (i.e., one with an ELCODE) use the ELCODE field|ACTION: add Neily established community types, generating an ELCODE for each (*-NS)|
|`NAMEtemp` | If the observation does not pertain to a defined community put in the NAMEtemp field the prefix [COMMUNITY] followed by scientific names of the dominant stratum and minimal description (CSB 160524)    | Example: [COMMUNITY] Picea mariana8 - Abies balsamea1 - Picea rubens1 upland/swamp forest|
|`obDESC` | age and condition of the community | Example: 75 year old forest, mesic to wet swamp|
| `obASSP`  | Additional associated species preferably in order of abundance within a plant layer (from subcanopy, shrub/sapling, understory, moss/lichen on ground | Example: Nemopanthus mucronatus; Gaylussacia baccata (70% tall shrub cover); Kalmia angustifolia; Pteridium aquilinum var. latiusculum; Cornus canadensis; Ledum groenlandicum; Pleurozium schreberi; Sphagnum sp|

 
Examples.
 
1. Ecological community that does not have an ELCODE:
`NAMEtemp` = `[COMMUNITY]` – Picea nigra shrub swamp
`obASSP` = Carex trisperma, osmunda cinnamomea
`obDESC` = `<blank>`, or, `75 year old forest, mesic to wet swamp`
 
2. Old forest:
- use community-assoc fields
- and flag as `IsOLDFOREST` = 1
 
# Other Features
_Non-taxa and non-ecological community natural and anthropogenic features_

| Field Name  | Description  |  Required? | Data Type  | Domain  | Length  |
|---|---|---|---|---|---|
| `OTHERfeature`  | keyword of any kind chosen from standard list (e.g., geology, landform, forestry,gypsum, karst, cave, old forest) so consistent and searchable (replaces OTHERfeature and OTHERfeatureTYPE fields)  | No  | Text  |   |   |
| `OBDESC`  | for a more detailed description if present (replaces OTHERfeatureNOTE field)  | No  |  Text |   |   |
| `isOLDFOREST`  | Whether the location is an old forest stand; <br/>**If no species information is available: **record old forest information using the OTHERfeature fields <br/>**If species information is available:** record the ecological community (see section above), describing old forest conditions in [`obDESC`] and entering 1 in the [`isOLDFOREST`] field |  No | number  | `0`, `1`  |   |
 
## Examples
 
1. Gypsum, karst
`OTHERfeature` = gypsum or karst
`OBDESC` = `<description of feature>`

 2. clearcut
`OTHERfeature` = clearcut
`OBDESC` = ~5 year old clearcut with regenerating red maple
 
### `OTHERfeature` vs `COMMUNITY`
- natural features can for the most part be fit into a [`COMMUNITY`], even features without significant vegetation, e.g., granitic cliff
- multi-species congregations, e.g., important shorebird areas (which would receive an `ELCODE` and S-rank)(NatureServe standards available for this, maybe vague)(BC, ON)

### `OTHERfeature` vs observation record
- use species record whenever possible, e.g., beaver pond, beaver dam

# Online Databases
_E.g., iNaturalist, Facebook, Bug Guide, eBird, Moth Photographers Group_

## iNaturalist


## eBird - IN PROGRESS
