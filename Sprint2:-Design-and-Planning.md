# BOOKSBRIDGE
## Design and Planning Document
### 2019/10/14, Rev. 1.0(initial version)
 
### Team 14 Members
배유빈, 송화평, 최한결, 황한메
 
### System Architecture
Below is simple drawing of the system architecture of our service. We included major components, and excluded trivial features in View and trivial tables in Model. One thing to note is that we are planning to use Naver Book API or Daum Book API to get search results when user search a book. 
 
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/system%20architecture.png)
 
Details of above architecture will be explained in the following sections.
 
### Model
Here is ER(Entity Relationship) diagram for model design.
 
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/er%20diagram.png)
 
We use Crow Feet style to the draw ER diagram, and the notations mean as follows. (http://www2.cs.uregina.ca/~bernatja/crowsfoot.html)
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/crowfeet.png)
 
We are planning to utilize above ER diagram to implement actual database in Django. So it is safe to say that information above represents each table in database, except that we have only included central fields and it’s possible to add new fields if necessary. We have shown cardinality between tables(mainly one-to-many), and the exact locations of lines show the relationship between primary keys and foreign keys between tables. 
 
### View
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/1.png)
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/2.png)
 
The functionality and the requirement for each page are as follows.
1. Sign in page (‘/login’)
    * Sign in a user.
    * Get ‘id’, ‘password’ as user inputs.
    * Navigate to the main feed page if ‘submit’ button is pressed.
    * This page is the only page accessible to the users who are not yet signed in (Not signed in users will be redirected to the sign in page with no exception).
 
2. Sign up page(‘/signup’) 
    * Sign up a new user.
    * Get ‘id’, ‘username’, ‘password’ as user inputs
    * If the user clicks ‘duplicate check’, id and username will be checked for duplicates.
    * If the user clicks ‘submit’, the user will be navigated to the sign in page.
    * If the user inputs does not satisfy sign up conditions, a warning will pop up.
 
3. Main page(‘/main’)
    * In main page, latest articles (including curations, reviews) of the following users including the user him/herself appear in latest order. 
    * Short reviews and phrase reviews will be shown intact, but long reviews and curations will be truncated. Truncated long reviews and curations has ‘More’ button in lower right part of the feed to navigate the user to the detail page.
    * In lower part of each feed, there are heart icon and comment icon with the number of them respectively. 
    * If heart icon is pressed, it is considered to be ‘liked’
    * If comment icon is pressed, the user will be redirected to the detail page of the feed to be able to see the comment list.
    * If profile picture of the user who owns the feed is pressed, the user will be redirected to the user page.
    * If ‘write review’ banner underneath the search bar is clicked, the user will be redirected to review write page.
    * If ‘curation’ banner underneath the search bar is clicked, the user will be redirected to curation main page.
    * If the logo on upper left part of the page is clicked, the user will be redirected to the main page. Naturally, if the button is pressed on the main page, it will work the same as refreshing.
    * User can perform search using the search bar on the top of the page. If a search request is sent, the user will be redirected to the search page.
    * The page adopts infinite scroll. If reached the bottom, a constant amount of feeds will be fed to the page. 
 
4. Search(‘/result/search=“keyword”)
    * If the search keyword is put in, the result will be shown in three sections: books, curations, users. Unless ‘More’ button is clicked, up to 3 articles will be shown for each section.  
    * If ‘More’ button in book section is clicked, the user will be redirected to the book search page. (‘/result/search=“keyword”/book’)
    * In the same manner, if ‘More’ button in curation or user section is clicked, the user will be redirected to the curation search page (‘/result/search=“keyword”/curation’) or the user search page (‘/result/search=“keyword”/user’) respectively.
    * If a specific book cover is clicked, the user will be redirected to the book detail page (/book/:book_id). If a specific user profile picture is clicked, the user will be redirected to the user page (/page/:user_id), and if a specific curation is clicked, the user will be redirected to the curation detail page (/curation/:user_id/:curation_id).
    * The page adopts infinite scroll. If reached the bottom, a constant amount of feeds will be fed to the page. 
 
    1. Book search (‘/result/search=“keyword”/book)
        * The result of book search is available only when the keyword in search is included in the title or the author.
        * The page adopts infinite scroll. If reached the bottom, a constant amount of feeds will be fed to the page. 
 
    2. User search (/result/search=“keyword”/user)
        * The users in whose ID or username the keyword is included will be in the result.
        * The page adopts infinite scroll. If reached the bottom, a constant amount of feeds will be fed to the page. 
 
    3. Curation search (/result/search=“keyword”/curation)
        * The curations in whose title the keyword is included will be in the result.
        * The page adopts infinite scroll. If reached the bottom, a constant amount of feeds will be fed to the page. 
 
