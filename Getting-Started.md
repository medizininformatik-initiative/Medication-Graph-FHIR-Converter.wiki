You can download the latest release at https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/releases.
The project has been compiled with Java 17, higher versions of Java may or may not be supported. I didn't test that yet.

For the program to function, a running Neo4j instance is required. You need to setup Neo4j separately, consult their own guides to learn how to do this.

When ready, execute the Jarfile using the corresponding JRE, and ideally you'll see this:
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/28ff6976-5151-46a7-8694-ad0c264d0fa2)

Here, you need to enter the Neo4j connection information for the database you want to use. When pressing **OK**, a connection attempt is made and only if it is successful, the program will redirect to the main menu. Otherwise, an error is displayed.

> [!TIP]
> You can pass the parameters *-dburi*, *-dbuser* and *-dbpassword* followed by their respective value to override the default values for these fields. If you supplied enough information for a successful connection, the connection dialog on startup is skipped automatically.

The main menu looks like this:

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/4cd19826-c169-4231-99e4-6e13d52832b9)

There are four features:
- **Populate Database** assists you in setting up the knowledge graph using the MMI Pharmindex data
- **Search Database** forwards you to the search algorithm UI, where you can search for products in the knowledge graph
- **Export FHIR Instances** leads to a dialog which allows you to generate the FHIR *Medication*, *Substance* and *Organization* instances for the products and substances present in the knowledge graph.
- **Configure Database Connection** sends you back to the connection setup dialog.

Since this is necessary before everything else, we start with "Populate Database":
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/2605fddf-2184-4be0-b051-a77081c9af3b)

Given the MMI Pharmindex data is not bundled with the program, you need to specify a path where the raw data files are accessible. (I.e. the folder where the files **CATALOGENTRY.CSV**, **ITEM.CSV**, **MOLECULE.CSV**, etc. reside in). Also, you need to specify the path to the Neo4j import directory. This location depends on your Neo4j installation. More info can be found in the [Neo4j Docs](https://neo4j.com/docs/operations-manual/current/configuration/file-locations/#neo4j-import).
**Ensure the program has read access to the MMI Pharmindex files as well as write access to the Neo4j import directory.**

Then, click on **Run import**.
At the bottom of the dialog, you can then see the progress of the import. Once it's complete, a corresponding message will pop up there. The import should only take a few minutes, depending on your hardware. Afterwards, the Neo4j database is ready for use.

Note: The import has been tested with version 1.36 of the MMI PharmIndex. It should work fine with other versions, as long as the relevant file and column names have not changed.

Another Note: Sometimes, the import fails during the creation of package nodes because the Neo4j drives exceeds its memory capacity. [This issue is known](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/issues/1), but is yet to be addressed.