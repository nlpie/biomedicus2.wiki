## Running a pipeline
### After building from source

Change directory to the distribution directory.

    cd biomedicus-distribution/target/biomedicus-distribution-*/

Either set the BIOMEDICUS_DATA environment variable to where you downloaded and extracted the biomedicus models to, or extract the biomedicus models to a data/ folder in the biomedicus-distribution folder.

    BIOMEDICUS_DATA=path_to_extracted_biomedicus_data

or

    cd biomedicus-distribution/target/biomedicus-distribution-*/
    mkdir data
    cd data
    unzip path-to/biomedicus-data-*.zip

If you choose the second method you will have to re-extract the data zip every time you rebuild BioMedICUS.

Continue from "After downloading".

### After downloading

There is a pipeline included under examples, you can run it with the following command:

    bin/runCPE.sh examples/plaintext/PlainTextCPM_Example.xml

Once it runs, the results will be placed in "examples/plaintext/output".

## Viewing the results

The best way to view XMI documents is with the UIMA Annotation Viewer GUI but their XML contents can also be viewed using the command line, for example:

    xmllint --format examples/plaintext/output/97_100.xmi

