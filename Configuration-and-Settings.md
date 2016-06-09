## Settings configuration file
Settings are primarily defined in the biomedicusConfiguration.yml file located in the config directory of the release, or in the distribution/src/main/resources/config directory in the source code.

Settings from this file are collapse into period separated key paths, i.e.

    concepts:
        phrases.path: concepts/phrases.txt
        norms.path: concepts/norms.txt
        someInt: 1

Gets collapsed to concepts.phrases.path, concepts.norms.path.

Settings that end in ".path" get automatically resolved against the data directory if they are relative paths, otherwise they are used as absolute paths.

## Accessing settings from DocumentProcessors or any injected class
To retrieve a setting from a DocumentProcessor or any other injected class, use an injected variable like so:

    public class ConceptsModel {
        @Inject
        public ConceptsModel(@Setting("concepts.phrases.path") Path phrasesPath,
                             @Setting("concepts.norms.path") Path normsPath,
                             @Setting("concepts.someInt) Integer someInt) {
             // do work with phrasesPath, normsPath, and someInt
        }
    }

The settings are automatically loaded from the configuration file and then injected into the class when it is instantiated.

## Overriding settings per processor
To override a setting, add it to the document processor xml descriptor:
    <configurationParameter>
         <name>concepts.phrases.path</name>
         <description></description>
         <type>String</type>
         <mandatory>true</mandatory>
    </configurationParameter>