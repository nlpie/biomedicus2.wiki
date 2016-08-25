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