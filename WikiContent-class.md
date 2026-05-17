List of all methods, with descriptions and what data they return

### titleYearMovietype()
* This method gets title, originalTitle, year, endYear and movietype.
* warning: this method replaces title(), originalTitle(), year(), endYear() and movietype().
* Returns array(title:string|null, originalTitle:string|null, year:int|null, endYear:int|null, movietype:string|null)

### runtime()
* This method gets all runtimes as displayed on title/technical page.
* Returns array of array (time: int, country: string|null, annotations: array())