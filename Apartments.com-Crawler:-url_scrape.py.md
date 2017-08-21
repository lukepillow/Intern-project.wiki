url_scrape.py contains all the code for crawling the apartments.com sitemap to pull a list of active urls.

It contains 5 functions.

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

    This function is a wrapper for getUrls(url) that uses the url https://www.apartments.com/sitemap_AllProfiles.xml.gz
