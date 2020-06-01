# General notes and guidance
The [Minimum Information about any (x) Sequence (MIxS)](https://gensc.org/mixs/) is a checklist from the [Genomic Standards Consortium](https://gensc.org/mixs/). This checklist features three mandatory fields for environmental description using ENVO classes. 

This guidance is relevant to version 5 of the MIxS checklist, available as an XLSX document, [here](press3.mcs.anl.gov/gensc/files/2020/02/mixs_v5.xlsx)

Field name | Full name | Description | Comments 
---|---|---|---
env_broad_scale | broad-scale environmental context | In this field, report which major environmental system your sample or specimen came from. The systems identified should have a coarse spatial grain, to provide the general environmental context of where the sampling was done (e.g. were you in the desert or a rainforest?). | We recommend using subclasses of ENVO’s biome class: http://purl.obolibrary.org/obo/ENVO_00000428
env_local_scale	| local environmental context | In this field, report the entity or entities which are in your sample or specimen’s local vicinity and which you believe have significant causal influences on your sample or specimen. | Please use terms that are present in ENVO and which are of smaller spatial grain than your entry for env_broad_scale
env_medium | environmental medium | In this field, report which environmental material or materials (pipe separated) immediately surrounded your sample or specimen prior to sampling | Please use one or more subclasses of ENVO’s environmental material class: http://purl.obolibrary.org/obo/ENVO_00010483.


# Format

The valid format includes the term label, followed by a space, and then the term's ID in CURIE format. 

Format (single term) | Format (multiple terms)
---|---
termLabel [termID] | termLabel [termID]\|termLabel [termID]\|termLabel [termID]

Example: single term | Example: multiple terms
---|---
tropical moist broadleaf forest biome [ENVO:01000228] | canopy [ENVO:00000047]\|herb and fern layer [ENVO:01000337]




# Example annotations

Consider a sample of leaf litter taken from the understory of the Amazon rainforest. An appropriate annotation would be:

```
env_broad_scale : tropical moist broadleaf forest biome [ENVO:01000228]
env_local_scale : understory [01000335]
env_medium      : plant matter [ENVO:01001121]
```
If this was a sample of plant matter pooled from several layers of the forest's vegetation, a valid annotation may resemble: 

```
env_broad_scale : tropical moist broadleaf forest biome [ENVO:01000228]
env_local_scale : canopy [ENVO:00000047]|herb and fern layer [ENVO:01000337]|litter layer [ENVO:01000338]|understory [01000335]|shrub layer [ENVO:01000336] 
env_medium      : plant matter [ENVO:01001121]
```

Consider the following annotation for a water sample from a seasonal thermocline in the well-lit waters of the Atlantic Ocean: 
```
env_broad_scale : oceanic epipelagic zone biome [ENVO:01000033]
env_local_scale : seasonal thermocline [ENVO:01000107]
env_medium      : ocean water [ENVO:00002151]
```
 
If one is dealing with larger organisms, multiple env_medium terms may be needed. For example, consider a duck paddling in water:

```
env_medium : pond water [ENVO:00002228]|air [ENVO_00002005]
```

# Requesting new terms

If needed, request new terms on the [ENVO tracker](https://github.com/EnvironmentOntology/envo/issues).
Please include a definition of the new term, citing relevant sources.

# Notes on annotating microscale or microbial samples

Many MIxS users will be working with microbial communities. We offer the following recommendations for these users:

* When filling in the `env_broad_scale` field, it's tempting to assume that macroscale environments do not matter to the microbial assemblage sampled. Nonetheless, we strongly encourage these larger scale systems (e.g. urban biomes or subtropical desert biomes) to be identified, in addition to any smaller scale features. These annotations will be instrumental for leveraging data in global analyses and for microbial biogeography. Keep in mind, users can always include any smaller-scale environments using the multi-term format noted above.
* When filling in the `env_local_scale` field, attempt to add new, more fine-grained information relative to the `env_broad_scale` field. For example, a MIxS entry that includes `env_broad_scale: village biome [ENVO:01000246]` and `env_local_scale: village [ENVO:01000773]` is not as useful as one that includes `env_broad_scale: village biome [ENVO:01000246]` and `env_local_scale: farm [ENVO:00000078]`
