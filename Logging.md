Logging is done using Log4j2. In order to added a logger add the following to your class:

    import org.apache.logging.log4j.LogManager;
    import org.apache.logging.log4j.Logger;

    public class AClass {
        private static final Logger LOGGER = LogManager.getLogger();
    
    }

Then if you edit the file biomedicus-core/src/main/resources/log4j2.xml you can add additional loggers or log levels.