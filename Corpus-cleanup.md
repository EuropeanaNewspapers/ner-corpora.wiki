#How-to corpus cleanup

*Caveat:   
This is the simple, yet cumbersome, approach that I've been following so far. There are probably many better, more automated, or different ways to do this, or ones that fit better to your way of working. Suggestions for improvements to this workflow are therefore very welcome!*

### Metadata
There is absolutely zero metadata in the BIO files. Yet, it would be very helpful to know the titles, issues, dates of publication etc. of the source articles that the BIO files were derived from. Even better would be a mapping of tokens in the BIO file to the digital presentation of the newspaper page. For this, I've come up with a [Markdown sheet for each BIO file](https://github.com/EuropeanaNewspapers/ner-corpora/blob/master/enp_nl.bio/enp_nl.md), currently having the following format:
```
[L000123 - L000456] Lines of the BIO file
Newspaper Title, Date of issue (DD-MM-YYYY), file identifier (if available)
URL to local library presentation
URL to TEL presentation
```

To produce this metadata, the following steps are required:  

1. Search the [TEL historic newspaper portal](http://www.theeuropeanlibrary.org/tel4/newspapers) for a combination of consecutive strings from the BIO file, enclosed in quotes (i.e. phrase search, e.g. "[Denkmal Cesare Battistis](http://www.theeuropeanlibrary.org/tel4/newspapers/search?query=%22Denkmal%20Cesare%20Battistis%22)"). It is best to use 2-3 rather unique words, in order to limit the search results and thus the number of possible correct hits. If still too many results are returned, it can help to select the data provider from the facets to further narrow down the result set.

2. Once the correct title and issue have been located in the TEL portal (double check the context to make sure you're really on the right page), the newspaper title and date of issue can be derived from there. 

3. The link "[See Original at Library...](http://dza.tessmann.it/tessmannPortal/Zeitungsarchiv/Tagesausgabe/Zeitung/1/12.02.1926)" on the top left provides the URL of the newspaper holding library. 

4. Finally, at the bottom center of the page, the link "[Cite this page](http://www.theeuropeanlibrary.org/tel4/newspapers/cite?title=Meraner+Zeitung&page=4&harvard=Meraner+Zeitung%2C+1926.+%28s.l.%29%3A+%28s.n.%29&date=12+February+1926&url=http%3A%2F%2Fwww.theeuropeanlibrary.org%2Ftel4%2Fnewspapers%2Fissue%2F3000059005407%3Fpage%3D5%26back%3Dhttp%25253A%25252F%25252Fwww.theeuropeanlibrary.org%25252Ftel4%25252Fnewspapers%25252Fsearch%25253Fquery%25253D%25252522Denkmal%25252BCesare%25252BBattistis%25252522&publisher=Te%C3%9Fmann+Library)"  will open a pop-up box with unique URLs for the page in the TEL portal. The link we are interested in is the topmost, called "Page identifier". Some tailoring of the URL provided here is needed: everything after the page number ("?page=X") should be stripped, so that you end up with something like this "[http://www.theeuropeanlibrary.org/tel4/newspapers/issue/3000059005407?page=5]( http://www.theeuropeanlibrary.org/tel4/newspapers/issue/3000059005407?page=5 )". 

### OCR errors

### Sentence splits

### Hyphenation

### Missing named entity tags


