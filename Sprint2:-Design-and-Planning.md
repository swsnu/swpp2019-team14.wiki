# BOOKSBRIDGE
## Design and Planning Document
### 2019/12/17, Rev. 2.0
 
### Team 14 Members
배유빈, 송화평, 최한결, 황한메
 
### System Architecture
Below is simple drawing of the system architecture of our service. We included major components, and excluded trivial features in View and trivial tables in Model. One thing to note is that we serd Kakao Book API to get search results when user search a book. 
 
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/system%20architecture.png)

**Below is the complete drawing of our service after implementation and deployment:**


 ![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/screenshots/system.png) 
Details of above architecture will be explained in the following sections.
 
### Model
Here is the **first draft** of ER(Entity Relationship) diagram for model design.
 
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/er%20diagram.png)
 
And **we changed the model design of our project like below:**

![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/new_erd_1217.png)

We merged Long Review, Short Review and Phrase into Article, and differentiated between these three with boolean fields. Also we added Profile and Alarm Model. One thing to note about ArticleComment and CurationComment is that we implemented them by inheriting from Comment Model.

We use Crow Feet style to the draw ER diagram, and the notations mean as follows. (http://www2.cs.uregina.ca/~bernatja/crowsfoot.html)
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/crowfeet.png)
 
We have shown cardinality between tables(mainly one-to-many), and the exact locations of lines show the relationship between primary keys and foreign keys between tables. We utilized above ER diagram to implement actual database in Django. 
 
