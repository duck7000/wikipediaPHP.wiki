### Description of the working
You can use this class to search wikipedia<br>
@note: default siteLanguage: en (parameter $siteLanguage is only needed for other languages)<br>

### Calling the class

For Wikipedia search:<br>
`$wiki = new \Wiki\Search();`

### Calling search()
@param string $earchString input search query<br>
`$results = $wiki->search($searchString);`

### Results

@return array<br>
     array()
>        [title]          string    page title
>        [pageId]         int       page Id
>        [description]    string    description/snippet about this page