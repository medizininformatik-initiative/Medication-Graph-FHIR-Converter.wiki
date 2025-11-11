Here you can find information on how to get my tool up and running. 

# Installing Neo4j

The tool relies on a **Neo4j 5** graph database to organize the medication data. You can set it up in whatever way you like, but the simplest option is to install Neo4j locally. You can download the self-managed database system from the [Neo4j Deployment Center](https://neo4j.com/deployment-center/).
Using the Community Edition of Neo4j is fine, just make sure you are using Neo4j 5.x.

Follow the instructions to install the application and log into the Neo4j browser once to set your password. At this point, you should see something similar to this in your web browser:
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/535c8f71-abad-4aed-b186-a2e99320c7f8)

At this point, you are ready to use the tool. You don't need to keep the Neo4j browser open for the tool to work.

# Running the Application

You need a Java Runtime Environment Version 21 or later to run the application.
Then, you can download the latest release [here](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/releases).
Unpack the downloaded *.zip*-File and start the program by double-clicking the *.jar*-File inside. If Java is installed correctly, this will open the User interface. If the program does not start, refer to the [Troubleshooting Guide](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Troubleshooting#running-the-application).

# Connecting to the Neo4j Database

When starting the application for the first time, you should see this window:
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/0f51582b-0318-4325-ac3c-4b6b9cb61660)
You can also go to that window at any other time by using the "Configure Database Connection" button in the main menu.

Here, you need to enter the Neo4j connection information for the database you want to use. When pressing **OK**, a connection attempt is made and only if it is successful, the program will redirect to the main menu. Otherwise, an error is displayed.

> [!NOTE]
> The default Connection URI and User should be correct if you installed Neo4j locally and did not fiddle with the settings. The password is whatever password you provided during the first time you used the Neo4j browser. If you did fiddle with the Neo4j settings or use a different Neo4j setup, I assume you know what you are doing.

The program will locally save you connection data so you don't have to input it every time. This includes your password, unless you uncheck the *Save password* checkbox.

If you have trouble connecting to the database, please refer to the [Troubleshooting Guide](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Troubleshooting#connecting-to-the-neo4j-database)

Once you are in the main menu, you have access to the remaining functions of the applications. The first thing to do is to set up the graph database this tool relies on, which is explained in the next section.

# Populating the Database

The populate the graph database required by this tool, use the button **Populate Database** in the main menu, which will redirect you to the corresponding dialog:
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/73f282c1-1179-48c1-ac4f-274d82e9f217)

