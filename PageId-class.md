### Description of the working
You can use this class to convert wikidata Id (QID) to wikipedia pageId<br>
or wikipedia url to pageId
@note: default siteLanguage: en (parameter $siteLanguage is only needed for other languages)<br>

### Calling the class

For Wikipedia search:<br>
`$wiki = new \Wiki\PageId();`

### Calling qidToPageId()
@param string $qid wikidata Qid like Q12345<br>
`$results = $wiki->qidToPageId($qid);`

### Results

@return int|false<br>
>        int pageId or false (if not found)<br><br>



### Calling urlToPageId()
@param string $url FQDN e.g. https://en.wikipedia.org/wiki/Peter_Fonda<br>
`$results = $wiki->urlToPageId($url);`

### Results

@return int|false<br>
>        int pageId or false (if not found)