Note: for installation on a remote server with a GUI, see [[Headless Installation|Headless Installation]]

## Prerequisites

The following 3rd-party tools need to be installed to download, compile and run BioMedICUS:

 1.  Java SE Development Kit 8: [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) or [OpenJDK](http://openjdk.java.net/install/).
 2. OS X or other *nix operating system, Windows is not officially supported, you will need to build [RocksDB](https://github.com/facebook/rocksdb/wiki/Building-on-Windows) and substitute its jar.
3. BioMedICUS currently requires around 2 GB of memory to run using models on disk, 12 GB of memory to completely load models into memory. See [[Performance and memory considerations]].

### Optional Prerequisites (for working with source code)

 1.  Git: [download](http://git-scm.com)
 2.  Maven: [download](http://maven.apache.org)

## Environment Variables

The following environment variables need to be set:

 1. JAVA_HOME: 

    *   On OS X, after installing Java SE Development Kit, you can find the path to the installation by typing this
    command:

        /usr/libexec/java_home

        On linux, the install location will be wherever you extracted Oracle JDK download.

    *   Open the .bash_profile file in your favorite text editor and add the following statement:

        export JAVA_HOME="path-to-java-home-from-previous-step"

    *   Save the .bash_profile, close it and then run the following:

        source .bash_profile

    *   Try 'echo $JAVA_HOME' to make sure the environment is pointing to the right Java version (currently 1.8.0)
    *   ```java -version``` should display something like the following

```
java version "1.8.0_144"
Java(TM) SE Runtime Environment (build 1.8.0_144-b01)
Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)
```
 

## Step 1: Getting BioMedICUS

### Option A [Recommended]: Install prebuilt version of BioMedICUS

Download a "biomedicus-distribution-VERSION-release.zip" file from [https://github.com/nlpie/biomedicus/releases](https://github.com/nlpie/biomedicus/releases).

### Option B: Compile and install from source code

At a command prompt, change directories to where you want to install BioMedICUS, and then enter:

    git clone https://github.com/nlpie/biomedicus.git

Notes: 

*    This clone command will create a subdirectory called 'biomedicus' in the current working directory and create
     a git repository under that subdirectory.
*    You will need to build BioMedICUS after cloning, further instructions on that are located [here](https://github.com/nlpie/biomedicus/wiki/Building-from-source).


## Step 2: Downloading Large Model Files

BioMedICUS requires a corresponding set of data files. There are two options for data models for BioMedICUS.

### Option A: More comprehensive, requires UMLS License
The recommended option for model files for BioMedICUS include SNOMED CT as well as other sources which have a more restricted license agree that prevents us from freely distributing. In order to use these you need to have a UMLS License, which our download site will verify by requiring you to log into the NIH NLM UTS's systems. If you do not have a UMLS Metathesaurus you may obtain one here: [https://uts.nlm.nih.gov/home.html#](https://uts.nlm.nih.gov/home.html#).

#### http://athena.ahc.umn.edu/biomedicus-downloads/

### Option B: Less comprehensive, does not require UMLS License
This option does not contain some sources that the previous option has, but can be freely distributed. It is available on the releases page of our GitHub.

#### https://github.com/nlpie/biomedicus/releases

## Step 3: Extract system and data files

After downloading the above packages you should have two zip files:

- biomedicus-distribution-2.0.0-release.zip (~30mb)

- biomedicus-data-2.0.0-umls-license-required.zip or biomedicus-data-2.0.0-umls.zip (~1.3gb)

Extract the distribution zip, this will be your BioMedICUS installation.

```
unzip -d biomedicus biomedicus-distribution-2.0.0-release.zip
```

Navigate to the biomedicus directory.

```
cd biomedicus
```

Unzip biomedicus-data-* into a data directory in the biomedicus directory.

```
unzip -d data ../biomedicus-data-*.zip
```

Your root biomedicus directory should contain the following files and folders

*Results of ```ls -1```*
```
Dockerfile
LICENSE.txt
NOTICE.txt
README.md
bin
config
data
desc
examples
lib
logs
```

After installation your data directory should contain the following

*Results of ```ls -1```*

```
LICENSE.txt
NOTICE.txt
README.md
UMLS-NOTICE.txt
acronym
acronym-alignment
acronym-orthographic
conceptFilters
concepts
family
measures
normalization
opennlp
sections
semnetwork
sh
spell
stopwords
time
tnt
vocabulary
```

## Configuration

BioMedICUS is configured by files in the "config" folder, the main configuration being the "biomedicusConfiguration.yml" file. More information about configuring BioMedICUS can be found on the [[Configuration|Configuration-and-runtime-environment]] page.

## Launching BioMedICUS Outside of "bin/" Scripts

If you want to launch BioMedICUS without using the scripts in the bin folder, either from an IDE or from terminal, you need to specify the location of the BioMedICUS home directory using the java property -Dbiomedicus.paths.home={path-to-biomedicus}.

## Next Steps

After you have a working release of BioMedICUS, either by downloading a release version or by [[building from source|Building-from-source]], see [[running BioMedICUS|Running-BioMedICUS]] for information on how to run the processing pipeline.