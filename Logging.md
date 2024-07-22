# Logging

By default, the application logs all messages at **INFO** level and above both to *system-out* as well as *logs/* folder created in the working directory the application is running in.

If you want to override the logging behavior, you can provide a custom Log4j2 XML configuration via a command line parameter. To do so, add the command-line parameter `-Dlog4j2.configurationFile=path/to/yourconfig.xml` *before* the `-jar` parameter when invoking the program.

You can either create your own configuration file or adapt the application's [default configuration](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/blob/main/composeApp/src/desktopMain/resources/log4j2.xml). For details on the configuration you can refer to the [Log4j2 manual](https://logging.apache.org/log4j/2.x/manual/configuration.html).