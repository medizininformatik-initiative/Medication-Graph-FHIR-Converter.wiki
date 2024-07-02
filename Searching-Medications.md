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

