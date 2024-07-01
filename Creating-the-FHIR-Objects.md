> [!IMPORTANT]
> Creating FHIR Objects only works after you have populated the Neo4j database. Otherwise the export will not generate any files. How you can populate the database is explained [here](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Populating-the-Database).

If you want to create **FHIR** *Medication*, *Substance* and *Organization* objects, you can use the button **Export to MMI CDS FHIR Instances** in the main menu to get to the corresponding dialog. There, you need to specify an output directory into which to write the generated objects.

![image](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/assets/28727778/c317b0a6-75c6-401b-a2ab-30ab0a7c6bf3)

Once you hit **Export**, the application queries the graph database and creates the FHIR objects. Note that creating the *Medication* objects takes by far the longest, as these encompass the largest number of objects.
When the export is done, you should find 3 folders inside your selected output directory, one for each FHIR resource.

> [!NOTE]
> More information on the generated files can be found [here](https://github.com/medizininformatik-initiative/Medication-Graph-FHIR-Converter/wiki/Exported-FHIR-Objects-Description).