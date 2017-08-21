url_scrape.py contains all the code for crawling the apartments.com sitemap to pull a list of active urls.

It contains 5 functions.

getFile(url):

    Takes: url

        url: A string containing the url to a file object.

    Returns: filename

        filename: A string containing the path to the saved file.

    This function simply downloads the file at the url provided and saves it in a folder temp/.

decompress(filename):


getSoup(url):
    Takes: url
        url: A string containing the url for a gzip encoded XML file (".xml.gz")
    Returns: soup
        soup: A BeautifulSoup object for the XML file.