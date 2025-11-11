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

In this section, the command-line utilities of the application are presented. Invoking any of them will cause the application to not start the GUI. In the usage examples below, it is assumed the program file is called `medgraph.jar` on your computer.

## Graph Database Population

Using the keyword **populate** as the first positional argument to the application will cause it to run the graph database population mechanism. This requires a functioning Neo4j database connection.

> [!WARNING]
> Populating the graph database causes the target Neo4j instance to be wiped and overwritten without warning.

The full usage is described below:
```bash
java -jar medgraph.jar populate <path_to_mmi_pharmindex_files> <path_to_neo4j_import_dir> [path_to_amice_dataset]
```

### Examples

Run the database population with stored connection data:
```bash
java -jar medgraph.jar populate /home/john/mmi_pharmindex_data/ /var/lib/neo4j
```

Run the database population with stored connection data and the optional AMIce Stoffbezeichnungen Rohdaten file:
```bash
java -jar medgraph.jar populate /home/john/mmi_pharmindex_data/ /var/lib/neo4j /home/john/Downloads/bezvo.csv
```

Run the database population with manually specified connection data, including password being read from system-in:
```bash
java -jar medgraph.jar populate /home/john/mmi_pharmindex_data/ /var/lib/neo4j -r neo4j://localhost:7687 -u neo4j -pi
```

## FHIR Export

Using the keyword **export-json** or **export-fhir** as the first positional argument to the application will cause it to generate FHIR objects using the Neo4j graph database. This requires a functioning Neo4j database connection.
Depending on the argument used, you export either to JSON files or to a FHIR server.

### To FHIR Server

When exporting to JSON files, you must provide the FHIR server base URL and authentication information (if required).

The full usage is as follows:
```bash
java -jar medgraph.jar export-fhir <url> [-b user:password] [-t token]
```

If the `-b` option is supplied, the client authenticates via HTTP Basic Auth, using the provided username and password. The username may not contain a colon, as the colon is used for separation. The password can contain colons.

If the `-t` option is supplied, the client authenticates by supplying the given token as bearer token.

If neither option is used, the client attempts to access the FHIR server without authentication.
`-t` and `-b` cannot be used together.

### To Files

When exporting to JSON files, you only need to provide the path to which to export.

The full usage is described below:
```bash
java -jar medgraph.jar export-json <export_base_path>
```

### Examples

Upload to a FHIR server under `http://localhost:8080/fhir` without authentication and with stored Neo4j connection data:
```bash
java -jar medgraph.jar export-fhir http://localhost:8080/fhir
```


Upload to a FHIR server under `https://diz.tum.de:800/fhir` using HTTP Basic Auth with manual Neo4j connection data:
```bash
java -jar medgraph.jar export-fhir https://diz.tum.de:800/fhir -b admin:3f887ac266b1 -r neo4j://localhost:7687 -u neo4j -p neo4jPass
```


Export to JSON files under `/home/john/export` with stored connection data:
```bash
java -jar medgraph.jar export-json /home/john/export
```

Export to JSON files under `/home/john/export` with manually specified connection data:
```bash
java -jar medgraph.jar export-json /home/john/export -r neo4j://localhost:7687 -u neo4j -p t0pS3cret
```

# Process Exit Codes
Depending on the circumstances, the application may emit different process exit codes to indicate the outcome of whatever was attempted.
The different exit codes are listed below. Note that these do not apply if the application is used normally via the GUI.

| Exit Code | Meaning |
| -- | -------------- |
| 0  | The operation was executed successfully.
| 1  | An unexpected internal error ocurred. 
| 2  | [unused]
| 3  | The specified command-line parameters could not be parsed successfully, for example because some were not recognized
| 4  | The command-line utility was not invoked in the way dictated by the usage statement. You most likely supplied not enough or too many arguments. |
| 5  | You supplied options which define parts of the database connection information, but not enough! Make sure to always supply a URI, user and password. |
| 6  | The supplied (or locally stored) Neo4j connection URI is invalid. |
| 7  | No Neo4j service is reachable under the supplied (or locally stored) connection URI. |
| 8  | The authentication at the Neo4j service was not successful. Most likely the supplied (or locally stored) user and/or password is incorrect. |
| 9  | You supplied an invalid file path. |
| 10 | The application does not have read/write access to a required file or folder. |
| 11 | An attempt to access persistent storage was unsuccessful. (E.g. because the persistent storage is full) |