5. Book detail (/book/:book_id/)
    * On the upper part of the detail page is shown basic description on the book provided by DAUM API. (title, author, published date, publisher, issue number)
    * On the lower right part of the page, where the description on the book resides, is shown the number of reviews.
    * On the upper right part of the page, where the description on the book resides, is the library icon. If clicked, the list of library created by the user will be shown just next to it. If a library in the list is clicked, the book will be added to the library.
    * On the lower part of the page, where the description on the book resides, are shown three tabs: short review, long review, phrase review.
    * In the short review, list of short review appears. Sorting in latest/most liked order is available. Short reviews are not truncated. Other people can click heart icon to ‘like’ the review.
    * If the short review is created by the user him/herself, edit/delete button will appear.
    * If short review write button is clicked, a dialog box will pop up, where text can be written. Clicking confirm button will complete the writing. Clicking edit button will trigger the same routine. Unless confirm button is clicked while editing, the result will not be applied. 
    * There is a 140 characters limit. Writing beyond this limit is impossible.
    * In the phrase tab is shown the list of phrases created by users. Sorting in latest/most liked order is available. Short reviews are not truncated. Other people can click heart icon to ‘like’ the review.
    * If the phrase review is created by the user him/herself, edit/delete button will appear.
    * If the short review is created by the user him/herself, edit/delete button will appear.
    * If phrase write button is clicked, a dialog box will pop up, where text can be written. Clicking confirm button will complete the writing. Clicking edit button will trigger the same routine. Unless confirm button is clicked while editing, the result will not be applied. 
    * For all reviews, profile pictures, usernames, IDs of users will appear. If a profile picture is clicked, the user will be redirected to the user page. 
 
6. User page (page/:user_id/)
    * User profile is shown here: components such as profile picture, user name, introduction are here. If the owner of the user page is the user him/herself, there will be edit button, and if not, ‘follow’ button. 
    * Reviews created by the owner of the page is shown here. 
 
7. Library (page/:user_id/library/)
    * Clicking ‘create a curation’ button will trigger creating curation procedure.
    * Clicking ‘add a library’ button will trigger creating library procedure.
    * Clicking ‘manage’ button will trigger a dialog box to pop up, where deleting books is possible. 
 
8. Curation list for an user (page/:user_id/curation-list)
    * Clicking ‘More’ in a curation will redirect the user to the corresponding curation detail.
    * Clicking a book component will redirect the user to the corresponding book detail.
    * There is an indicator on the number of ‘likes’.
 
9. Review list for an user (review/:user_id/)
    * Component for books contains information on books (cover, text), button for adding to a library, number of reviews and average amount of ‘like’.
    * Summary/short review/long review/phrase review are implemented as tabs. Each components are identical in format with a feed.
 
9. Review write (review/create/)
    * Clicking ‘select book’ component will trigger a dialog box to pop up.
    * In the dialog box are text input for title and text.
    * Whether the review is a short review, long review, or a phrase review is determined by checking in a checkbox.
    * Clicking ‘submit’ button will register the review. If nothing is written, an alert will pop up.
 
10. Review edit (book/:book_id/:review_id/edit)
    * Only long reviews can be edited here.
    * All attributes are identical to review write, except that existing title and text are already in the text area.
 
