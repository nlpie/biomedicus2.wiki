| Component               | Method                     | Status      | Default pipeline
| ----------------------- | -------------------------- | ----------- | ------------------
| Rtf reader              | N/A                        | production  | N/A
| Tokenization            | Rule-based                 | production  | yes
| Sentence                | OpenNLP MaxEnt             | production  | yes
| Normalization           | Dictionary                 | production  | yes
| Part of Speech Tagging  | TnT / HMM                  | production  | yes
| Constituency Parsing    | OpenNLP MaxEnt bottom-up   | production  | no
|                         | Stanford                   | production  | no
| Dependency Parsing      | Google parser              | production  | no
|                         | Stanford                   | production  | no
| Acronym Detection       | Dictionary / Probabilistic | production  | yes
| Acronym Expansion       | Contextual Sense           | production  | yes
| Misspelling Detection   | Dictionary                 | testing     | yes
| Spell Correction        | Contextual Sense           | testing     | yes
| Concept detection       | Dictionary                 | production  | yes
| Concept disambiguation  |                            | design      | N/A
| Negation / Modification | Contextual Rule-based      | production  | yes
| Sections                | Rule based                 | development | yes
| Social/Family History   | Rule based                 | development | no (requires parser)
