### Log Levels

* ERROR - A critical error, causing the complete failure of processing one or more documents
* WARNING - An exceptional state while processing, from which the system can recover, that may affect system performance. Usually caused by resources failure of some kind. The expectation is that the user needs to see this message and attempt to reconcile its cause.
* INFO - A normal logging message showing the status of the system. Should occur a constant number of times per system run. Examples are a model finishing loading or a pipeline starting running.
* DEBUG - A more detailed logging message, status messages with the granularity of once per document or higher.
* TRACE - The most detailed logging level, status messages that happen more than once per document.

### Using the logger

Logging is done using slf4j. In order to added a logger add the following to your class:

    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;

    public class AClass {
        private static final Logger LOGGER = LoggerFactory.getLogger(AClass.class);
    
    }


By default, in the BioMedICUS release, this is bound to a log4j2 implementation and configured using the logs/logging.xml file.