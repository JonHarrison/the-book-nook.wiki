This page documents the Book APIs evaluated for use in this project

## References

https://rapidapi.com/collection/best-book-api/
https://justamouse.com/gutenberg-http/

## Gutenberg Books API

https://gutendex.com/

The end point https://gutendex.com/books/ returns a JSON object in the format

{
  "count": <number>,
  "next": <string or null>,
  "previous": <string or null>,
  "results": <array of Books>
}

where count is the total number of books in the database, next and previous contain the URLs to the next and previous pages and results is an array of 0-32 book objects  

## Google Books

https://developers.google.com/books/docs/v1/using

https://developers.google.com/books/docs/v1/reference/?apix=true

Example book title search https://developers-dot-devsite-v2-prod.appspot.com/books/docs/viewer/examples/booksapi-titlesearch . The developer's guide is available here https://developers.google.com/books/docs/viewer/developers_guide

Example book list query https://developers.google.com/books/docs/v1/reference/volumes/list and an example of using the API to perform an advanced search can be accessed here https://books.google.co.uk/advanced_book_search

The API offers a volume search and returns a JSON object. To search for harry potter for example https://www.googleapis.com/books/v1/volumes?q=harry+potter

Performing a search

You can perform a volumes search by sending an HTTP GET request to the following URI:

https://www.googleapis.com/books/v1/volumes?q=search+terms
This request has a single required parameter:

[q](https://developers.google.com/books/docs/v1/using#q) - Search for volumes that contain this text string. There are special keywords you can specify in the search terms to search in particular fields, such as:

* intitle: Returns results where the text following this keyword is found in the title.
* inauthor: Returns results where the text following this keyword is found in the author.
* inpublisher: Returns results where the text following this keyword is found in the publisher.
* subject: Returns results where the text following this keyword is listed in the category list of the volume.
* isbn: Returns results where the text following this keyword is the ISBN number.
* lccn: Returns results where the text following this keyword is the Library of Congress Control Number.
* oclc: Returns results where the text following this keyword is the Online Computer Library Center number.

You can iterate through the collection by specifying maxResults and startIndex parameters

https://www.googleapis.com/books/v1/volumes?q=all&maxResults=40&startIndex=81

Google also offers an embedded viewer which will preview the book, examples are available here https://developers.google.com/books/docs/viewer/examples

### Example output from the Google API

```json
"kind": "books#volumes",
"totalItems": 7047,
"items": [
{
"kind": "books#volume",
"id": "3WSPEAAAQBAJ",
"etag": "I6EJKk44m+Y",
"selfLink": "https://www.googleapis.com/books/v1/volumes/3WSPEAAAQBAJ",
"volumeInfo": {
"title": "Winners Take All",
"subtitle": "The Elite Charade of Changing the World",
"authors": [
"Anand Giridharadas"
],
"publisher": "National Geographic Books",
"publishedDate": "2019-10-01",
"description": "NEW YORK TIMES BESTSELLER • The groundbreaking investigation of how the global elite's efforts to \"change the world\" preserve the status quo and obscure their role in causing the problems they later seek to solve. An essential read for understanding some of the egregious abuses of power that dominate today’s news. \"Impassioned.... Entertaining reading.” —The Washington Post Anand Giridharadas takes us into the inner sanctums of a new gilded age, where the rich and powerful fight for equality and justice any way they can—except ways that threaten the social order and their position atop it. They rebrand themselves as saviors of the poor; they lavishly reward “thought leaders” who redefine “change” in ways that preserve the status quo; and they constantly seek to do more good, but never less harm. Giridharadas asks hard questions: Why, for example, should our gravest problems be solved by the unelected upper crust instead of the public institutions it erodes by lobbying and dodging taxes? His groundbreaking investigation has already forced a great, sorely needed reckoning among the world’s wealthiest and those they hover above, and it points toward an answer: Rather than rely on scraps from the winners, we must take on the grueling democratic work of building more robust, egalitarian institutions and truly changing the world—a call to action for elites and everyday citizens alike.",
"industryIdentifiers": [
{
"type": "ISBN_13",
"identifier": "9781101972670"
},
{
"type": "ISBN_10",
"identifier": "110197267X"
}
],
"readingModes": {
"text": true,
"image": false
},
"pageCount": 0,
"printType": "BOOK",
"categories": [
"Social Science"
],
"averageRating": 4,
"ratingsCount": 11,
"maturityRating": "NOT_MATURE",
"allowAnonLogging": false,
"contentVersion": "preview-1.0.0",
"panelizationSummary": {
"containsEpubBubbles": false,
"containsImageBubbles": false
},
"imageLinks": {
"smallThumbnail": "http://books.google.com/books/content?id=3WSPEAAAQBAJ&printsec=frontcover&img=1&zoom=5&source=gbs_api",
"thumbnail": "http://books.google.com/books/content?id=3WSPEAAAQBAJ&printsec=frontcover&img=1&zoom=1&source=gbs_api"
},
"language": "en",
"previewLink": "http://books.google.co.uk/books?id=3WSPEAAAQBAJ&dq=all&hl=&cd=1&source=gbs_api",
"infoLink": "http://books.google.co.uk/books?id=3WSPEAAAQBAJ&dq=all&hl=&source=gbs_api",
"canonicalVolumeLink": "https://books.google.com/books/about/Winners_Take_All.html?hl=&id=3WSPEAAAQBAJ"
},
"saleInfo": {
"country": "GB",
"saleability": "NOT_FOR_SALE",
"isEbook": false
},
"accessInfo": {
"country": "GB",
"viewability": "NO_PAGES",
"embeddable": false,
"publicDomain": false,
"textToSpeechPermission": "ALLOWED",
"epub": {
"isAvailable": false
},
"pdf": {
"isAvailable": false
},
"webReaderLink": "http://play.google.com/books/reader?id=3WSPEAAAQBAJ&hl=&source=gbs_api",
"accessViewStatus": "NONE",
"quoteSharingAllowed": false
},
"searchInfo": {
"textSnippet": "His groundbreaking investigation has already forced a great, sorely needed reckoning among the world’s wealthiest and those they hover above, and it points toward an answer: Rather than rely on scraps from the winners, we must take on the ..."
}
}
]
}
```