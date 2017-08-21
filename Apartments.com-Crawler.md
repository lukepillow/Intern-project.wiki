Most of the functionality for the apartments.com crawler is in the url_data_crawler.py file.

The main() method of this file has roughly 3 steps:

1. It imports url_scrape.py, and uses it to crawl the apartments.com robots.txt for the sitemap containing a list of active listings.

2. It reconciles this list with the database of already crawled urls with updateFromDatabase() in order to not crawl the same url twice.

3. It calls goWrapper(), which is a wrapper for go() which automatically restarts after an error (usually caused by a failed database connection.*

*Note this not always be desirable behavior. Be very careful that the program does not crash very very ungracefully.





Other Functions:

Data is pickled using saveProgress() and loadProgress() respectively.
The data is stored in page_data/crawled_urls.pickle and page_data/urls_to_crawl.pickle.

updateFromDatabase():

    This function first loads progress from pickled data.

    It then opens a database connection that downloads a list of urls from the apartments_page_data table.

    Aftewards, it saves the data, overwriting the previous pickle.

login_to_database():

    Returns: conn, cur

        conn: Database connection

        cur:  Cursor for the conn object

    This function is a wrapper for connect_postgresql() that loads the needed credentials from a file credentials.py in the same directory.



create_table():

    This function creates a new database connection and execute the query to create the table formatted for the apartments.com page data.

getResponse(url):

    Takes: url

        url: A string containing an apartments.com url.

    Returns: response

        response: A requests.Response object for the url.

    This function attempts to get a response for the given url. If there is an error in the first response, it waits 1 second before attempting another connection for a total of two tries before failure. If the response is anything other than 200, the function returns None.

getHTML(response):

    Takes: response

        reponse: A requests.Response object.

    Returns: response.text

        response.text: A string containing the html for the response.

getJSON(soup):






