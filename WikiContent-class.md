### Description of the working
You can use this class to get content from a wikipedia page through pageId<br>
@note: default siteLanguage: en (parameter $siteLanguage is only needed for other languages)<br>

### Calling the class

For Wikipedia page content (with pageId):<br>
`$wiki = new \Wiki\WikiContent("2158677");`

### Calling getWikiContent()
`$results = $wiki->getWikiContent();`

### Results

@return array<br>
     array()
>        [title]               string
>        [pageId]              int
>        [summary]             Array()
>        [infobox]             Array()
>            [Released]        Array()
>            [Recorded]        Array()
>            [Studio]          Array()
>            [Genre]           Array()
>            [Length]          Array()
>            [Label]           Array()
>            [Producer]        Array()
>        [Background]          Array()
>        [Recording]           Array()
>        [Release]             Array()
>        [Artwork]             Array()
>        [Reception]           Array()
>        [Personnel]           Array()