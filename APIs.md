# This page documents the APIs used in this project

### References

https://rapidapi.com/collection/best-book-api/
https://justamouse.com/gutenberg-http/

## Books API

### Gutenberg Books API

https://gutendex.com/

The end point https://gutendex.com/books/ returns a JSON object in the format

{
  "count": <number>,
  "next": <string or null>,
  "previous": <string or null>,
  "results": <array of Books>
}

where count is the total number of books in the database, next and previous contain the URLs to the next and previous pages and results is an array of 0-32 book objects  

### Google Books

https://developers.google.com/books/docs/v1/using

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

## Authentication

### Google Firebase

https://firebase.google.com/

### How to add and initialise the authentication SDK is documented here

https://firebase.google.com/docs/auth/web/start?authuser=0
