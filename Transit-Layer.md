## Transit Layer Resources

### Current

#### Repo
- https://github.com/hackforla/food-oasis-transit
#### Data Sources
- https://gis.data.ca.gov/
   - [California Transit Routes API explorer](https://gis.data.ca.gov/datasets/dd7cb74665a14859a59b8c31d3bc5a3e_0/api)
   - [California Transit Routes](https://gis.data.ca.gov/datasets/dd7cb74665a14859a59b8c31d3bc5a3e_0/explore?location=33.907397%2C-117.189418%2C10.00) - this dataset requires cleaning before use (see cleaning list). 
     - Cleaning List
       - for lines that don't have transit agencies (something we noticed when we looked at csv), we will need to properly associate them with their transit agency
       - When lines are not properly showing on the map (see [Steps_For_Mapping_County_routes](https://docs.google.com/document/d/1vGS14NRqdGmaplih4nqE2XyyB5FIFmeAXTm0VG3jmL4)) documentation, figure out how we will fix
       - Removing data for lines that do not intersect with LA County to reduce the size of data set
       - identify which transit agencies that appear in [LA_County_Transit_Agencies(5-6-25)](https://docs.google.com/spreadsheets/d/1EmHkqDGPOGXRZR9XASet4FmsdGej3PbKO9zK4ZvjjZ4) are not in the California state data (e.g., Compton Renaissance transit)
     - It contains the following file formats:
       <details><summary>CSV</summary>

       Downloaded CSV file into [California_Transit_Routes_With_County](https://docs.google.com/spreadsheets/d/1CFDxoItRpPe1m4Jml52W5a29_B3ckmXjSa9H3qSg_YI/edit?gid=2043631993#gid=2043631993) on 2025-05-06 (added column L: Manually added Counties). The way the CSV works is that it has "shape_id" s associated with Transit agencies which you can then use to identify which shape files are relevant.  For example

       OBJECTID | org_id | agency | route_id | route_type | route_name | shape_id | n_trips | base64_url | Shape_Length
       -- | -- | -- | -- | -- | -- | -- | -- | -- | --
       245 | recPnGkwdpnr8jmHB | Los Angeles County Metropolitan Transportation Authority | 108-13183 | 3 | MARINA DEL REY - PICO RIVERA VIA SLAUSON AV | 1080450_JUNE24 | 3 | aHR0cHM6Ly9naXRsYWIuY29tL0xBQ01UQS9ndGZzX2J1cy9yYXcvbWFzdGVyL2d0ZnNfYnVzLnppcA== | 0.261591
       </details>
     
     - Shape File
     - GeoJSON
     - KML
     - File Geodatabase
   - [Bus Stop Benches Data](https://geohub.lacity.org/maps/0f77c86999a440178f2be3650d00f7f6)
- Spreadsheet: [LA_County_Transit_Agencies(5-6-25)](https://docs.google.com/spreadsheets/d/1EmHkqDGPOGXRZR9XASet4FmsdGej3PbKO9zK4ZvjjZ4)

#### Data
- [REPLACE with any data uploaded to the repo]

#### Scripts
- [REPLACE with any scripts used]
---
### History
The following is information about FOLA's partnership with CSULB, between 2025-04-04 and 2025-05-19, and the resources that were created during this partnership 

### FOLA & GEOG 482/582 Project

As part of our community partnership, Hack for LA's Food Oasis project partnered with CSULB’s GEOG 482/582 course. Read more about it:
- [Project Overview](https://docs.google.com/document/d/1Th2drRzoLRr9oxQb3cBA02yOiTnoZizFlPlJ7RqcZT8/preview?tab=t.0)
- [Class information](http://catalog.csulb.edu/preview_program.php?catoid=11&poid=5875&hl=%22GEOG+582%22&returnto=search)

#### Resources
- Folders
  - FOLA Shared Google Drive Folder: [GEOG 482/582 - 2025- Q2, Project Work](https://drive.google.com/drive/folders/1McC5scDudg9gQhsrPS66JElFf8PXY9Lj)
- Repo
  - [fola-geog-482-582](https://github.com/hackforla/fola-geog-482-582)
- Forms
  - [Sign Up Form - Edit](https://docs.google.com/forms/d/130Rl9OwbiDys_Agm9TQEVuiEG3W9yRsRo85sMDJWkl8/edit)
  - [Sign Up Form - Responses](https://docs.google.com/spreadsheets/d/17gb4R0d8K-0faaVlmUJLcswfUXDlXH1nOYv1uFGaZSQ/edit)
- Issues Assigned to Student
   - [Create Jupyter Notebook and write Python scripts](https://github.com/hackforla/fola-geog-482-582/issues/22)
   - [Review data set for California Transit Routes](https://github.com/hackforla/fola-geog-482-582/issues/19)
   - [Gather data sets: Bus Routes: Los Angeles County](https://github.com/hackforla/fola-geog-482-582/issues/4)
   - [Prework: Edwin Arguello](https://github.com/hackforla/fola-geog-482-582/issues/14)

- Created By Student
   - [Steps_For_Mapping_County_routes](https://docs.google.com/document/d/1vGS14NRqdGmaplih4nqE2XyyB5FIFmeAXTm0VG3jmL4/edit?usp=drive_link)
   - [California_Transit_Routes_With_County.csv](https://drive.google.com/file/d/1dSpi6qQ-6Yi8RgpE6JmzSkNZ2ZR8ln47/view?usp=drive_link)
   - [Bus_routes&stops.ppkx](https://drive.google.com/file/d/1QQHGGFQhpdW8csda8BSpqzEwuwq07ub4/view?usp=drive_link)
   - Google Colab File: [Data Cleaning Script](https://colab.research.google.com/drive/1hvQMZHdT9YkciPLvxT5f_HRbIOhO7cvv)
This script downloads two Google Sheets as CSVs — one with [LA_County_Transit_Agencies(5-6-25)](https://docs.google.com/spreadsheets/d/1EmHkqDGPOGXRZR9XASet4FmsdGej3PbKO9zK4ZvjjZ4), and one with [California_Transit_Routes_With_County](https://docs.google.com/spreadsheets/d/1CFDxoItRpPe1m4Jml52W5a29_B3ckmXjSa9H3qSg_YI/edit?gid=2043631993#gid=2043631993). It checks each route’s agency name to see if it matches a known agency or city from the LA County list. If it matches, it labels the route as "Los Angeles" in a new County column; otherwise, it labels it "Unknown". Finally, it saves the updated routes to a new CSV file.

- Tutorials/Help
   - [Intro to Data Analysis With Python - Jupyter Notebooks](https://github.com/hackforla/data-science/wiki/Intro-to-Data-Analysis-With-Python#jupyter-notebooks)
   - [ArcGIS: Select features by location](https://pro.arcgis.com/en/pro-app/latest/help/mapping/navigation/select-features-by-location.htm)