### Description of the working
You can use this class to convert wikidata Id (QID) to wikipedia pageId<br>
or wikipedia url to pageId<br>

### Calling the class

For Wikipedia search:<br>
`$wiki = new \Wiki\PageId();`

<br><br>
### Calling wikiDataUrlToQid($wikiDataUrl) (parse url to get Qid)
@param string $wikiDataUrl FQDN e.g. https://www.wikidata.org/wiki/Q1970150<br>
`$results = $wiki->qidToPageId($wikiDataUrl);`

@return string|false<br>
>        string Qid or false

<br><br>
### Calling qidToPageId()
@param string $qid wikidata Qid like Q12345<br>
`$results = $wiki->qidToPageId($qid);`

@return int|false<br>
>        int pageId or false (if not found)


<br><br>
### Calling urlToPageId()
@param string $url FQDN e.g. https://en.wikipedia.org/wiki/Peter_Fonda<br>
@note: any site language is supported e.g. https://nl.wikipedia.org<br>
`$results = $wiki->urlToPageId($url);`

@return int|false<br>
>        int pageId or false (if not found)