#How-to corpus cleanup

*Caveat:   
This is the simple, yet cumbersome, approach that I've been following so far. There are probably many better, more automated, or different ways to do this, or ones that fit better to your way of working. Suggestions for improvements to this workflow are therefore very welcome!*

### Background
Due to the way the above corpora were initially constructed, some additional cleanup is required to really leverage the full potential of the data. Below is a list of known issues with the data, and how to rectify them.
* [Metadata](https://github.com/EuropeanaNewspapers/ner-corpora/wiki/Corpus-cleanup#metadata)
* [OCR errors](https://github.com/EuropeanaNewspapers/ner-corpora/wiki/Corpus-cleanup#ocr-errors)
* [Sentence splits](https://github.com/EuropeanaNewspapers/ner-corpora/wiki/Corpus-cleanup#sentence-splits)
* [Hyphenation](https://github.com/EuropeanaNewspapers/ner-corpora/wiki/Corpus-cleanup#hyphenation)
* [Missing named entity tags](https://github.com/EuropeanaNewspapers/ner-corpora/wiki/Corpus-cleanup#missing-named-entity-tags)
* [Punctuation](https://github.com/EuropeanaNewspapers/ner-corpora/wiki/Corpus-cleanup#punctuation)

If you care to help out, please [fork this repository](https://help.github.com/articles/fork-a-repo/), and [issue a pull request](https://help.github.com/articles/using-pull-requests/) for any changes made!
You can keep informed about the [progress being made](https://github.com/EuropeanaNewspapers/ner-corpora/wiki/Corpus-cleanup:-progress-tracker) too.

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

The text is full of OCR errors. To make optimal use of the BIO files, any OCR errors within should be corrected. For this, it is easiest to go through the BIO file line by line with the digital facsimile of the newspaper page next to it, and correct any OCR errors in the BIO file. 

It is VERY important NOT to correct any historical spelling variation (i.e. normalization), but only to transcribe what can be really seen on the newspaper page (even in case the printer made a typo)! 

Before:
```
SchriftftelIer POS O
```
After:
```
Schriftsteller POS O
```

### Sentence splits

In order to optimize the performance of the classifier, in the initial testing, sentences with many OCR errors, but few or none named entities, were stripped from the BIO file. Unfortunately, since a rather simple procedure has been used for filtering the sentences (basically splitting up sentences whenever a full-stop is encountered), this had the negative side-effect that in some cases parts of a sentence are now missing in the BIO file (when a full-stop is encountered within a sentence, e.g. due to abbreviations). Many NER systems use sentence position of a named entity as a feature in the training, which is why it is important to have full sentences in the BIO file.

Thus, whenever you encounter that parts of a sentence from the newspaper text are indeed missing in the BIO file, complete the sentence by adding the missing words to the BIO file, one per line, followed by the corresponding NER tags. 

Before:
```
Guiseppe POS B-PER
Guardini POS I-BER
war POS O
ebenfalls POS O
anwesend. POS O
```
After:
```
Der POS O
Auftraggeber, POS O
Dr. POS O
Guiseppe POS B-PER
Guardini POS I-BER
war POS O
ebenfalls POS O
anwesend. POS O
```

### Hyphenation

While NER systems and parsers have some mechanism to deal with hyphens, it increases complexity of the training, and in some cases even requires additional pre-processing. It is therefore desirable to remove any hyphenation from the BIO file, even in cases where the hyphens were in the original text. 

Take particular care to retain any existing NER tags when removing the hyphens!

Before:
```
Deutsch- POS B-LOC
land POS I-LOC
```
After:
```
Deutschland POS B-LOC
```

### Missing named entity tags

While the texts were carefully annotated, only one run by one annotator per text was done. So there can be named entities in the BIO files which are either a) not tagged at all, or b) tagged, but with the wrong category or c) only partially tagged. In those cases, the missing NER tags must be added.

Before:
```
Der POS O
Auftraggeber, POS O
Dr. POS O
Guiseppe POS B-PER
Guardini POS O
war POS O
ebenfalls POS O
in POS O
Rom POS O
anwesend. POS O
```
After:
```
Der POS O
Auftraggeber, POS O
Dr. POS O
Guiseppe POS B-PER
Guardini POS I-PER
war POS O
ebenfalls POS O
in POS O
Rom POS B-LOC
anwesend. POS O
```

### Punctuation

Currently, the BIO files contain punctuation in the same line as the words/tokens. Following the [CoNLL task standards](http://www.cnts.ua.ac.be/conll2003/ner/), this should be split into separate lines.

Before:
```
beendet. POS O
```
After:
```
beendet POS O
. POS O
```