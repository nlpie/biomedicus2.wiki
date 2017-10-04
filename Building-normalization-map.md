### Prerequisites

The normalizer model requires one dependency, a file in the format of the SPECIALIST LEIXCON's LRAGR file. You can download the latest version of the SPECIALIST Lexicon here: https://lexsrv3.nlm.nih.gov/Specialist/Home/index.html

### Running

To train the model run the following command from the BioMedICUS home directory

    bin/runClass.sh edu.umn.biomedicus.normalization.NormalizerModelBuilder \
    -l [path-to-lragr-file] [output-path-of-model]