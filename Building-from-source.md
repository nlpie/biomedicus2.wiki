## Building BioMedICUS from Source

BioMedICUS uses the Apache Maven build system. To build BioMedICUS, cd into the main source directory and run the following command:

    mvn install

After "mvn install" completes, a biomedicus distribution folder named biomedicus-VERSION-release will be available in biomedicus-distribution/target/.

Configure the path for the biomedicus data folder by either setting the environment variable BIOMEDICUS_DATA or setting the data variable in the biomedicus-distribution/target/biomedicus-VERSION-release/config/biomedicusConfiguration.yml file.

From there, you can follow the examples in [[Running BioMedICUS|Running BioMedICUS]].