11. Review detail (book/:book_id/:review_id/)
    * Only long reviews are the subject.
    * There is a component dedicated to showing book information.
    * The number of ‘like’ is shown.
    * Component for comments is located in the lower part.
    * For each comment, profile picture, user name, created time, content are shown. If either the picture or user name is clicked, the user will be redirected to the user page.
 
12. Curation list (/curation/)
    * If ‘More’ button is clicked, the user will be redirected to the corresponding curation detail.
    * If a book component is clicked, the user will be redirected to the corresponding book detail.
    * As a shortened view, up to 3 books and comment for each book are shown.
    * The number of ‘like’ is shown.
 
13. Curation write (/curation/create)
    * There is a text input for the title.
    * Clicking (+) triggers a dialog box to pop up.
    * In the dialog box, clicking ‘my library’ will trigger the books in the library to be automatically added to the ‘added book’ list.
    * Clicking ‘Books selected’ button will get the dialog box disappear and books in the list will be added underneath the title. Next to each books will be a text area where simple introduction comment can be written. 
    * Clicking ‘submit’ button will submit the curation to the backend, and the user will be redirected to the corresponding curation detail. 
    * If nothing is written, clicking ‘submit’ will trigger nothing.
 
14. Curation edit (/curation/:user_id/:curation_id/edit)
    * Identical to curation write, except that existing values are already in the input areas. 
 
15. Curation detail (/curation/:user_id/:curation_id)
    * Clicking a book cover will redirect the user to the corresponding book detail page. 
    * Clicking an user’s profile picture will redirect the user to the user page of the corresponding user.
 
#### Controller
Following pictures are the controller design of our service. Here we have included most of the important features. Depending on the actual implementation, the details are subject to change, and it is possible that we add new controllers.

***

<img src="https://github.com/swsnu/swpp2019-team14/blob/master/wiki/controller1.JPG" width="45%" height="40%"></img>
<img src="https://github.com/swsnu/swpp2019-team14/blob/master/wiki/controller2.JPG" width="45%" height="40%"></img>
<img src="https://github.com/swsnu/swpp2019-team14/blob/master/wiki/controller3.JPG" width="45%" height="40%"></img>
<img src="https://github.com/swsnu/swpp2019-team14/blob/master/wiki/controller4.JPG" width="45%" height="40%"></img>
<img src="https://github.com/swsnu/swpp2019-team14/blob/master/wiki/controller5.JPG" width="45%" height="40%"></img></br>

Left side is frontend part and right side is backend part. Arrows from left to right means http request that sends data to database, and arrows from right to left means http request that receives data from database. Data is transferred between view and model in the form of json.
 
## Design Details
### 1. Frontend Design
#### Frontend Components
The components, attributes, methods of our frontend design are as follows.
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/components.png)
 
#### Frontend Algorithm
1. Sign In page
    * onClickSignInButton() : User data in email and password input area are sent to be matched with information in the user database.
2. Sign Up page
    * onClickSignUpButton() : User data with email and password input will be stored at the database.
3. Main page
    * onClickAddHeartToCuration(curation_id:number): If clicked when ‘like’ is not yet clicked, the curation will be ‘liked’, and when ‘like’ is already clicked, the short review will not be ‘liked’.
    * onClickReview(review_id: number): redirect to the corresponding review detail page
    * onClickCuration(curation_id): redirect to the corresponding curation detail page
    * onClickUser(user_id: number): redirect to the corresponding user page
    * onClickBook(book_id: number): redirect to the corresponding book detail page
    * onClickCurationMain(): redirect to the curation main page
 
