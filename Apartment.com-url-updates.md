All the functionality for updating active Apartment urls is contained in Apt_updater.py.

Basically, when running this script, it drops the original table from the database first and then creates a new table with the same name as before. Finally, put every new valid urls into the new table in our database.

Apt_updater.py shares almost same functionality with the url_scrape.py. For more information check the documentation for url_scrape.py.

Apt_updater.py functions:

makeTable(cur, table_name = 'apt_active_id'):

    Takes: cur, table_name

        cur: A database Cursor object.
        
        table_name: The name whatever you want to give for the new table. The default value here is apt_active_id

    Returns: None

    This function executes a query to create a table named 'apt_active_id' with only one urls column.

dropTable(cur,table_name = 'apt_active_id'):
    
    Takes: cur, table_name

        cur: A database Cursor object.
        
        table_name: The name whatever you want to give for the new table. The default value here is apt_active_id

    Returns: None

    This function executes a query to drop a table by default named 'apt_active_id'.



