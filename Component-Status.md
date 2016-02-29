| Component               | Method                     | Status      |
| ----------------------- | -------------------------- | ----------- |
| Rtf reader              | N/A                        | production  |
| Tokenization            | ICU Break Iterator         | production  |
| Sentence                | OpenNLP MaxEnt             | production  |
| Normalization           | Dictionary                 | production  |
| Part of Speech Tagging  | TnT                        | production  |
| Acronym Detection       | Dictionary / Probabilistic | testing     |
| Acronym Expansion       | Contextual Sense           | testing     |
| Misspelling Detection   | Dictionary                 | testing     |
| Spell Correction        | Contextual Sense           | testing     |
| Concept detection       | Dictionary                 | production  |
| Concept disambiguation  |                            | design      |
| Negation / Modification | Rule based                 | production  |
| Sections                | Rule based                 | development |
| Social/Family History   |                            | design      |