4. Search page
    * onClickSearchBookButton(): shows only book results.
    * onClickSearchCurationButton(): shows only curation results.
    * onClickSearchUserButton(): shows only user results.
    * onClickBook(book_id: number): redirect to the corresponding book detail page.
    * onClickCuration(curation_id: number): redirect to the corresponding curation detail page
    * onClickUser(user_id: number): redirect to the corresponding user page.
    1. Search page(book)
        * onClickBook(book_id: number): redirect to the corresponding book detail page.
        * onScrollMoreBooks(): scroll and get more books.
    2. Search page(curation)
        * onClickCuration(curation_id: number): redirect to the corresponding curation detail page.
        * onScrollMoreCurations(): scroll and get more curations.
        * onClickBook(book_id: number): redirect to the corresponding book detail page.
        * onClickUser(user_id: number): redirect to the corresponding user page
    3. Search page(user)
        * onClickUser(user_id: number): redirect to the corresponding user page.
        * onScrollMoreUsers(): scroll and get more users.
 
5. Book Detail page
    * onClickAddToLibrary(book_id: number): Store book_id to my library as foreign key.
    * OnClickPhraseDelete(phrase_id: number): Delete phrase_id from the database.
    * OnClickPhraseEdit(phrase_id: number): A prompt pops up, where phrase_id will be amended with edit input.
    * onClickShortReviewDelete(review_id: number): Delete review_id of short review from the database.
    * onClickShortReviewEdit(review_id: number): A prompt pops up, where review_id of short review will be amended with edit input.
    * OnClickAddHeartToShortReview(review_id: number): If clicked when ‘like’ is not yet clicked, the short review will be ‘liked’, and when ‘like’ is already clicked, the short review will not be ‘liked’.
    * OnClickAddHeartToPhrase(phrase_id: number): If clicked when ‘like’ is not yet clicked, the phrase review will be ‘liked’, and when ‘like’ is already clicked, the phrase review will not be ‘liked’.
 
 
6. User mypage
    * onClickProfileEditButton() : show prompt that users can edit their profile name & comment.
    * onClickFollowButton() : If user A click this button on user B’s page, user A becomes user B’s follower.
    * onClickShowLibraryButton() : Redirect to a user’s library list page.
    * onClickShowCurationButton() : Redirect to a user’s curation list page.
    * onClickShowReviewButton() : Redirect to a user’s review list page.
    * onClickLogoutButton() : Set user’s logged_in status to false and redirect to sign in page.
    * onClickBook() : Redirect to the book’s detail page.
    * onClickReview() : Redirect to full of the review.
    * onClickCuration() : Redirect to full of the curation.
    * onEditUserImg() : Call backend api to upload new pic of user profile.

7. User library page
    * onClickManageLibraryButton() : show dialogue box where user can see titles of books of certain library
    * onClickDeleteLibraryButton() : Delete a library from the user’s all libraries.
    * onClickDeleteBookFromLibraryButton() : Delete a book from certain library.
    * onClickAddLibraryButton() : Make a new library
    * onClickBook() : Redirect to the book’s detail page.

8. Curation list of a user
    * onClickBook() : Redirect to the book’s detail page.
    * onClickCuration() : Redirect to page of the curation.  
 
9. Review list of a user
    * onClickBook() : Redirect to the book’s detail page.
    * onClickReview() : Redirect to page of the review.
 
10. Create review page
    * onClickAddBookButton(): Load a book to write a review on.
    * onClickCreateButton(): The review containing the values of review_title and review_content will be posted to the database.
    * onClickRunOcrButton(): User will be able to upload a picture of a page from the book, and the content of the page will be copied to review_content using machine learning.
 
11. Edit Review page
    * onClickEditReviewButton(review_id: number): The database will get a put request with edited review_title and review_content.
 
12. Review detail page
    * onClickUser(user_id: number): The page will be redirected to the userpage of user_id.
    * onClickBook(book_id: number): The page will be redirected to the book detail page of book_id.
    * onClickCreateCommentButton(): The comment with the value in comment_content will be stored at the database.
    * onClickEditReviewButton(review_id: number): The page will be redirected to the review edit page of book/:book_id/:review_id/edit.
    * onClickDeleteReviewButton(review_id: number): The database will get a delete request with body containing review_id.
 
