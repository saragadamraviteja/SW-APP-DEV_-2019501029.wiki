# Design

## User Interface:

### Search page:

1) There will be a search bar present in the login page where the user can search with ISBN, title and author name.
2) The search result will be a list which will display the book name as per the request.
 
### Book page:

If any book from the previous search is selected then the following details of the books is displayed.

1) Title
2) Author
3) Publication Year
4) ISBN. 
5) Ratings and Reviews given on the book. 
6) Option to post rating and review. 


# Implementation:

The following will be the implementation procedure which will be followed:

### Search:

1) When the user enters a request in the search bar it will initiate a search query by calling a search function using app.route(/search).
2) The data related to the search will be fetched from the data base.
3) The fetched data will be displayed in the form of a hyperlink which will redirect to the particular book page.app

### Book Page:

1) The ISBN number will be fetched from the URL.
2) This ISBN is passed onto a book function which will get all the details of the particular book.
3) The details fetched include Title,author and ISBN number.

### Reviews:

1) All the ratings and reviews along with the username given on the book with that particular ISBN number will be fetched and displayed.
2) There will be an option provided to provide ratings and reviews on the  particular book.
3) When the user gives a rating and review, it will send a request to the review function which will check if the book has been previously reviewed by the user.
4) If the book has already been reviewed then the review will not be considered and a message will be displayed to the user.
5) If the user is giving the review for the first time on that particular book then the review will be stored into the review database.


# Testing:

Search 
1) One test case with book name.
2) One test case with ISBN number.
3) One test case with author.
4) One test case with invalid book name.
5) One test case with invalid ISBN number.
6) One test case with invalid author.
7) One test case by giving second review on particular book by same user.
8) One test case by giving review.
9) one test case for entering empty text it should shows message like enter valid inputs. 







