Welcome to the Py-Scripts wiki!
# Single Weed Report Script

This is a Python script that pulls a report of items from the Sierra Integrated Library System (ILS) using user input for location code and number of years. The report includes item call number, location code, title, author, item number, barcode, last checkout date, and item status.

The script connects to the Sierra ILS database using the psycopg2 library, executes an SQL query with user input variables, and outputs the results to an Excel spreadsheet using the openpyxl library.

## Prerequisites

* Python 3.6 or higher
* psycopg2 library
* openpyxl library

## Usage
1. Download the singleweed.py file and save it to your preferred directory.
2. Install the required libraries by running the following commands in your command prompt or terminal:
```python
pip install psycopg2
pip install openpyxl
```
3. Open the singleweed.py file in your preferred text editor.
4. Update the database credentials in the conn variable to match your Sierra ILS database credentials.
5. Save the file and close the text editor.
6. Run the script by entering the following command in your command prompt or terminal:

```python
py singleweed.py
```
7. Enter the location code and number of years when prompted.
8. Wait for the script to finish running. The results will be saved in an Excel spreadsheet with the name singleweed_report.xlsx in the same directory as the script.

## License

[MIT](https://choosealicense.com/licenses/mit/)