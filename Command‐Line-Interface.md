# Overview

Using Command-Line options, it is possible to alter the application's behavior. It is also possible to populate the graph database or do a FHIR export using the command-line only, without invoking the graphical user interface (GUI). This allows you to include the application into your local scripts, for example to automatically schedule an update of the graph database whenever a new version of the MMI Pharmindex is released.

# Options

This section covers general command-line options not tied to a specific program function.

| Option | Long Option         | Description | Note |
| ------ | ------------------- | ----------- | ---- |
| -h     | --help              | Displays information about the command-line parameters                       | |
| -r     | --database-uri      | Specifies the URI of the Neo4j database server to connect to                 | See information on database connection options below. |
| -u     | --database-user     | Specifies the user to authenticate with at the Neo4j database                | See information on database connection options below. |
| -p     | --database-password | Specifies the password to authenticate with at the Neo4j database            | See information on database connection options below. |
| -pi    | --database-passin   | Reads the password to authenticate with at the Neo4j database from system-in | See information on database connection options below; overrides --database-password |

#### Notes on Database Connection Options

The database connection options (-r, -u, -p, -pi) can only be used in conjunction (except that -p or -pi can be omitted in favor of the other one). If no database connection options are used, the application attempts to use locally saved connection options. These are created when connecting via the GUI connection dialog once and choosing to save the password. If no saved connection information is found, the GUI will simply redirect to the connection dialog. However, attempting to invoke a command-line tool which requires a functional connection will fail.

# Command-Line Tools



## Graph Database Population

## FHIR Export

# Process Exit Codes