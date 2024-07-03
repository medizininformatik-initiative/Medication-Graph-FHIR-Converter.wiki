# General information

The troubleshooting guide provides solutions to typical problems that may arise while using the application. Use the sidebar to select the topic (below the Troubleshooting page) you are having problems with.

If you are unable to find a solution to your problem, feel free to contact me ([markus.budeus@tum.de](mailto:markus.budeus@tum.de)) or [open an issue](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/issues/new).

# Running the Application

In this section, typical issues that may arise when attempting to start the application and possible solutions.

### The release contains no *.exe* file

This is on purpose. Applications written in Java (like this one) produce no .exe file. Try starting the program using the *.jar* file.

### When attempting to open the *.jar*-file, a dialog is displayed asking which program to open the file with

Ensure you have a Java Runtime Environment (version 21 or higher) installed. If that is the case and problem occurs regardless, your system PATH variable is probably set incorrectly. You can ask your favorite search engine how to "add Java to PATH" to find a guide on how to fix this issue. For example, for Windows 11, you can use [this](https://www.xda-developers.com/how-set-java-path-windows-11/) guide. (You can skip the steps 6 and 7 there, they are only relevant if you want to create Java programs yourself.)

### When attempting to open the *.jar*-file, nothing happens.

This likely means the program immediately crashes on startup. Ensure the Java version installed on your machine is Java 21 or higher.

# Connecting to the Neo4j Database
If you are able to start the program, but cannot set up a database connection in the corresponding dialog, this section provides some guidance.
First off, look at the problem shown in the bottom left after you've clicked on *Test connection*.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/fd2d7d9e-02e2-400f-9121-c3d2f254a4b8)

You may encounter one of the following errors:

| Displayed Error | Solution |
| --------------- | -------- |
| The given connection URI is invalid! | The Connection URI given in the topmost text field is not recognized. It should look something like `neo4j://localhost:7687`. Check this text field for spelling errors. |
| No Neo4j Service is reachable at the given URI. | Ensure the given Connection URI is correct. If it is, look at the [Issues with the Neo4j Service](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Troubleshooting#Issues-with-the-Neo4j-Service) |

# Populating the Graph Database

# Creating the FHIR Objects

# Special problems

## Issues with the Neo4j Service