### View
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/1.png)
![](https://github.com/swsnu/swpp2019-team14/blob/master/wiki/2.png)
 
The functionality and the requirement for each page are as follows.
1. Sign in page (/sign-in)
    * Sign in a user.
    * Get ‘username’, ‘password’ as user inputs, and auto_login as option.
    * If auto_login is set, it will save the sign-in information in the user's local computer as cookie.
    * Navigate to the main feed page if ‘submit’ button is pressed authentication is processed normally.
    * This page is the only page accessible to the users who are not yet signed in (Not signed-in users will be redirected to the sign in page with no exception).
 
2. Sign up page(/sign-up) 
    * Sign up a new user.
    * Get ’email’, ’id’, ‘username’, ’nickname’, ‘password’ as user inputs
    * If the user clicks ‘sign up’, the user will be navigated to the sign in page.
    * If the user inputs does not satisfy sign up conditions, a warning will pop up.
 
3. Main page(/main)
    * In main page, latest articles appear in latest order. 
    * Short reviews and phrase reviews will be shown intact, but long reviews will be truncated. Truncated long reviews has ‘More’ button in lower right part of the feed to navigate the user to the detail page.
    * In lower part of each feed, there is an icon which indicates ’like’ of each review. Next to it is a number which shows the number of likes it has.
    * If heart icon is pressed, it is considered to be ‘liked’
    * If profile picture of the user who owns the feed is pressed, the user will be redirected to the user page.
    * If ‘write review’ banner underneath the search bar is clicked, the user will be redirected to review write page.
    * If ‘curation’ banner underneath the search bar is clicked, the user will be redirected to curation main page.
    * If the logo on upper left part of the page is clicked, the user will be redirected to the main page. Naturally, if the button is pressed on the main page, it will work the same as refreshing.
    * User can perform search using the search bar on the top of the page. If a search request is sent, the user will be redirected to the search page.
    * The page adopts infinite scroll. If reached the bottom, a constant amount of feeds (10 of them) will be fed to the page. 
 
4. Search(/result/search=:keyword/:page)
    * If the search keyword is put in, the result will be shown in three sections: books, users, curations. More results can be shown by clicking the pagination below.  
    * If pagination button in book section is clicked, the user will be redirected to the corresponding paginated page. (‘/result/search=:keyword/:page’)
    * If a specific book cover is clicked, the user will be redirected to the book detail page (/book/:book_id). If a specific user profile picture is clicked, the user will be redirected to the user page (/page/:user_id), and if a specific curation is clicked, the user will be redirected to the curation detail page (/curation/:curation_id).
    * The page adopts infinite scroll. If reached the bottom, a constant amount of feeds will be fed to the page. 
    * The page has 3 tabs which represents book search results, curation search results, and user search results. Clicking a tab opens the tab to view the corresponding search results.
 
5. Book detail (/book/:book_id/)
    * On the upper part of the detail page is shown basic description on the book provided by Kakao Book API. (title, author, published date, publisher, isbn)
    * Right beneath the description part are 'create review' button, 'add to library' button, and 'like a book' button. Clicking 'create review' button will redirect the user to the corresponding create review page. Clicking 'add to library' button will pop up a modal where user can add the book to a library, or even create a new one if needed. Clicking 'like a book' button will 'like' the book and subscribe it.
    * There are 4 tabs on the lower part of the page. They are Summary, Long Review, Short Review, and Phrase. Summary tab shows the summary information retrieved from the API. Long Review, Short Review, Phrase tab show the list of the corresponding reviews on the book.
    * For all reviews, there will be 'like' button and number of the 'likes' each review has. Clicking it will 'like' or 'unlike' the review.
    * For all reviews, if the user is same as the writer of the review, edit/delete button will appear.
    * For all reviews, profile pictures, usernames, IDs of users will appear. If a profile picture is clicked, the user will be redirected to the user page. 
    * For long reviews, clicking the review will redirect the user to the corresponding review detail page.
 
6. User page (page/:username/)
    * On the upper part of the user page is shown the profile picture, username, nickname, introduction text and follow information. if the owner of the user page is the user him/herself, there will be an edit button.
    * Clicking the follow information pops up a modal that shows who followed the owner of the page, and whom the owner of the page is following.
    * Clicking the edit button enables the user to edit his/her profile. Users can edit their profile picture, nickname, and introduction text.
    * On the lower part of the user page is shown the list of reviews and curations that the owner created, and list of books, reviews, and curations that the owner liked. Clicking each of them will trigger to do the appropriate action for each components.
 
7. Library (page/:username/library/)
    * This page shows the list of libraries the user has created.
    * Each library has edit/delete button, and shows up to 5 books the library contains, in the timely order.
    * Clicking ‘create a library’ button will pop up a modal where user can make a library, where an input to the library name and another modal button called 'Select book' resides. Clicking the 'Select book' button will again pop up another modal where user can search for books to add a book to the library the user is creating. Added books will be shown in the modal. If user wishes to delete a book from the library currently being created, user can simply click 'x' button.
    * Clicking a book cover from each library will trigger the user to be redirected to the following book detail page.
 
9. Review write (review/create/)
    * Clicking ‘select book’ button will pop up a modal where user can search a book to write a review about.
    * Whether the review is a short review, long review, or a phrase review is determined by checking in a radio.
    * No blank title or blank content will be allowed.
    * For long and short review, an indicator of current content length will appear. If short review is more than 140 characters or long review is less than 140 characters, the indicator will turn red. In this case, user can not submit the review.
    * Users may make user of OCR feature by clicking 'extract text' button. This will trigger a modal pop-up. In the modal, user can upload an image file from which text will be extracted. User may copy it to the clipboard and write it to the content.
    * Checking 'prevent spoiler' checkbox, which only exists in long and short review, will make the review with covered content unless mouse hovers on it. This will prevent readers from reading potential spoiler content.
    * Clicking ‘submit’ button will register the review.
 
10. Review edit (review/edit/:review_id/)
    * The layout and features are identical to the review create, except that user may not re-select the book and the type of the review. 
    * Only long reviews can be edited here.
    * Title and content are already filled in.
 
11. Review detail (review/:review_id/)
    * Only long reviews are dealt with here.
    * The title is shown at the top. Then user profile and the time when the review was created follow. Simple book information and content is the next.
    * If the user is identical to the owner of the review, edit button and delete button will be shown.
    * The number of ‘like’ and a button for it exist.
    * Component for comments is located in the lower part.
    * For each comment, profile picture, user name, created time, content are shown. If either the picture or user name is clicked, the user will be redirected to the user page. If the user is identical to the comment owner, edit and delete buttons will appear.
 
12. Curation feed (/curation/)
    * This page adopts infinite scroll.
    * If a book component is clicked, the user will be redirected to the corresponding book detail.
    * For each curations, book covers will be automatically rotated in each 5 seconds.
    * The title and the description of the curation are shown.
    * The time when the curation was generated and the number of ‘like’ is shown for each curations.
 
13. Curation write (/curation/create)
    * There is a text input for the title and the description.
    * Clicking 'select books' button triggers a modal to pop up.
    * In the modal, user may add books to the curation to be created in 3 ways: by searching it directly, adding a whole library, and from the books the user previously liked. The tab for these exists in the leftmost part of the screen. The added books are shown in the right part of the screen, and clicking each book will remove it from the curation.
    * Clicking ‘close’ button will add the books in the right part of the screen to the curation
    * User may put in comment for each book, which serves as a short description on the book. User may leave this part untouched.
    * Clicking ‘curation create’ button will submit the curation to the backend, and the user will be redirected to the corresponding curation detail. 
    * If nothing is written, clicking ‘submit’ will trigger nothing.
 
14. Curation edit (/curation/:user_id/:curation_id/edit)
    * Identical to curation write, except that existing values are already in the input areas. 
 
15. Curation detail (/curation/:user_id/:curation_id)
    * Clicking a book cover will redirect the user to the corresponding book detail page. 
    * Clicking an user’s profile picture will redirect the user to the user page of the corresponding user.
    * There is a component for the list of the comments for a curation. This works as the same of those in review detail page.
 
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
|User	|/user        | X        |Create new user|X|X|
|	|/sign_in		| X |Log in      |X|X|
|	|/sign_out		|Log out|X|X|X
|	|/user/:id		|Get an specified user info|X|X|X
| 	|/user/?searchWord=”key”|Get a specified users info|X|X|X
|Book	|/book/:id|Get a  specified book|X|X|X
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
||/comment/long_review/?reviewID="review_id"|Get specified comments by review ID|X|X|X
|Curation Comment|/comment/curation|X|Create a new comment|X|X
||/comment/curation/:id|Get a specified comment|X|Edit a comment|Delete a comment
||/comment/curation/?curationID="curation_id"|Get specified comments by curation ID|X|X|X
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

