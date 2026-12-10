# Childhood Cancer Clinical Data Commons (C3DC) Explore Dashboard and Cohort Analyzer

## Overview

The C3DC Explore Dashboard in an open-access application which helps researchers find and use deidentified, participant-level clinical data from childhood cancer studies. These data have been harmonized to standard common data elements (CDEs) to facilitate efficient and effective data integration and analysis of participant data across studies. In the C3DC Explore Dashboard users can filter the harmonized data using facets based on properties and values defined in the [C3DC Data Model](https://github.com/CBIIT/c3dc-model). Upon interaction with these filters (Figure 1A), users can review clinical information through visual summaries (Figure 1B) and browse the row-level data in tabs organized by studies and participants as well as diagnosis, treatment, treatment response, survival data, and genetic analysis (Figure 1C) to determine which data sets are applicable to their research questions. Users can then download tabular metadata in the format of CSV or JSON (Figure 1D) or add files to the cart to create a data manifest. Users can also build and manage synthetic cohorts, which can be compared in the C3DC Cohort Analyzer.

![C3DC Explore Dashboard features labeled A through D](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure1.webp)

**Figure 1:** C3DC Explore Dashboard Features

Step-by-step instructions for finding and exporting data are included below.

| Property | Value |
| --- | --- |
| id | overview |
| title | Overview |

## Finding Participants, Studies, Samples, and Files

The CCDI Hub Explore Dashboard provides row-level metadata for CCDI study participants (Explore Participants page) and their data objects (Explore Files) for review with a filtered search, select visualizations, and an exportable table of results. To find and filter information on the C3DC Explore Dashboard:

- Available facets to filter are displayed in the left panel (Figure 2A). On the **Explore Participants** page, faceted filtering may be done by uploading a list of participant IDs (in “DEMOGRAPHICS” Figure 2B), text searches (“DIAGNOSIS,” “DIAGNOSIS ANATOMIC SITE” Figure 2C), numerical sliders for age properties (e.g. “AGE AT DIAGNOSIS”, Figure 2D), or checkbox selections for the remaining properties. You can apply multiple filtering criteria at the same time in a search. You can view and clear your current selection(s) in the query summary above the visualization widgets (Figure 2E).

  ![C3DC Explore Participants facets and query controls labeled A through E](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure2.webp)

  **Figure 2:** Full facet list in C3DC Explore Participants page with highlights of various facet types and query display/clear function

- Filtering your search will update the C3DC Explore Dashboard’s visualizations and the results tables (Figure 3). Please note that for the Diagnosis and Anatomic Site visualizations, only the top 20 values will be displayed when there are > 20 values returned from the faceted filer set. Users can easily switch the visual summaries between pie charts and histograms; each visual summary can be downloaded as a PNG file. Each results table will be updated with information on the studies and participants that meet the filter criteria. Information displayed in each table is described below:

  1. “Participants”: Characteristics of a participant in the Explore Dashboard. Participants belong to a study, and they may have one or more samples, diagnoses, or files associated with them. Participant mappings from the [CCDI Participant Index (CPI)](https://ccdi.cancer.gov/ccdi-participant-index) have a summary of these mappings available from the table, and full mapping details are available by clicking on the adjacent icon.
  2. “Studies”: Studies that are a part of the Explore Dashboard. Participants, diagnosis, samples, and files all belong to a CCDI study.
  3. “Genetic Analysis”: Analysis ID, Gene Symbol(s) of implicated genes, and reported status and significance are part of the genetic analysis summary.
  4. “Samples”: Samples available from participants within the Explore Dashboard. Samples belong to a participant and can be associated with one or more files.

  ![C3DC Explore Participants visualizations and results tables](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure3.webp)

  **Figure 3:** C3DC Explore Participants visualizations and results tables

- Visible columns in each table can be customized by clicking the “View columns” button in the upper righthand corner of the table and selecting or deselecting available columns (Figure 4). Note that some fields cannot be unselected and will always be displayed.

  ![Displayed Columns menu in a C3DC results table](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure4.webp)

  **Figure 4:** Interface for selecting and deselecting columns in table and downloads

- Users can download the contents of the Participants, Studies, Genetic Analyses, and Samples tables by selecting the "Download Data" button under the table tab headers (Figure 5). Users can download filtered data in CSV with high-level metadata or JSON format with comprehensive clinical metadata (including CPI synonyms).

  ![Download Data menu showing CSV and JSON formats](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure5.webp)

  **Figure 5:** Download Data buttons feature two different download formats, CSV or JSON

- Users can show, hide, and copy the URL used to construct your filtered view using the toggle (Show/Hide Query URL) and copy buttons above the visualization widgets (Figure 6).

  ![Toggle, clear query, and copy query URL controls](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure6.webp)

  **Figure 6:** Toggle button, clear and copy query URL features

Switch to **Explore Files** to filter and browse available data in two tabs:

- Files: View individual files and their associated study, participant, and sample metadata.
- Imaging Data: Browse pathology DICOM image series and click “View Pathology Study/Series” in the IDC Histopathology Viewer column to open the series in the Imaging Data Commons (IDC) viewer in a new browser tab.

The Imaging Data table and tab count update with your filters. Each row represents a unique image series (Study UID/Series UID pair), not an individual file. Only series with an available IDC viewer link appear in this tab; pathology DICOM files without a viewer link remain in the Files tab.

| Property | Value |
| --- | --- |
| id | finding-participants-studies-samples-and-files |
| title | Finding Participants, Studies, Samples, and Files |

## Downloading Metadata from the Studies tab

From the CCDI Explore Dashboard, users can download all open metadata for each study from the “Studies” table to further filter data and build cohorts. For instance, additional filtering by diagnosis of interest can generate a set of participants, and the resulting manifest can be uploaded into the CGC. As an example, the following steps explain how to download the metadata for the CCDI Molecular Characterization Initiative:

1. Using the process described above, open the “STUDY” set of filters from the lefthand menu, expand the “Study Name” category, and scroll down to find “Molecular Characterization Initiative.”
2. Select the checkbox corresponding to “Molecular Characterization Initiative” and see the Dashboard reload, filtered for this study’s details.
3. Navigate to “Studies” in the results tables and locate the “Manifest” column.
4. Click the “Download study manifest” icon in the “Manifest” column to download the metadata for this study.
5. Open the resulting file on your local machine to browse the resulting metadata tables.

![Study manifest download icon for the Molecular Characterization Initiative](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure7.webp)

**Figure 7:** Download metadata manifest for a given study

The full study manifest can also be downloaded from the associated Study Details page accessible from the Studies list in the application menu. Links to the CCDI cBioPortal Cancer Data Explorer are also available from this page for studies with related data available through the CCDI cBioPortal.

![C3DC Studies listing and Molecular Characterization Initiative Study Details page](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure8.webp)

**Figure 8:** Studies listing and Study Details page

| Property | Value |
| --- | --- |
| id | downloading-metadata-from-the-studies-tab |
| title | Downloading Metadata from the Studies tab |

## Creating an Exportable File Manifest from the Cart

In addition to the study-specific downloads, users can also export each row-level metadata element based on their selections within the Explore Dashboard. Here’s how to create a manifest file of filtered information on the Explore Dashboard:

1. On the Files tab of the Explore Files view, users can select a row using the checkbox at the start of the row. Multiple rows can be selected within a table, even across pages of the table. Use the checkbox at the top of the checkbox column to select or deselect all rows.
2. After selecting desired rows, add files for that element to the My Files shopping cart by clicking either the “ADD ALL FILTERED FILES” or “ADD SELECTED FILES” button. Note that selection of items in each tab depends on the specific content of that tab. For example, selecting an item in the “Participants” tab means every file associated with a participant will be added to the My Files shopping cart, whereas selecting an item in the “Files” tab will add that single selected file to the cart.
3. To navigate to the shopping cart, select “MY FILES” or the shopping cart icon on the menu bar (Figure 9).

   ![C3DC menu bar with the My Files shopping cart highlighted](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure9.webp)

   **Figure 9:** CCDI Hub menu bar with box highlighting the My Files shopping cart

4. The shopping cart feature enables users to select and manage files. It’s a simple way to keep track of data and files during a session. Selecting the “DOWNLOAD MANIFEST” button from the “AVAILABLE EXPORT OPTIONS” dropdown menu (Figure 10) will produce a comma-separated values (CSV) file manifest of the items within the cart.

   ![My Files page with the Available Export Options menu open](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure10.webp)

   **Figure 10:** The Explore Dashboard Cart page with red box highlighting the “Available Export Options” button

5. Users can then download this manifest file locally or upload it in the CGC (see full user guide for more information). Similarly, users can instead select the “EXPORT TO CANCER GENOMICS CLOUD” button from the “AVAILABLE EXPORT OPTIONS” dropdown menu to load the resulting manifest directly into their CGC account.

Note that the Cart has a maximum capacity of 200,000 files, which may limit the ability to create very large manifests for use in the CGC. Should users need to create a manifest containing more than 200,000 files, they can either create manifests from the cart in batches (containing up to 200,000 files in each batch) or use the comprehensive metadata downloads from the Explore page “Studies” tab to create a manifest that can take all data for a given study into the CGC.

| Property | Value |
| --- | --- |
| id | creating-an-exportable-file-manifest-from-the-cart |
| title | Creating an Exportable File Manifest from the Cart |

## Creating and Managing Cohorts

The Cohort Selector enables users to create a cohort with a size of up to 4,000 participants and to manage up to 20 cohorts. This feature offers flexibility to researchers, allowing them to create cohort groups according to their specific requirements.

![Cohort selection controls above the Explore Participants table](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure11.webp)

**Figure 11:** Cohort Selection features visible on the Explore Participants page > Participants table

Users can do the following:

- Create New Cohort:
  - Users can select participant IDs from the table or choose to add all participants based on the faceted results and create a new cohort.
    - Users can name and describe the cohort for easy reference.
    - A user can add up to 4,000 participants in each cohort.
- Add Participants to Existing Cohort:
  - Select participants and add them to existing cohorts or remove them. Entire cohorts can also be deleted as needed.
- View All Cohort(s): View a list of all created cohorts, making it easier to manage and analyze groups.
  - **Copy Cohort:** Create a copy of an existing cohort and add or remove participants as needed. This action creates a new cohort with the same participants and settings, with “Copy” appended to the cohort name.
  - **Download Selected Cohort:**
    - Download the metadata of selected cohort in one of two formats.
      - Manifest CSV: a list of participant IDs and high-level metadata.
      - Metadata JSON: a JSON file containing all metadata information for the participants in the selected cohort, including CPI synonyms
  - **View Cohort Analyzer:** Navigate to the Cohort Analyzer from the cohort list.

![View of All Cohorts dialog showing two cohorts](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure12.webp)

**Figure 12:** View All Cohorts popup allows users to manage up to 20 cohorts

| Property | Value |
| --- | --- |
| id | creating-and-managing-cohorts |
| title | Creating and Managing Cohorts |

## Cohort Analyzer

The Cohort Analyzer offers a powerful method to explore how various clinical attributes overlap and differ across multiple groups. The Cohort Analyzer is designed to compare up to three cohorts and visualize their intersections through an interactive Venn diagram, corresponding histograms, survival analysis visualizations, and a data table. This feature leverages cohorts created on the Explore Participants page, enabling users to analyze key relationships and distinctions based between datasets effectively. By visualizing the shared and unique data points using a Venn diagram, users can identify common patterns or variations in key clinical variables such as diagnosis, treatment, and participant characteristics.

![C3DC Cohort Analyzer landing page with three example cohorts](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure13.webp)

**Figure 13:** C3DC Cohort Analyzer landing page

Users can toggle comparisons using radio buttons to explore comparisons between participant IDs, diagnoses and treatments. Users may export results in CSV or JSON formats or export cohort selections into the C3DC Explore Dashboard or CCDI Hub Explore Dashboard for additional analysis or to find files associated with cohort.

### Customizable Properties

The radio buttons allow users to select different properties for comparison. The Venn diagram of Participant ID shows the number of participants shared between different sets, while the Venn diagrams of Diagnosis or Treatment display the number of unique values under each category.

### Enhanced Analytical Capabilities

Users will be able to visualize overlaps and unique attributes within each cohort. In addition, users can:

- Investigate specific sections of the Venn diagram to view participant-level details from the corresponding table view.
- Export results, including the data table, histograms, and Venn diagram, for further analysis or integration into other platforms.
- Use advanced filters to refine cohort comparisons, such as narrowing by treatment or specific diagnosis.
- Download results: The cohort results can be downloadable as a CSV with individual high-level metadata or a JSON file with comprehensive metadata, including CPI synonyms.
- Build in Explore Dashboard: Export analyses into a pre-filtered view within the Explore Dashboard for streamlined review and exploration.
- “Add Example Cohorts” button allows user to explore cohort analyzer features easily by adding 3 mock cohorts.

### Cohort Analyzer Tutorial

To start using the Cohort Analyzer, users will first need to select the cohorts they want to analyze. As cohorts are added, the system will automatically keep track of the cohorts on the left side Cohort Selector.

Select the first cohort by clicking the checkbox in the Cohort Selector sidebar. The Venn diagram and table update to display cohort information based on the selected radio button (Participant ID, Diagnosis, or Treatment). By default, histograms for Sex at Birth, Race, and Treatment Outcome, as well as a Kaplan–Meier survival plot with accompanying risk table, are displayed. Users can also click the Add Chart to show an additional histogram for Treatment Type. The corresponding Table View shows the list of participants in the selected Cohort.

![Cohort Analyzer summary and table views with one cohort selected](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure14.webp)

**Figure 14:** One Cohort Selected

Select another cohort in the Cohort Selector to see the results update. This time, if there are common participants between both cohorts, the diagram will show the shared participants in the intersection between the two. Clicking the Diagnosis radio button shows a Venn diagram of unique and shared diagnosis values between two cohorts. In the Table View with none of the Venn diagram selected, it will display all participants and their respective cohort. Selecting part of the Venn diagram will update the table content accordingly. With a section selected, a user can also create an entirely new cohort with these filtered participants by clicking the “Create New Cohort” button in the Table View.

Note that the number in parentheses by the cohort's name in the Venn diagram represents the count of unique records for that radio button selection. The number inside the Venn diagram sections are the count of unique values for that radio button selection. Finally, the count next to a cohort in the Cohort Selection side bar indicates the total participants in the cohort.

![Cohort Analyzer with two cohorts selected](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure15.webp)

**Figure 15:** Two Cohorts Selected

| Property | Value |
| --- | --- |
| id | cohort-analyzer |
| title | Cohort Analyzer |

## Additional Search Features

For users who prefer text searching, the global search bar at the top of each page allows you to enter a query and report all findings in metadata and page text throughout the C3DC application. Search results are categorized as Participant, Studies, Samples, Files, Data Model, or About (Figure 16). Where applicable, you can link from these findings back to the Explore Dashboard or other pages with information relevant to your search.

![C3DC global search results for treatment](https://raw.githubusercontent.com/CBIIT/C3DC_Assets/main/Image/UserGuide/Figure16.webp)

**Figure 16:** Global Search results

| Property | Value |
| --- | --- |
| id | additional-search-features |
| title | Additional Search Features |

## Contact Information

Please direct any questions or requests for further information to the [CCDI mailbox](mailto:NCIChildhoodCancerDataInitiative@mail.nih.gov).

| Property | Value |
| --- | --- |
| id | contact-information |
| title | Contact Information |