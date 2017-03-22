1.5.0
-----

A large number of updates. 
- Acronym detection.
- Concept detection updates, including use of norm vector based model and use of acronym expansions.
- Rtf parsing fixes.
- Type system updates.
- Rule based modification detection (historical, probable, negated) speed improvements.

Documentation and Wiki pages are very much works-in-progress, but I expect to make a lot of progress in July on this specifically.

Developer changes:
- Introduction of a new generic "Annotations"/"Features"/"Labels" system, work on the nomenclature / apis for this is ongoing and major changes may be made.
- Tighter integration and use of Guice for providing dependencies to Document Processors.

Models containing SNOMED CT and other restricted UMLS sources are available for UMLS licensees [here](http://athena.ahc.umn.edu/biomedicus-downloads/).
