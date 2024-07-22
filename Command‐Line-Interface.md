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
| -pi    | --database-passin   | Reads the password to authenticate with at the Neo4j database from system-in | See information on database connection options below; overrides *--database-password* |

#### Notes on Database Connection Options

The database connection options (-r, -u, -p, -pi) can only be used in conjunction (except that -p or -pi can be omitted in favor of the other one). If no database connection options are used, the application attempts to use locally saved connection options. These are created when connecting via the GUI connection dialog once and choosing to save the password. If no saved connection information is found, the GUI will simply redirect to the connection dialog. However, attempting to invoke a command-line tool which requires a functional connection will fail.

# Command-Line Tools

In this section, the command-line utilities of the application are presented. Invoking any of them will cause the application to not start the GUI. In the usage examples below, the part `java -jar application.jar` (or whichever name you decided to assign to the Jarfile) at the beginning is omitted.

## Graph Database Population

Using the keyword **populate** as the first positional argument to the application will cause it to run the graph database population mechanism. This requires a functioning Neo4j database connection.

> [!WARNING]
> Populating the Graph Database causes the target Neo4j instance to be wiped and overwritten without warning.

The full usage is described below:
`populate <path_to_mmi_pharmindex_files> <path_to_neo4j_import_dir> [path_to_amice_dataset]`

### Examples:

Run the database population with stored connection data:
`populate /home/john/mmi_pharmindex_data/ /var/lib/neo4j`

Run the database population with stored connection data and the optional AMIce Stoffbezeichnungen Rohdaten file:
`populate /home/john/mmi_pharmindex_data/ /var/lib/neo4j /home/john/downloads.bezvo.csv`

Run the database population with manually specified connection data, including password being read from system-in:
`populate /home/john/mmi_pharmindex_data/ /var/lib/neo4j -r neo4j://localhost:7687 -u neo4j -pi`

## FHIR Export

# Process Exit Codes