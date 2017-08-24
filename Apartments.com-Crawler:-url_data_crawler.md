NOTE: This crawler is outdated. Please use url_data_crawler-v2 instead!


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

    Takes: soup

        soup: A BeatifulSoup object for an apartments.com page.

    Returns: result

        result: The decoded JSON object found within the apartments.com page.

crawl(url):

    Takes: url

        url: An apartments.com url.

    Returns: None

    This function works in 3 steps.

    1. Get a response for an apartments.com url.

    2. Parse the response.

    3. Create a new database connection, insert the data, and close the connection.

go(numThreads, batchSize):

    Takes: numThreads, batchSize

        numThreads: The number of threads to be created to execute the crawl(url) function simultaneously.

        batchSize: The number of urls to crawl per batch.

    Returns: None

    This function works in 5 steps:

    1. Using the global variables urls_to_crawl and crawled_urls, select a batch of length batchSize from urls_to_crawl.
    2. Using multiprocessing, create a pool of numThreads threads and map it to the batch.

    3. Remove the crawled urls from urls_to_crawl and add them to crawled_urls.

    4. Print/Log the current progress.

    5. Recursively call go(numThreads, batchSize) until all urls in urls_to_crawl are crawled.


