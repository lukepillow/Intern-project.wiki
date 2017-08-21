Most of the functionality for the apartments.com crawler is in the url_data_crawler.py file.

The main() method of this file has roughly 3 steps:

1. It imports url_scrape.py, and uses it to crawl the apartments.com robots.txt for the sitemap containing a list of active listings.

2. It reconciles this list with the database of already crawled urls with updateFromDatabase() in order to not crawl the same url twice.

3. It calls goWrapper(), which is a wrapper for go() which automatically restarts after an error (usually caused by a failed database connection.*

*Note this not always be desirable behavior. Be very careful that the program does not crash very very ungracefully.