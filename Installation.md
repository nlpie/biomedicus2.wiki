Along with the source code, we also release distribution of all the files required to immediately start running. You can
download this file and appropriate model files at [http://athena.ahc.umn.edu/biomedicus-downloads/](http://athena.ahc.umn.edu/biomedicus-downloads/).

Prerequisites
------------------------------------------------------------------------------------------------------------------------

The following 3rd-party tools need to be installed to download, compile and run BioMedICUS:

 1.  Java SE Development Kit 8: [download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

 2.  Git: [download](http://git-scm.com) \(optional, only required for checking out the project source code\)

 3.  Maven: [download](http://maven.apache.org) \(optional, only required for building the project from source\)

Environment Variables
------------------------------------------------------------------------------------------------------------------------

The following environment variables need to be set:

 1. JAVA_HOME: 

    *   On OS X, after installing Java SE Development Kit, you can find the path to the installation by typing this
    command:

        /usr/libexec/java_home

    *   Open the .bash_profile file in your favorite text editor and add the following statement:

        export JAVA_HOME="path-to-java-home-from-previous-step"

    *   Save the .bash_profile, close it and then run the following:

        source .bash_profile

    *   Try 'echo $JAVA_HOME' to make sure the environment is pointing to the right Java version (currently 1.8.0)
 

Getting BioMedICUS
------------------------------------------------------------------------------------------------------------------------

If you wish to compile BioMedICUS from source, instead of using the prepackaged version above, the following 
instructions are provided.

At a command prompt, change directories to where you want to install BioMedICUS, and then enter:

    git clone https://github.com/nlpie/biomedicus.git

Notes: 

*    FYI: This clone command will create a subdirectory called 'biomedicus' in the current working directory and create
     a git repository under that subdirectory.


Downloading Large Model Files
------------------------------------------------------------------------------------------------------------------------

After having checked out biomedicus from git using the steps above, you will need to download the models file for the
version of biomedicus you are running. You can download the data zip at
[http://athena.ahc.umn.edu/biomedicus-downloads/](http://athena.ahc.umn.edu/biomedicus-downloads/).
There are two options, the first is an open data set which is freely licensed UMLS data, the second zip is a umls data
set which uses SNOMED data and requires you to log in to a NIH UTS account to verify your UMLS Metathesaurus License.
After extracting, set the BIOMEDICUS_JAVA_OPTS java parameter biomedicus.paths.data to the location of the
extracted data. If you are using a release version of BioMedICUS, you may instead set the paths.data configuration
property in config/biomedicusConfiguration.yml to the location of the BioMedICUS data.

    export BIOMEDICUS_JAVA_OPTS=-Dbiomedicus.paths.data=[location of data]