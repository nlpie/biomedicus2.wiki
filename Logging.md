Logging is done using slf4j. In order to added a logger add the following to your class:

    import org.slf4j.Logger;
    import org.slf4j.LoggerFactory;

    public class AClass {
        private static final Logger LOGGER = LoggerFactory.getLogger(AClass.class);
    
    }


By default, in the BioMedICUS release, this is bound to a log4j2 implementation and configured using the logs/logging.xml file.