13. Curation main page
    * onClickBook(book_id: number): redirect to the corresponding book page.
    * onClickCuration(curation_id: number): redirect to the corresponding curation page.
    * onClickUser(user_id: number): redirect to the user page.
    * onScrollMoreCurations(): scroll and get more curation.
    * onClickCreateCuration(): redirect to the create curation page.
 
14. Create Curation page
    * onClickAddLibraryButton(): add books in the library to the curation book list.
    * onClickAddBookButton(): add book that is not in the library to the list.
    * onClickCompleteBooklistButton(): fix list of books and close the dialog box and proceed to comment.
    * onClickCreateCurationButton(): submit the curation and redirect the user to the curation detail page
15. Edit Curation page
    * onClickAddLibraryButton(): add books in the library to the curation book list.
    * onClickAddBookButton(): add book that is not in the library to the list.
    * onClickCompleteBooklistButton(): fix list of books and close the dialog box and proceed to comment.
    * onClickEditCurationButton(): edit the curation and redirect the user to the curation detail page
16. Curation Detail page
    * onClickBook(book_id: number): redirect to the corresponding book page.
    * onClickUser(user_id: number): redirect to the user page.
    * onClickCommentConfirmButton(): submit the comment.
    * onClickEditCommentButton(comment_id: number): edit the comment.
    * onClickDeleteCommentButton(comment_id: number): delete the comment.
    * onClickEditCurationButton(curation_id: number): redirect to curation edit page.
    * onClickDeleteCurationButton(curation_id: number): delete the curation.
 
17. Header	 	 	
    * onSearch(keyword: string) : The keyword will be sent to search API, get the result, and redirect to the search result page.
    * onClickUser(user_id: number) :	Redirect to the user page of user_id.
 
 
#### Frontend Relations
The relations between components are as follows.
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/components_arrows.png)
 
#### Backend Design
| Model	| API            | GET      | POST     | PUT       | DELETE    |
|-------|----------------|----------|----------|-----------|-----------|
|User	|/sign_up        | X        |Create new user|X|X|
|	|/sign_in		| X |Log in      |X|X|
|	|/sign_out		|Get signed in user|Log out|X|X
|	|/user/:id		|Get an specified user info|X|X|X
| 	|/user/?searchWord=”key”|Get a specified users info|X|X|X
|Book	|/book		|X|Create new book|X|X
|	|/book/:id|Get a  specified book|X|X|X
|	|/book/?searchWord=”key”|Get book list by search word|X|X|X
|Short Review|/review_short|X|Create a new short review|X|X
|	|/review_short/:id|Get a specified short review|X|Edit a short review|Delete a short review
||/review_short/:id/like|Get the number of likes|X|Like a short review|Unlike a short review
||/review_short/?userID=”user_id”|Get short review list by user_id|X|X|X
||/review_short/?bookID=”book_id”|Get short review list by book_id|X|X|X
|Long Review|/review_long|X|Create a new long review|X|X
||/review_long/:id|Get a specified long review|X|Edit a long review|Delete a long review
||/review_long/:id/like|Get the number of likes|X|Like a long review|Unlike a long review
||/review_long/?userID=”user_id”|Get long review list by user_id|X|X|X
||/review_long/?bookID=”book_id”|Get long review list by book_id|X|X|X
|Phrase|/review_phrase|X|Create a new phrase review|X|X
||/review_phrase/:id|Get a specified phrase review|X|Edit a phrase review|Delete a phrase review
||/review_phrase/:id/like|X|X|Like a phrase review|Unlike a phrase review
||/review_phrase/?userID=”user_id”|Get phrase review list by user_id|X|X|X
||/review_phrase/?book_ID=”book_id”|Get phrase review list by book_id|X|X|X
|Curation|/curation|X|Create a new curation|X|X
||/curation/:id|Get a specified curation|X|Edit a curation|Delete a curation
||/curation/:id/like|Get the number of likes|X|Like a curation|Unlike a curation
||/curation/?searchWord=”key”|Get curation list by search word|X|X|X
||/curation/?userID=”user_id”|Get curation list by user_id|X|X|X
|Long Review Comment|/comment/long_review|X|Create a new comment|X|X
||/comment/long_review/:id|Get a specified comment|X|Edit a comment|Delete a comment
|Short Review Comment|/comment/short_review|X|Create a new comment|X|X
||/comment/short_review/:id|Get a specified comment|X|Edit a comment|Delete a comment
|Phrase Comment|/comment/phrase|X|Create a new comment|X|X
||/comment/phrase/:id|Get a specified comment|X|Edit a comment|Delete a comment
|Curation Comment|/comment/curation|X|Create a new comment|X|X
||/comment/curation/:id|Get a specified comment|X|Edit a comment|Delete a comment
|Library|/library|X|Create a new library|X|X
||/library/:id|Get a specific library|X|Edit a library|Delete a library
|Follow|/follow/|X|Follow a user|X|X
|           |/follow/?follower=”follower_id”|Get a followee list of this follower|X|X|Delete a followee 
|           |/follow/?followee=followee_id”|Get a follower list of this followee|X|X|X
 
