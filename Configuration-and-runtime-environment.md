# Configuration

## System Paths
Using the default scripts provided in bin doesn't require any configuration, but users are able to customize settings for running Biomedicus classes from an IDE or using java directly.

### Config Directory
The config directory contains configuration files for Biomedicus, and is set with the following precedence:

1. The java property (passed as an option on launch) "-Dbiomedicus.paths.conf="
2. The system environment variable "BIOMEDICUS_CONF"
3. __Default__: the config directory in the home directory.

### Data Directory
The data directory contains the large data models for biomedicus and is set with the following precedence:

1. The java property (passed as an option on launch) "-Dbiomedicus.paths.data="
2. The system environment variable "BIOMEDICUS_DATA"
3. In the "biomedicusConfiguration.yml" file in the config directory.
4. __Default__: the data directory in the home directory.

### Home directory
The home directory is automatically set by the launch scripts. It only needs to be set manually if the config directory or data directory are not set manually. The options for setting manually are:

1. The java property (passed as an option on launch) "-Dbiomedicus.paths.home="
2. The system environment variable "BIOMEDICUS_HOME"
3. In the "biomedicusConfiguration.yml" file in the config directory.
4. __Default__: the parent directory of the directory an included bin script is located in.

## System Configuration
The system is configured using the "biomedicusConfiguration.yml" file in the config directory.

# Logging

### Configuring Logging

Biomedicus uses log4j2 as the logging backend. See https://logging.apache.org/log4j/2.x/manual/configuration.html.

### Log Levels

* ERROR - A critical error, causing the complete failure of processing one or more documents
* WARNING - An exceptional state while processing, from which the system can recover, that may affect system performance. Usually caused by resources failure of some kind. The expectation is that the user needs to see this message and attempt to reconcile its cause.
* INFO - A normal logging message showing the status of the system. Should occur a constant number of times per system run. Examples are a model finishing loading or a pipeline starting running.
* DEBUG - A more detailed logging message, status messages with the granularity of once per document or higher.
* TRACE - The most detailed logging level, status messages that happen more than once per document.

### Configuring

By default BioMedICUS uses the configuration in logs/logging.xml. It will also accept a -Xlog4j.configurationFile system property leading to a log4j2 configuration file.