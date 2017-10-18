All the functionality for updating active Apartment urls is contained in Apt_updater.py.

Apt_updater.py shares almost same functionality with the url_scrape.py. For more information check the documentation for url_scrape.py.

Apt_updater.py functions:

makeTable(cur):

    Takes: cur, table_name

        cur: A database Cursor object.
        
        table_name: The name whatever you want to give for the new table.

    Returns: None

    This function execute a query to create a table named 'bnb_active_ids' with 3 values, (url, id, date)

