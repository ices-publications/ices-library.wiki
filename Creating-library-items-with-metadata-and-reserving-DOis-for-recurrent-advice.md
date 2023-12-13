## Prepare the metadata
1. **In December/January:** check with Advice department (supporting officers) about the 'draft advice overview' for the year - this will contain the metadata needed to create all the sheets for the coming year.
2. When the 'draft advice overview 2024' excel file has ready, copy a link to it on sharepoint.
3. Open a new Excel sheet, under the **Data tab** navigate to **Get data** and then down to **Launch Power Query Editor**.
4. In **New query** choose New source > Other sources > Web, then paste the URL to the excel file in there. Choose the correct tab (Overview 2024). You might need authorisation: use your work Windows credentials.
5. When the data appears, on the left hand side right-click the table you are working on ('Overview 2024') and go down to **Advanced Editor**. Clear the contents.
6. Paste the M code [located here](https://github.com/ices-publications/ices-library/blob/73aebdba781b7390f4df97acc9d5d72006425dec/power%20query%20for%20advice%20sheet%20metadata) into the text book and click Done. 
7. We should be let with just the columns we need for import: 
* stock-code
* ecoregion
* title
* common-name
* latin-name
* valid-for
8. **Close and load** the query. Check the pub-date column, the date format needs to be yyyy-mm-dd (if no exact date given, add 1st of the month).
9. Save as a **csv file**.

## Prepare and run the requests on Postman
1. Download the [advice sheet collection](https://github.com/ices-publications/ices-library/blob/73aebdba781b7390f4df97acc9d5d72006425dec/Advice%20sheets.postman_collection.json) json file from this repo.
2. In Postman (desktop app), navigate to the _Advice sheets_ collection.
3. Double-check authorisation is set up, and under **Body > raw** the text between {{symbols}} match the column headings in your metadata csv file.

### Create items with metadata
1. Right at the bottom of the screen to the right, click **Runner**.
2. Pull the 'Advice sheet' over to the main screen, and uncheck everything except 'create items and metadata'.
3. One the right, under **Data**, select your csv file with the advice metadata in.
4. If you need to run a test, reset **Iterations** to 1 and run that. If it works, do the whole lot.

### Reserve DOIs
1. Log into the editor@ices.dk account, select Batch Management and download metadata for the Recurrent Advice group (private items only).
2. With that csv you will get the article-id of each new advice sheet you just created. Add that column into your main metadata csv file and save.
3. In Postman again, start a **Runner** same as before, this time with only the 'reserve DOIs' request selected.
4. Select your csv again with the article-id column, and when that's run each new library item will also have a DOI.

### Extract DOIs
1. In Batch Management, download the private Recurrent Advice metadata again, and that csv will include the DOIs for each new item.



