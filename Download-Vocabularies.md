**Downloading Vocabulary:**
Athena allows you to download vocabularies in two formats:

1. A full package (earlier called bundle).
2. A Delta package containing the difference between two release versions.

To initiate the download in either format, follow these steps:

1. Navigate to the [download page](https://athena.ohdsi.org/vocabulary/list).
2. Click on the "Download Vocabularies" button.
3. A dialog window will appear:

![Download window](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_vocabularies.png)

Fields:

   a. **Package Name:** Enter the name of the package. This name is useful to mark your downloads in the history. The package name will also be included in the email.

   b. **Version:** Specify the release version to be downloaded.

   c. **Delta from older version:** Check this box if you want to chose a delta package.

   d. **Delta version:** Specify the release version of the legacy version. Most likely, that is the version you are currently running. If you don't know what version that is please look it up in the VOCABULARY table with vocabulary_id='None'. Alternatively, look into CONCEPT_SYNONYM where concept_id=44819096.

## Download a full package

This is the download type most people chose. It will create a de-novo set of vocabulary tables.

![Download window](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_vocabulary_default.png)

- Provide the name of the package.
- Optionally, set the release of the vocabulary version, if you want a legacy version. If you leave it empty, the latest version will be downloaded.

The result archive will contain the following files:

- VOCABULARY.csv
- CONCEPT_ANCESTOR.csv
- CONCEPT_SYNONYM.csv
- CONCEPT_CLASS.csv
- DOMAIN.csv
- DRUG_STRENGTH.csv
- CONCEPT.csv
- CONCEPT_RELATIONSHIP.csv
- RELATIONSHIP.csv

**CSV File Format:**

- File Format: CSV
- Delimiter: TAB
- Headers: Yes
- Columns: The columns are the same as for the represented vocabularies tables

If you select the CPT4 vocabulary, an extra file will be present in the archive due to additional actions required as per the license. This is necessary to complete the vocabulary from your installation, as detailed in the readme.txt file.

- CONCEPT_CPT4.csv
- readme.txt
- cpt.sh
- cpt.bat
- cpt4.jar

## Download a Delta package

![Download window](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_vocabulary_delta.png)

To download the delta vocabulary package:

- Provide the name of the package.
- Provide the legacy vocabulary version. 
- Check the "Delta from Older" checkbox.
- Select the version and delta version for comparison.

**Note:**
Ensure that the delta version is older to avoid validation messages. Follow these guidelines for a smooth download experience.

The result will include the following files:

- delta.sql
- DOMAIN.csv
- VOCABULARY.csv
- CONCEPT_RELATIONSHIP.csv
- CONCEPT_SYNONYM.csv
- DRUG_STRENGTH.csv
- RELATIONSHIP.csv
- CONCEPT_CLASS.csv
- CONCEPT.csv
- CONCEPT_ANCESTOR.csv
- README.md

**delta.sql:** This SQL script updates the vocabulary version, ensuring correct SQL statement order and eliminating the need to disable constraints. Many commands include conditions in the WHERE clause, making the disabling of indexes unnecessary and potentially counterproductive.

**CSV Files:**
These files contain only the differences between the two released versions of vocabularies. Each CSV file follows a specific format with columns representing different attributes in the CDM tables:

1. **Column 1: row_change_type**
    - Describes the type of change (I for Insert, U for Update, D for Delete).

2. **Column 2: attribute_modified**
    - Indicates the attribute that has been modified.

3. **Column 3 to N: Table-specific attributes**
    - Columns holding the attributes relevant to the specific CDM table.

## Download History

Download history contains all bundles available for the user. It also shows the status of each bundle. For example, here, the bundles are not ready yet and have a status of PENDING:

![Download history](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_history.png)

As soon as the bundle is completed, the download and share options (user needs privileges to see the share button) will appear. The user also receives an email with a link for download:

![Download history](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_history_complited.png)