#### Implementation Plan
| page           | feature                                                      		| difficulties | time(mins) | sprint | person                 | Challenge |
| -------------- | ---------------------------------------------------------------------------- | ------------ | ---------- | ------ | ---------------------- | --------- |
| Signin	 | User can signin								| 0.5	       | 60	    | 2      | 최한결		      |		|
| SignUp	 | User can signup								| 1	       | 90	    | 2	     | 황한메, 송화평
| Main           | All page routing                                             		| 1            | 60         | 2      | 최한결                 |           |
| Search	 | User can search books							| 4	       | 300	    | 3	     | 최한결, 배유빈  | copying book data from Book search api to our backend
| Create review  | User can write review							| 1	       | 60	    | 3	     | 황한메		   |
| Book Detail    | User can see book detail							| 4	       | 240	    | 3      | 최한결, 송화평	     |
| Main		 | User can see feeds								| 3	       | 240	    | 3,4    | 최한결 		      | infinite scroll |
| Book Detail	 | User can make/edit/delete reviews						| 3	       | 180	    | 4	     | 배유빈		   |
| Book Detail    | User can store book in library						| 2	       | 120        | 4	     | 황한메		|
| Create Curation| User can create curation							| 4	       | 360	    | 4	     | 송화평, 최한결	   |
| User Page	 | User can see one's library							| 3	       | 180	    | 4      | 배유빈		   |
| Curation Detail| User can see other's book curation lists					| 2	       | 120	    | 4      | 송화평		|
| Main		 | User can create comments to feed article					| 1	       | 50	    | 5	     | 배유빈 
| Curation	 | User can see curation's lists						| 2	       | 120	    | 5	     | 황한메
| Search	 | User can search curations/users						| 3	       | 180	    | 5	     | 최한결
| Curation Detail| User can edit/delete curation						| 1	       | 60	    | 5      | 송화평
| User Page	 | User can follow other user							| 0.5	       | 50	    | 5      | 배유빈		|
| Create review  | User can cite book content by using OCR feature				| 3	       | 180	    | 6	     | 황한메		|
 
 
#### Testing Plan
1. Unit testing
  Every components and modules are subject to testing. By using the frameworks listed beneath, we will test implemented components and modules for each sprint. The test code coverage is expected to be higher than 70%. We plan to start unit testing from sprint 3.
    * React: Enzyme, Jest
    * Django: Python unit test
 
2. Functional Testing
  All APIs are subject to testing. By using the frameworks listed beneath, we will test the APIs on every possible functionalities they have. We plan to start functional testing from sprint 4.
    * React: Enzyme, Jest
    * Django: Python unit test
 
3. Acceptance & Integration Testing
  For acceptance testing, we will use Cucumber. Using the user stories written in sprint 1, we plan to start acceptance testing from sprint 5. Tool for acceptance testing For Integration testing, we will use 
    * Acceptance testing: Cucumber
    * Integration testing: subject to change

