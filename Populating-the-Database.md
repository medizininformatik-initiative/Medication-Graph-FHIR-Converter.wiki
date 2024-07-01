The populate the graph database required by this tool, use the button **Populate Database** in the main menu, which will redirect you to the corresponding dialog:
![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/73f282c1-1179-48c1-ac4f-274d82e9f217)

Given the MMI Pharmindex data is not bundled with the program, you need to specify a path where the raw data files are accessible. (I.e. the folder where the files **CATALOGENTRY.CSV**, **ITEM.CSV**, **MOLECULE.CSV**, etc. reside in). Also, you need to specify the path to the Neo4j import directory. This location depends on your Neo4j installation. More info can be found in the [Neo4j Docs](https://neo4j.com/docs/operations-manual/current/configuration/file-locations/#neo4j-import).
**Ensure the program has read access to the MMI Pharmindex files as well as write access to the Neo4j import directory.**

Optionally, you can also provide the raw data file for the Bfarm's *AMIce Stoffbezeichnungen Rohdaten* database, which can be downloaded [here](https://www.bfarm.de/DE/Arzneimittel/Arzneimittelinformationen/Arzneimittel-recherchieren/Stoffbezeichnungen/_node.html). Please note you must unzip the downloaded file and only provide the path to the *.csv*-file therein, not to the *.zip*-file.
Providing this file adds additional CAS Registry Numbers and known synonyms of pharmaceutical substances to the database. This in turn allows the additional CAS codes to be present in the exported FHIR instances and gives the search algorithm the ability to find substances via the synonyms provided by this data source.

> [!WARNING]
> Running the import completely wipes the target database before commencing the write. Please make sure to use a separate database just for this tool to avoid interfering with other Neo4j database you may use.

When you are ready, click on **Run import**.
At the bottom of the dialog, you can then see the progress of the import. The entire operation should take roughly one minute, but this heavily depends on the Neo4j instance you are using and the hardware involved. Once the import is complete, a corresponding message will pop up at the bottom of this dialog. At this point, the Neo4j database is ready for use.

Refer to the [Troubleshooting Guide](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Troubleshooting-the-Database-Population) if any errors pop up while trying to import the data.

> [!NOTE]
> The import has been tested with version 1.36 of the MMI Pharmindex. It should work fine with other versions, as long as the relevant file and column names have not changed.