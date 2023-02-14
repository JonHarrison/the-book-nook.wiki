# This page documents the APIs used in this project

### References

https://rapidapi.com/collection/best-book-api/

## Gutenberg Books API

https://justamouse.com/gutenberg-http/

https://gutendex.com/

The end point https://gutendex.com/books/ returns a JSON object in the format

{
  "count": <number>,
  "next": <string or null>,
  "previous": <string or null>,
  "results": <array of Books>
}

where count is the total number of books in the database, next and previous contain the URLs to the next and previous pages and results is an array of 0-32 book objects  

## Google Firebase

https://firebase.google.com/

### How to add and initialise the authentication SDK is documented here

https://firebase.google.com/docs/auth/web/start?authuser=0

