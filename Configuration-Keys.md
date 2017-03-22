| Key | Description | Default Value | Type |
|-----|-------------|---------------|------|
| vocabulary.db.path  | Location of the vocabulary database | vocabulary.db | Path |
| vocabulary.inMemory | If yes load entire vocabulary into memory, otherwise use disk based database with cache | yes | Boolean |
| tnt.trigram.path | Location of the POS tagger trigram model | tnt/trigram.yml | Path |
| tnt.word.path | Location of the POS tagger word models | tnt/words/ | Path |
| tnt.beam.threshold  | Discard answers that are log base 10 of this number less probable than the most probable answer at every iteration. | 2.0 | Double |
