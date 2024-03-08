### Download Vocabulary Functionality - Athena Application Documentation

**Introduction:**

The Athena application provides users with the ability to download vocabularies in two distinct formats: 
1. The complete vocabulary in CSV format.
2. The delta/difference between two chosen versions.

**Downloading Vocabulary:**

To download a vocabulary, follow these steps:

1. Navigate to the download page.
2. Click on the "Download Vocabularies" button.
3. A dialog window will appear with the following fields:

   a. **Name Bundle:** Enter the name of the prepared bundle containing all vocabularies.
   
   b. **Version:** Specify the version of the vocabulary to be downloaded.
   
   c. **Delta from Older Version:** Check this box if you want to generate a delta of the vocabularies in the bundle.
   
   d. **Delta Version:** Specify the version of the vocabulary for comparison. Note that the delta version should be older; otherwise, a validation message will be displayed.

**Complete Vocabulary Bundle:**

The default download type is the complete vocabulary bundle. Provide the name of the bundle, and optionally, release the vocabulary version. If the version field is left empty, the latest version will be downloaded.

The result archive will contain the following files:

- CSV file with tab delimiter, including headers and data.

For CPT4 vocabulary, additional files will be present in the archive.

**Delta Vocabulary Bundle:**

To download the delta vocabulary bundle:

1. Check the "Delta from Older" checkbox.
2. Select the version for comparison.

The result will include the following files:

1. **delta.sql file:** This SQL script updates the vocabulary version. It is designed to ensure that all SQL statements follow the correct order, eliminating the need to disable constraints. Many commands include conditions in the WHERE clause, making the disabling of indexes unnecessary and potentially counterproductive.
   
2. **CSV files:** These files contain only the differences between the two released versions of vocabularies.

Ensure that the delta version is older to avoid validation messages. Follow these guidelines for a smooth download experience.