Following version 1.4.0 of BioMedICUS, there are additional options for configuration.

Environment variables
===

BIOMEDICUS_HOME - the biomedicus home directory, determines the default search location for classpath/jars, config, and data, if not otherwise specified. Used to set biomedicus.path.home if it is not specified. The standard BioMedICUS bin scripts will set this to the parent folder of bin.

BIOMEDICUS_CONF - the biomedicus config directory, where the biomedicus.properties file is location that contains runtime settings for BioMedICUS. Used to set biomedicus.path.conf if it is not specified.


Java properties
===

biomedicus.path.home - Java parameter for the BioMedICUS home directory, takes precedence over the environment variable. 

biomedicus.path.conf - the biomedicus config directory, takes precedence over the environment variable. If neither env var or java property is set it will default to the config directory in biomedicus.path.home.


Biomedicus configuration
===

The default configuration of BioMedICUS is located in [biomedicus.path.conf]/biomedicus.properties. It contains various properties responsible for adjusting runtime algorithms and specifying which models to load. Developers are free to add any properties to this file and they will be loaded into the BiomedicusConfiguration singleton class available to injected into processors.