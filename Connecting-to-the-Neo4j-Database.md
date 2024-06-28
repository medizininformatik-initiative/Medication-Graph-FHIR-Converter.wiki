When starting the application for the first time, you should see this window:
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/0f51582b-0318-4325-ac3c-4b6b9cb61660)
You can also go to that window at any other time by using the "Configure Database Connection" button in the main menu.

Here, you need to enter the Neo4j connection information for the database you want to use. When pressing **OK**, a connection attempt is made and only if it is successful, the program will redirect to the main menu. Otherwise, an error is displayed.

> [!NOTE]
> The default Connection URI and User should be correct if you installed Neo4j locally and did not fiddle with the settings. The password is whatever password you provided during the first time you used the Neo4j browser. If you did fiddle with the Neo4j settings or use a different Neo4j setup, I assume you know what you are doing.

The program will locally save you connection data so you don't have to input it every time. This includes your password, unless you uncheck the *Save password* checkbox.

If you have trouble connecting to the database, please refer to the [Troubleshooting Guide](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Troubleshooting-the-Neo4j-Connection)

Once you are in the main menu, you have access to the remaining functions of the applications. The first thing to do is to set up the graph database this tool relies on, which is explained in the [next section](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Populating-the-Database).