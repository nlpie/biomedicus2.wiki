BioMedICUS has a number of components that can be run either from using a disk based model (faster startup, lower memory, slower runtime), or from using a memory based model (slower startup, higher memory, faster runtime).

Each one is controlled by a configuration parameter in config/biomedicusConfiguration.yml. For more on configuration see [[Configuration|Configuration-and-runtime-environment]] 

Below is some cursory data we collected on in-memory vs on-disk models. Document size and JVM Garbage Collector behavior can cause these to vary. 

### Vocabulary

Configuration parameter: vocabulary.inMemory

|                      | In Memory | On Disk |
|----------------------|-----------|---------|
| Startup time         | 4.3 sec   | 2 sec   |
| Heap overhead        | ~ 100 mb  | -       |
| Per document runtime |  0.205 sec (entire system) | 0.21 sec (entire system)  |

Because the vocabulary model is used throughout the entire system it is difficult to lock down how much exactly this affects runtime.

### TnT part of speech tagger

Configuration parameter: tnt.word.inMemory

|                      | In Memory | On Disk |
|----------------------|-----------|---------|
| Startup time         | 8.3 sec   | 2 sec  |
| Heap overhead        | ~ 500 mb  | -       |
| Per document runtime | 0.008 sec | 0.085 sec |

### Normalizer

Configuration parameter: normalization.inMemory

|                      | In Memory | On Disk |
|----------------------|-----------|---------|
| Startup time         | 0.4 sec   | 0.2 sec |
| Heap overhead        | ~ 0 mb    | -       |
| Per document runtime | 0.005 sec | 0.005 sec |

### Acronyms

Configuration parameter: acronym.senseMap.inMemory

|                      | In Memory | On Disk |
|----------------------|-----------|---------|
| Startup time         | 1 min 54 sec | 3.3 sec |
| Heap overhead        | ~ 8 gb    |         |
| Per document runtime | 0.006 sec | 0.3 sec |

### Concepts

Configuration parameter: concepts.inMemory

|                      | In Memory | On Disk |
|----------------------|-----------|---------|
| Startup time         | 26 sec    | 0.9 sec |
| Heap overhead        | ~ 3 gb    |         |
| Per document runtime | 0.018 sec | 0.069 sec |

## Recommendations

If you are looking for some extra performance and are running 1000+ documents, consider stating by putting the part of speech tagger and concepts dictionaries into memory. That should still fit in 8 GB of heap space (-Xmx8g).

If you have enough memory, also consider placing the Acronym sense vectors in memory, this will bring the requirements up to around 13 GB of heap space.