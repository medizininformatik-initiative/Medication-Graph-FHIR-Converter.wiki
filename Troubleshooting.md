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
Another possible cause is that the jarfile is incompatible with your operating system. This is sadly caused by the used UI framework and a better solution is currently being searched for. See the [respective issue](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/issues/29).

# Connecting to the Neo4j Database
If you are able to start the program, but cannot set up a database connection in the corresponding dialog, this section provides some guidance.
First off, look at the problem shown in the bottom left after you've clicked on *Test connection*.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/fd2d7d9e-02e2-400f-9121-c3d2f254a4b8)

You may encounter one of the following errors:

| Displayed Error | Solution |
| --------------- | -------- |
| The given connection URI is invalid! | The Connection URI given in the topmost text field is not recognized. It should look something like `neo4j://localhost:7687`. Check this text field for spelling errors. |
| Authentication failed! | The username and/or password you provided for the Neo4j instance are incorrect. Recheck the username and password. |
| No Neo4j Service is reachable at the given URI. | Ensure the given Connection URI is correct. If it is, look at the [Issues with the Neo4j Service](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Troubleshooting#issues-with-the-neo4j-service) section. |
| Connection test underway... | This should only be visible for a short time. If you can see this message for more than a few seconds, please check your internet connection is working. |

# Populating the Graph Database

If you encounter an issue while attempting to populate the graph database, the error displayed on the UI will provide a general hint on what went wrong.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/38e7a408-5eae-45b6-9b83-1ca9e9c9f826)


| Error Message | Solution |
| ------------- | -------- |
| The given directory with the MMI Pharmindex data does not exist! | Please ensure the path you provided to the MMI Pharmindex raw data is correct. |
| The path given as MMI Pharmindex data directory does not point to a directory! | Please ensure the path you provided to the MMI Pharmindex raw data is correct. |
| The given Neo4j import directory does not exist! | Please ensure the path your provided as Neo4j import directory is correct. |
| The given Neo4j import directory is not a directory! | Please ensure the path your provided as Neo4j import directory is correct. |
| Could not find the file [...] in the MMI Pharmindex data directory! | Please ensure the path your provided for the MMI Pharmindex points to the directory which directly contains the Pharmindex CSV files, including the one given in the error message. |
| Access denied: [...] | Ensure you have write access to the folder you provided as Neo4j import directory. Re-run the application with administrator privileges if required. |
| Could not perform discovery for database '[...]'. No routing server available. | Please go back to the connection settings dialog and verify your Neo4j connection details are correct. |
| Cannot load from URL 'file:///amice_stoffbezeichnungen_utf8.csv' [...] | Please ensure the path you provided for the "AMIce Stoffbezeichnungen Rohdaten" file is correct. Furthermore, ensure it **does not** point to the *.zip*-file you can download from the BfArM website! Rather, unpack the *.zip*-file and point to the *.csv*-file inside. |
| Cannot load from URL 'file://mmi_pharmindex/[...] | Please ensure the Neo4j import directory you have selected is the correct one for your operating system. You can find more details in the [Neo4j Docs](https://neo4j.com/docs/operations-manual/current/configuration/file-locations#neo4j-import). |
| The allocation of an extra 2.0 MiB would use more than the limit [...] | You need to increase the amount of memory available to Neo4j. See the section [Neo4j queries are running out of memory](#neo4j-queries-are-running-out-of-memory). |

# Creating the FHIR Objects

If an error occurs when attempting to create FHIR instances, look at the displayed error message for more information.
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/e54459e1-b980-472f-be2e-6fa83dccaa42)


| Error Message | Solution |
| ------------- | -------- |
| Could not perform discovery for database '[...]'. No routing server available. | Please go back to the connection settings dialog and verify your Neo4j connection details are correct. |
| Failed to write output files. Ensure you have write permissions for the provided output path. | Ensure you have write permissions for the export output directory you specified. If necessary, run the program with administrator privileges. |

If any other error message occurs, your graph database may be damaged. Try running the graph db population mechanism again.

If the export is successful, but the generated directories are empty, the graph database probably contains no data. Try running the graph db population mechanism again.

# Searching Medications

This section provides solutions for typical problems that occur when searching for medications.

As of now, there is only one typical problem:
If the search never produces any results, you may have forgotten to populate the graph database. Try running the graph db population mechanism again in that case.

# Special problems

## Issues with the Neo4j Service

If you encounter the error "No Neo4j Service is reachable at the given URI." in the connection dialog and have checked the Connection URI is correct, this section provides further options for identifying and solving the problem. Choose the section below based on whether you have installed Neo4j locally (as explained in the "Getting Started" section of the wiki) or are using a remote location.

### Local Neo4j installation

For more extensive help, consult the [Neo4j installation guide](https://neo4j.com/docs/operations-manual/current/installation/) and ensure you have followed the steps described there. Below I describe the solution only for the most likely issue.

Please select your OS:

<details>
  <summary>Windows</summary>
  
  - Hit the Windows key on your keyboard, write "**services.msc**". This should suggest the Services app. Start the Services app *with administrator privileges*.
  - Search for a service whose name starts with **Neo4j**.
  - If no such service exists, your problem is different than the one to which I describe the solution here. Please refer to the Neo4j installation guide linked above.
  - Right-click on the service and start it. Now, connecting should work fine.
  - You can additionally right-click the service and open its preferences. There, set it to start automatically to avoid this problem in the future.
</details>

<details>
  <summary>Linux</summary>
  
  - Run `systemctl start neo4j`.
</details>

<details>
  <summary>Mac</summary>

  - I have no idea how Mac works, sorry. Please refer to the Neo4j installation guide linked above.
</details>

### Remote Neo4j installation

Ensure the Neo4j instance at the remote location is running.
- In a cloud, this may mean starting the node.
- If it's on a server you control, ensure the process is running there.
- If it's on a server you do not control, please contact the responsible IT department

If the service is running but you still cannot connect, it might be a firewall issue. Please contact your IT department.

## Neo4j queries are running out of memory

If Neo4j exceeds its memory thresholds while executing queries, you can allocate more memory to it. For this, locate the *neo4j.conf* configuration file. It's location depends on the operating system Neo4j is installed on, but can be looked up [here]( https://neo4j.com/docs/operations-manual/current/configuration/file-locations/#neo4j-config).

By default, Neo4j uses 70% of the available heap space as transaction memory limit. 3GB of heap space should be sufficient for all operations of this application.
To set the heap space limit, locate and update the following properties:
```properties
server.memory.heap.initial_size=3000m
server.memory.heap.max_size=3000m
```
Optionally, you can additionally set the memory limit for transactions using `dbms.memory.transaction.total.max`.