### Description of the working
You can use this class to get content from a wikipedia page through pageId<br>
@note: default siteLanguage: en (parameter $siteLanguage is only needed for other languages)<br>

### Calling the class

For Wikipedia page content (with pageId):
`$wiki = new \Wiki\WikiContent("2158677");`

### Calling getWikiContent()
`$results = $wiki->getWikiContent();`

### Results

@return array<br>
     array()
>        [title]               string<br>
>    [pageId]              int<br>
>    [summary]             Array()<br>
>    [infobox]             Array()<br>
>            [Released]    Array()<br>
>            [Recorded]    Array()<br>
>            [Studio]      Array()<br>
>            [Genre]       Array()<br>
>            [Length]      Array()<br>
>            [Label]       Array()<br>
>            [Producer]    Array()<br>
>    [Background]          Array()<br>
>    [Recording]           Array()<br>
>    [Release]             Array()<br>
>    [Artwork]             Array()<br>
>    [Reception]           Array()<br>
>    [Personnel]           Array()<br>