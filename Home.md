PHP library for retrieving data from wikipedia API.<br>
This library is primarily meant/created to get wikipedia content for Music albums<br>
but can also be used for artist/persons or bands<br>
@Note: Page Sections not included:<br>
>     External_links<br>
>     Track_listing<br>
>     Charts<br>
>     Certifications<br>
>     Notes<br>
>     References<br>
>     Bibliography<br>
>     See_also<br>
>     Release_history<br>
>     Awards<br>
>     Further_reading<br><br>


@note: wikipedia siteLanguage is always default: en (parameter is only needed for different language)

For wikipedia search:
```php
$wiki = new \Wiki\Search();
$results = $wiki->search("peter fonda", $siteLanguage = "en");
```

For Wikipedia page content (with pageId):
```php
$wiki = new \Wiki\WikiContent("2158677");
$results = $wiki->getWikiContent($siteLanguage = "en");
```

Convert wikimedia Qid to pageId:<br>
@parameter string $qid wikidata id
```php
$wiki = new \Wiki\PageId();
$results = $wiki->qidToPageId($qid);
```

Convert wikipedia page url to pageId:<br>
@param string $url FQDN e.g. https://en.wikipedia.org/wiki/Peter_Fonda
```php
$wiki = new \Wiki\PageId();
$results = $wiki->urlToPageId($url);
```
