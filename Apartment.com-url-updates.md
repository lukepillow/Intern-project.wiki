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

getFile(url):

    Takes: url

        url: A string containing the url to a file object.

    Returns: filename

        filename: A string containing the path to the saved file.

    This function simply downloads the file at the url provided and saves it in the folder temp/.

decompress(filename):

    Takes: filename

        filename: A string containing the path to a gzip encoded file.

    Returns filename

        filename: A string containing the path to the decoded file.

    This function decodes the file and saves it in the folder temp/.

getSoup(url):

    Takes: url

        url: A string containing the url for a gzip encoded XML file (".xml.gz")

    Returns: soup

        soup: A BeautifulSoup object for the XML file.

getUrls(url):

    Takes: url

        url: A string containing the url of a robots.txt sitemap or urlset.

    Returns: results

        results: A set containing all the urls found under the sitemap or urlset.

    This function recursively crawls the sitemap to extract other sitemaps and urlsets to find urls.

crawlApartments():

    Takes: None

    Returns: A set of active urls for apartments.com

    This function is a wrapper for getUrls(url) that uses the url: https://www.apartments.com/sitemap_AllProfiles.xml.gz

login_to_database():

    Returns: conn, cur

        conn: Database connection

        cur:  Cursor for the conn object

    This function is a wrapper for connect_postgresql() that loads the needed credentials from a file credentials.py in the same directory.

insert_into_table(active_urls, batch_size=200):

    Takes: batch_size

        batch_size: The number of values to insert per round trip to server. 200 is somewhat optimal.

    Returns: None

    This function has 4 parts:

    1. Take the active_urls as list

    2. Create a new database connection.

    3. Upload the list.

    4. Close the database connection.

save(data):

    Takes: Some data, in this case a Set object containing crawled Apartment.com urls.

    Returns: None

    This function saves the data to 'Apt_active_ids_day_month_year.csv'