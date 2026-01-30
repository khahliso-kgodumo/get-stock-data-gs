# GET_STOCK_DATA.gs
This project contains the code and resources for a Google Apps Script used with Google Sheets.

# FILE TYPES
.gs is a file type used by Google App Scripts to write JavaScript-like code

# HOW TO USE
1. Open the script editor in Google Sheets: `Extensions --> Apps Script`.
2. Create a new file with a .gs extension, if one doesn't exist already.
3. Copy the code and paste it into the newly created file
4. Use =GET_STOCK_DATA(CELL_REFERENCE) to get stock information

# INFORMATION RETURNED
- Column 1 returns the current price ($) of the stock
- Column 2 returns the price change ($) of the stock
- Column 3 returns the price change (%) of the stock
- Column 4 returns the market volume of the stock
