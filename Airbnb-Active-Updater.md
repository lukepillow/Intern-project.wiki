All the functionality for updating active Airbnb urls is contained in airbnb_robot.py.

airbnb_robot.py shares much functionality with the Apartments.com Crawler: url_scrape.py. For more information check the documentation for url_scrape.py

One difference is that getUrls(url) has been modified to filter out requests that do not contain "/rooms/" in the url.

airbnb_robot.py functions - 


makeTable(cur):

    Takes: cur

        cur: A database Cursor object.

    Returns: None

    This function execute a query to create a table named 'bnb_active_ids' with 3 values, (url, id, date)

insert_into_table(batch_size=200):

    Takes: batch_size

        batch_size: The number of values to insert per round trip to server. 200 is somewhat optimal.

    Returns: None

    This function has 4 parts:

    1. Load the pickled data.

    2. Create a new database connection.

    3. Upload the pickled data.

    4. Close the database connection.

save(data):

    Takes: Some data, in this case a Set object containing crawled airbnb data.

    Returns: None

    This function saves the data to 'data.pickle'

load():

    Takes: None

    Returns: The data object in 'data.pickle', in this case a Set object containing crawled airbnb data.
