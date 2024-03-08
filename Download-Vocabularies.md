**Revised Athena Application Documentation:**

The Athena application provides users with the capability to download vocabularies in two formats:

1. Vocabularies in CSV format.
2. Delta/difference between two chosen versions.

**Downloading Vocabulary:**

To download a vocabulary, follow these steps:

1. Navigate to the download page.
2. Click on the "Download Vocabularies" button.
3. A dialog window will appear:

![Download window](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_vocabularies.png)

Fields:

   a. **Bundle Name:** Enter the name of the bundle. This name is useful to distinguish your downloads in the history. The bundle name will also be included in the email.

   b. **Version:** Specify the release version of the vocabulary to be downloaded.

   c. **Delta from Older Version:** Check this box if you want to generate a delta of the vocabularies in the bundle.

   d. **Delta Version:** Specify the release version of the vocabulary for comparison.

## Download Vocabularies

The default download type is the vocabulary bundle.

![Download window](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_vocabulary_default.png)

- Provide the name of the bundle.
- Optionally, release the vocabulary version. 
   - Note: If the version field is left empty, the latest version will be downloaded.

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

If you select CPT4 vocabularies, an extra file will be present in the archive due to additional actions required to complete data for CPT4 Vocabulary, as detailed in the readme.txtx file.

- CONCEPT_CPT4.csv
- readme.txt
- cpt.sh
- cpt.bat
- cpt4.jar

**CSV File Format:**

- File Format: CSV
- Delimiter: TAB
- Headers: Yes
- Columns: The columns are the same as for the represented vocabularies tables

## Download Delta of Vocabularies

![Download window](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_vocabulary_delta.png)

To download the delta vocabulary bundle:

- Provide the name of the bundle.
- Provide the release vocabulary version. 
- Check the "Delta from Older" checkbox.
- Select the version and delta version for comparison.

**Note:**
Ensure that the delta version is older to avoid validation messages. Follow these guidelines for a smooth download experience.

The result will include the following files:

- **delta.sql:** This SQL script updates the vocabulary version, ensuring correct SQL statement order and eliminating the need to disable constraints. Many commands include conditions in the WHERE clause, making the disabling of indexes unnecessary and potentially counterproductive.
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

![Download history](https://github.com/OHDSI/Athena/blob/WIKI/wiki/download_history_completed.png)