Given the MMI Pharmindex data is not bundled with the program, you need to specify a path where the raw data files are accessible. (I.e. the folder where the files **CATALOGENTRY.CSV**, **ITEM.CSV**, **MOLECULE.CSV**, etc. reside in). Also, you need to specify the path to the Neo4j import directory. This location depends on your Neo4j installation. More info can be found in the [Neo4j Docs](https://neo4j.com/docs/operations-manual/current/configuration/file-locations/#neo4j-import).
**Ensure the program has read access to the MMI Pharmindex files as well as write access to the Neo4j import directory.**

Optionally, you can also provide the raw data file for the Bfarm's *AMIce Stoffbezeichnungen Rohdaten* database, which can be downloaded [here](https://www.bfarm.de/DE/Arzneimittel/Arzneimittelinformationen/Arzneimittel-recherchieren/Stoffbezeichnungen/_node.html). Please note you must unzip the downloaded file and only provide the path to the *.csv*-file therein, not to the *.zip*-file.
Providing this file adds additional CAS Registry Numbers and known synonyms of pharmaceutical substances to the database. This in turn allows the additional CAS codes to be present in the exported FHIR instances and gives the search algorithm the ability to find substances via the synonyms provided by this data source.

> [!WARNING]
> Running the import completely wipes the target database before commencing the write. Please make sure to use a separate database just for this tool to avoid interfering with other Neo4j database instances you may use.

When you are ready, click on **Run import**.
At the bottom of the dialog, you can then see the progress of the import. The entire operation should take roughly one minute, but this heavily depends on the Neo4j instance you are using and the hardware involved. Once the import is complete, a corresponding message will pop up at the bottom of this dialog. At this point, the Neo4j database is ready for use.

Refer to the [Troubleshooting Guide](/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Troubleshooting#populating-the-graph-database) if any errors pop up while trying to import the data.

> [!NOTE]
> The import has been tested with version 1.36 of the MMI Pharmindex. It should work fine with other versions, as long as the relevant file and column names have not changed.

# Creating the FHIR Objects

> [!IMPORTANT]
> Creating FHIR Objects only works after you have populated the Neo4j database. Otherwise the export will not generate any files.

## Export to FHIR Server

If you want to create **FHIR** *Medication*, *Substance* and *Organization* objects, you can use the button **Upload MMI CDS FHIR Resources to FHIR Server** in the main menu to get to the corresponding dialog. There, you need to specify the base URL of your target FHIR server.

Once you've done that, you have three different upload buttons. One for uploading without any authentication, one to use HTTP Basic Auth and one for authenticating with a Bearer Token. Depending on the method used, you may need to supply authentication information of some form.

<img width="1196" height="638" alt="Screenshot From 2025-11-11 16-19-34" src="https://github.com/user-attachments/assets/abdee4f2-9c9f-4219-8e46-1d986f57c2a0" />

Once you hit **Export**, the application queries the graph database, creates the FHIR objects, and uploads them to your target FHIR server. Any resources generated by earlier uploads will be overwritten, since the logical FHIR IDs do not change.

## Export to Files

It's also possible to export the **FHIR** resources as JSON files. For that, use the button **Export to JSON MMI CDS FHIR Resources** in the main menu to get to the corresponding dialog. There, you need to specify an output directory into which to write the generated objects.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/c317b0a6-75c6-401b-a2ab-30ab0a7c6bf3)

Once you hit **Export**, the application queries the graph database and creates the FHIR objects. Note that creating the *Medication* objects takes by far the longest, as these encompass the largest number of objects.
Once the export is complete, you should find three folders inside your selected output directory, one for each type of FHIR resource.

More information on the generated resources can be found [here](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Exported-FHIR-Objects-Description).

# Searching Medications

When you want to find matching products for a medication identifier found in clinical documentation, you can use the **Search for Medications** button in the main menu. You are directed to the following dialog:

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/4e030ce1-acad-416e-9714-3b3da3edeae4)

Here, you can enter whatever medication identifier you want to resolve into the query in the top left. Then, click **Parse**.
The program will then try to identify different elements within your search query, like dosages, dose form indications or substance names.
The resolved elements are then shown in the top right of the screen.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/705ee364-8289-4165-9ce7-e2603122a1f0)

The program will also color dose forms and dosages it found in your query in a corresponding color. If you get an unexpected result, you can click on it to view an indication of how this result was obtained. In the above example, clicking on *DL-Lysin-2-acetoxybenzoat (1:1)* shows the following dialog:
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/91a3d64d-f104-4eda-be59-9b3dc10b6898)

As seen in the dialog, *ASPIRIN DL-LYSINE* is a known identifier for this substance, which is why it was found via the keyword *Aspirin* in the raw query.

> [!NOTE]
> As of July 2024, the dialog displaying how results were obtained is a rather experimental feature. The exact mechanisms behind the results are not always clearly illustrated or easily understandable.

If you are satisfied with the way your query is interpreted, click on **Search** to search for matching products. Otherwise, you can modify your query and parse it again. You can also click on the **Advanced...** button, which will show separate text fields allowing you to specify input for the different parts of the structured query. In the example below, *Aspirin* is used in the "Product name" text field, which prevents the application from interpreting it as a substance name.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/be371630-b598-4e59-8159-961d609c335e)

After you've clicked on **Search**, the program searches for matching products and displays them as a list on the bottom of the dialog. By clicking onto a specific product, you can expand it to view additional information.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/b81e9f40-40bc-408a-ba46-e64aee57c5e9)

The additional information contains information about the dose forms of the drugs assigned to this product, each drug's ingredients, the product's MMI id and a PZN. You can use the MMI id to find the corresponding FHIR object in the export, as it is part of the file name assigned to the corresponding object.

By clicking on **More info**, you can once again view more detailed information on how the respective product was resolved by the program.