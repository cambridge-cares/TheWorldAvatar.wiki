All codes within The World Avatar project (TWA) should ensure they adequately use logging to record their actions and the occurrences of any warnings/errors. To that end, a common logging approach is presented below. Unless a specialist approach is needed for a particular code base, then it's expected that this approach is followed in all TWA projects.

**Note:** A previous logging framework is present in some older code bases; previously, the `JPSBaseLogger` class within the JPS Base Library was created with the intention that all codes would log through this central location, and that logs were remotely sent to a Servlet running using the `JPS_BASE` project. Whilst this `JPSBaseLogger` class still exists, it is now deprecated and should be avoided wherever possible. The logging Servlet provided by the `JPS_BASE` project is also not currently in use and should be avoided.

# Logging in Java projects

Logging within all Java projects should now be handled via the use of [Log4j2](https://www.journaldev.com/7128/log4j2-example-tutorial-configuration-levels-appenders). Older versions of Log4j and SLF4J are now discouraged.

Log4j2 uses a configuration file to define the destination of logging statements, their format, and the minimum logging level. Two Log4j configuration files have been created for use with TWA Java code bases and can be downloaded from the package repository using Maven. See the [Packages](https://github.com/cambridge-cares/TheWorldAvatar/wiki/Packages) page of the Wiki for details on how to connect to the package repository.

## Adding logging to your code

If you're starting a new Java code base, it's highly suggested that you take a copy of the [example Java agent](https://github.com/cambridge-cares/TheWorldAvatar/tree/develop/Deploy/examples/java_agent). This has already been configured to include the required libraries, download the config files, and contain example logging statements.

If adding (or updating) logging to an existing code base, simply follow the below steps.

1. Add the parent pom to your project, this can be done by including the following snippet to your `pom.xml` file.
