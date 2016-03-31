_**THINGS:**_

**US 01.01.01 & US 08.01.01**

> As an owner, I want to add a thing in my things, each denoted with a clear, suitable description.
> As an owner, I want to define new things while offline, and push the additions once I get connectivity.

Inside User page, click on the '+' button opens to activity to input a book object with a Title and Description (possibly Genre, author, etc).

|Case Name|Add Book|
|----|--------------|
|Participating Actors|Owner 
|Goal|Add Book to list of owned Books|
|Trigger|Owner Clicks on '+' button
|Precondition|Owner inside User page and wants to add book|
|Postcondition|On Success, book is added to user's list of owned books, and is available for bidding
|Basic Flow|  |
|1|Owner is inside User Page
|2|Owner clicks '+' to add book|
|3|System opens new page with entry spaces for Title and Description
|4|Owner enters title and description|
|5|Owner clicks 'add'
|6|book is added to user's list of owned books, and is available for bidding|
|Exceptions| 
|4.0|Owner doesn't enter data|
|4.1|Owner clicks 'add'
|4.2|Error message telling owner the entry must fill title and description|
|6.0|User is offline
|6.1|System displays a page which allows the owner to input a book's information.
|6.2|Owner clicks on 'SAVE'
|6.3|The information is saved
|6.4|System is Online.
|6.5|The new item is added.

User Tests:
* Try to add a new book with no name or description : System should notify that the fields are empty.
* Click '+' , then cancel entry : System should return to user page without changing anything.

**US 01.02.01, US 01.03.01 & US 09.03.01**

> As an owner, I want to view a list of all my things, and I want to view one of my things, with its description, photo and status.

Inside User page, click on 'My Books' button, it will show a list of books with Title, Status (by color: green, yellow, red) and a description. Inside the List, select an item and it will direct to an item page showing Status, Photo and Description (possibly with a list of bidding record)

|Case Name|View Books and description|
|----|--------------|
|Participating Actors|Owner 
|Goal|Show list of owner's items with status and description and show selected book description, photo and status on separate page|
|Trigger|Owner clicks on 'My Books' then Owner clicks on one item while on 'My Books' page
|Precondition|Owner inside User page and wants to view own books, then a more detailed description|
|Postcondition|On Success, list of books with title, status, and description will be shown then page with one book description, bidding list if it has occurred, photo and status will be shown
|Basic Flow|  |
|1|Owner is inside 'My Books'
|2|Owner clicks 'My Books' to view books|
|3|System opens 'My Books' page, where each book is listed with a title, status, and description
|4|Owner is on 'My Books' and selects one book in the list
|5|Owner is directed to the selected book page with a further description, photo and status displayed|
|Exceptions| 
|3.0|There are no listed books|
|3.1|System displays 'No books found'

User Tests:
* try to view the my books list when the owner owns no books : System should display an empty list with a background suggesting to add some books.


**US 01.04.01**
> As an owner, I want to edit a thing in my things.

Inside the Item page, click on 'Edit' to make changes.

|Case Name|Edit Book Description|
|----|--------------|
|Participating Actors|Owner 
|Goal|Edit selected book description on separate page|
|Trigger|Owner clicks on 'Edit' button on item description page
|Precondition|Owner inside unique book description page|
|Postcondition|On Success, editable page containing information on selected book page will open
|Basic Flow|  |
|1|Owner is on main page and clicks 'User Account'
|2|Owner clicks 'My Books' to view books|
|3|Owner is on 'My Books' and selects one book in the list
|4|Owner is directed to the  selected book page|
|5|Owner clicks 'Edit' button at the bottom of the page
|6|Owner is directed to editable description page where they can edit and change book information|
|Exceptions|
|6.0|Owner deletes one field of information to leave it blank and clicks save
|6.1|Owner is prompted to fill the empty boxes|

User Tests:

* click edit, erase all data from the textboxes, press save : System should System should notify that the fields are empty, and suggest if the user wants to delete the entry.

* click edit, cancel editing : System should discard all changes to the textboxes, and return to the list.

**US 01.05.01**
> As an owner, I want to delete a thing in my things

Inside the Item page, click on 'Delete' to make remove item from the List.

|Case Name|Delete Book Entry|
|----|--------------|
|Participating Actors|Owner 
|Goal|Delete selected book description|
|Trigger|Owner clicks on 'Delete' button on item description page
|Precondition|Owner inside unique book description page|
|Postcondition|On Success, Book entry will be removed and no longer in the 'My Books' list
|Basic Flow|  |
|1|Owner is on main page and clicks 'User Account'
|2|Owner clicks 'My Books' to view books|
|3|Owner is on 'My Books' and selects one book in the list
|4|Owner is directed to the  selected book page|
|5|Owner clicks 'Delete' button at the bottom of the page
|6|Owner is prompted with an "Are you sure?" message with yes and no options.|
|7|Owner clicks 'yes'
|6|Owner is directed back to 'My Books' page, with the chosen book deleted|
|Exceptions|
|-----||

User Tests: 
* click delete, click 'no' in "are you sure?" popup : System should return to book view without deleting.

_**Status**_

**US 02.01.01**
> As an owner or borrower, I want a thing to have a status of one of: available, bidded, or borrowed.

In any list of books, a book list item would show a colored circle indicating the status: Green = available, Yellow = Bidded, Red = borrowed. 

|Case Name|View Status|
|----|--------------|
|Participating Actors|Any user 
|Goal|Know status of a book|
|Trigger|The availability is set according to the biddings and the owner
|Precondition|User in any list of books|
|Postcondition|User knows availability of the book
|Basic Flow|  |
|1|User is in any list of books
|2|User finds wanted book|
|3|User sees colored circle indicator
|4|User refers to legend at top of page|
|5|User knows Availability
|Exceptions| 
|-----||

_**USER PROFILE:**_

**US 03.01.01**
> As a user, I want a profile with a unique username and my contact information.

In User Profile page, it shows username and contact info. 

|Case Name| User Contact Information|
|----|--------------|
|Participating Actors| User 
|Goal| Get to the user profile with username and contact information|
|Trigger| User clicks on "User Profile" button
|Precondition| User has a profile|
|Postcondition| User has updated his or her profile
|Basic Flow|  |
|1| User is on main page 
|2| User clicks on 'User Profile' button|
|3| System opens new page with more user information
|Exceptions| 
|-------|

**US 03.02.01**
> As a user, I want to edit the contact information in my profile.

In User Profile page, click on 'Edit' to edit contact information.

|Case Name| Edit User Profile |
|----|--------------|
|Participating Actors| User
|Goal| User can edit his or her profile |
|Trigger| User clicks on 'Edit' |
|Precondition| User inisde Profile age and wants to edit the informtion |
|Postcondition| On Success, user profile is edited
|Basic Flow|  
|1| User is one Profile page|
|2| User clicks on 'Edit' button|
|3| System changes the page to Editing view|
|4| User changes contact infomation |
|5| User clicks 'Save'|
|6| Profile is updated with the view of edited info|
|Exceptions| 
|4.0| Owner leaves info blank and clicks save
|4.1| System prompts owner to fill empty boxes

User Tests:

* click edit, erase all data from the textboxes, press save : System should System should notify that the fields are empty, and suggest that is not allowed.

* click edit, cancel editing : System should discard all changes to the textboxes, and return to the User profile.


**US 03.03.01**
>As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.

In the List, each item has owner's user name besides and click on th user name to show owner's contact information.

|Case Name| Item listed with Username|
|----|--------------|
|Participating Actors| User
|Goal| Get more information about the owner of the listed items|
|Trigger| User clicks on the username besides the item on the list
|Precondition| User is on a page with a List of items|
|Postcondition| User has the owner's contact info from selected item
|Basic Flow|  |
|1| User is on the List page|
|2| User clicks on the username along side with an item |
|3| System changes the view to a picture of the item and owner's contact information below the picture|
|Exceptions| 
|-------|


_**SEARCHING:**_

**US 04.01.01 & US 04.02.01**
>As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed  with its description, owner username, and status.

In Search page, user inputs keywords to show a list of available items with either green or yellow status. In list of all available items, user clicks the desired book to see it's description, along with availability and owner

|Name| Seach by Keyword and Select|
|----|--------------|
|Participating Actors| User
|Goal| User find a list of avaliable items by input keywords and User selects an available item to see the status and info |
|Trigger| User clicks on 'Search' button and clicks on item|
|Precondition| User is inside the Search page with EditView for input then on a searched page with a list of available items |
|Postcondition| On Success, user finds a list of avaliable items on the page and finds correct item.
|Basic Flow|  
|1| User is on Search page|
|2| User types in keywords and clicks on 'Search' button|
|3| System takes in inputed keywords and shows on a page with a list of avaliable items with green or yellow status besides each item|
|4| User clicks on an item to select the item|
|5| System takes user to selected item page with item's information and status of green or yellow|
|Exceptions| 
|2.0|Keyword results with no item|
|2.1|Message showing 'zero item please search again'

User Tests:

* click search with no input : System should display "no results found" background with the search bar still on top.
* search for keywords that are known to not exist in the system : System should display "no results found" background with search bar still on top.

_**BIDDING:**_

**US 05.01.01**
>As a borrower, I want to bid for an available thing, with a monetary rate (in dollars per hour).

In the thing's page, user clicks bid, and a pop-up appears to decide the monetary rate. after the rate is entered, the user clicks "bid" to bid on the item with the inputed rate.

|Case Name|Add Bid|
|----|--------------|
|Participating Actors|Borrower
|Goal|Add bid to book|
|Trigger|Owner clicks on 'Bid' button on item description page
|Precondition|Owner inside unique book description page|
|Postcondition|On Success, bid will be placed on book, and displayed on item description page
|Basic Flow|  |
|1|Borrower is on main page and clicks 'Search'
|2|Borrower clicks on desired book|
|3|Borrower clicks on 'Bid' at the bottom of the selected item description page
|4|A window pops up to enter monetary bid|
|5|Borrower clicks 'Bid' on popup window
|6|Owner is directed back on book page with their bid added to list of bids on the book's description page|
|Exceptions
|5.0|Borrower bids 0, or less than the current highest bid|
|5.1|Pop up warning tells the borrower what the minimum bid is acceptable|

User Tests:

* click bid with no rate in the textbox : System should notify that the field is empty.
* click bid , then cancel entry with or without input : System should return to book page without processing the bid.


**US 05.02.01**
>As a borrower, I want to view a list of things I have bidded on that are pending, each thing with its description, owner username, and my bid.

Borrower in user profile, borrower clicks on 'my bids' button', borrower is shown list of stuff that they have bidded on

|Case Name|View Bids|
|----|--------------|
|Participating Actors|Borrower
|Goal|View Bids|
|Trigger|Owner clicks on 'My Bids' button
|Precondition|Owner inside user profile|
|Postcondition|On Success, borrower shown list of made bids on books
|Basic Flow|  |
|1|Borrower is on main page and clicks 'User Profile'
|2|In user profile, borrower clicks on 'My Bids'|
|3|Borrower is brought to page with list of books they have bidded on
|Exceptions
|3.0|Borrower has made no bids, page shows "no Results found"|

User Tests:

* user has not bid on anything, clicks my bids : System should display "no results found" background.

**US 05.03.01**
>As an owner, I want to be notified of a bid.

When borrower places bid, owner receives a push notification saying that the book has a new bid placed on it. clicking the notification will send the owner to the book's page showing the bids on it.

|Case Name|View New Bid|
|----|--------------|
|Participating Actors|Owner
|Goal|View New Bid|
|Trigger|Owner clicks on new bid push notification
|Precondition|Borrower makes bid|
|Postcondition|New bids are viewed
|Basic Flow|  |
|1|Owner views push notification on lock screen or while using phone
|2|Owner clicks push notification to view bid information regarding the one notified of|
|3|Owner is brought to books description page, to view current list of bids made on their book
|Exceptions| 
|-------|

**US 05.04.01**
>As an owner, I want to view a list of my things with bids.

Owner in user profile, owner clicks on my books 'library', owner clicks on filter-by, owner gets a popup asking to choose any/all of 3 filters corresponding to the status, owner chooses 'Bidded' and 'ok', owner is shown list of only books that have a bidded status

|Case Name|View Bidded Book's information|
|----|--------------|
|Participating Actors|Owner 
|Goal|Owner finds the information on a list of the books that he or she has received bids for. |
|Trigger|Owner clicks on 'library' button then clicks on 'filter-by'
|Precondition|Owner inside User profile|
|Postcondition|On Success, owner gets to see his or her books' bids and information |
|Basic Flow|  |
|1|Owner is inside User Profile page
|2|Owner clicks on 'Library' button|
|3|System directs to filtering page with a pop up message for owner to choose the filtering criteria|
|4|Owner can choose from the filter options of 'bidded', and 'ok'.|
|5|Upon clicking the button 'ok', system shows a list of books that have received bids. 
|6|Owner can click on any item and systems directs to the item's page with description and bids|
|Exceptions| 
|-----|

User Tests:
* user has no bids on any of their books, filters by bidded : System should display "no results found" background.

**US 05.05.01**
>As an owner, I want to view the bids on one of my things.

Owner in my books 'library', owner selects book to view, book page is shown. If book is bidded on, the book page shows the bids.

|Case Name|View Book|
|----|--------------|
|Participating Actors|Owner
|Goal|View Book|
|Trigger|Owner clicks on particular book to view 
|Precondition|Owner on list of 'my books'|
|Postcondition|On Success, owner shown description of book and bidding activity
|Basic Flow|  |
|1|Owner is on main page and clicks 'User Profile'
|2|In user profile, owner clicks on 'My books'|
|3|Owner clicks book
|4|Owner is able to view particular book page and if bidded on, all the bidding activity|
|Exceptions| 
|-------|

User Tests:
* user opens a book with no bids on it: system shows book is available

**US 05.06.01**
>As an owner, I want to accept a bid on one of my things, setting its status to borrowed. (Any other bids are declined.)

Owner in book page, owner selects bid, popup appears asking to accept or decline, owner chooses accept, book is set to borrowed, all other bids auto decline, borrower receives notification that bid has been accepted.

|Case Name|Accept Bid|
|----|--------------|
|Participating Actors|Owner
|Goal|Accept a bid|
|Trigger|Owner selects bid
|Precondition|Owner inside book page|
|Postcondition|On Success, book is marked as borrowed, and borrower is notified
|Basic Flow|  |
|1|Owner is on main page and clicks 'User Profile'
|2|In user profile, owner clicks on 'My Books'|
|3|Owner clicks on one book and is brought to page with all bidding progress
|4|Owner clicks on bid|
|5|Pop-up asks owner if they want to accept or decline, and chooses accept
|6|Book is marked as borrowed and borrower receives notification that bid was accepted|
|Exceptions
|3.0|no bids made, nothing to select|

**US 05.07.01**
>As an owner, I want to decline a bid on one of my things.

Owner in book page, owner selects bid, popup appears asking to accept or decline, owner chooses decline, bid removed from bids list, borrower receives notification saying that the bid was declined

|Case Name|Decline Bid|
|----|--------------|
|Participating Actors|Owner
|Goal|Decline a bid|
|Trigger|Owner clicks bid
|Precondition|Owner inside book page|
|Postcondition|On Success, bid is removed from list, bidder is notified
|Basic Flow|  |
|1|Owner is on main page and clicks 'User Profile'
|2|In user profile, owner clicks on 'My Books'|
|3|Owner clicks on one book and is brought to page with all bidding progress
|4|Owner clicks on bid|
|5|Pop-up asks owner if they want to accept or decline, and chooses decline
|6|Bid removed from list|
|Exceptions
|3.0|no bids made, nothing to select|
|6.0|declined bid was only bid made
|6.1|book now set to available|

_**BORROWING:**_
**US 06.01.01**
>As a borrower, I want to view a list of things I am borrowing, each thing with its description and owner username.

Borrower in user page, borrower clicks on 'borrowed books', list with all currently borrowed books is shown,user clicks on book to see description, owner, and rate at which the book is borrowed

|Case Name|View Borrowed Books|
|----|--------------|
|Participating Actors|Borrower
|Goal|View books being borrowed|
|Trigger|borrower clicks 'borrowed books'
|Precondition|Owner inside user page|
|Postcondition|On Success, user can see list of books they are currently borrowing
|Basic Flow|  |
|1|Borrower is on main page and clicks 'User Profile'
|2|In user profile, borrower clicks on 'Borrowed Books'|
|3|Borrower clicks on one book and is brought to page with all books being borrowed
|4|Borrower clicks on one book|
|5|Borrower can view the books description, owner and the rate at which they are borrowing the book
|Exceptions
|3.0|borrower is borrowing no books yet|
|3.1|system shown no books

User Tests:

* user has not borrowed anything, clicks borrowed books : System should display "no results found" background.

**US 06.02.01**
>As an owner, I want to view a list of my things being borrowed, each thing with its description and borrower username.

Owner in user profile, owner clicks on my books 'library', owner clicks on filter-by, owner gets a popup asking to choose any/all of 3 filters corresponding to the status, owner chooses 'Borrowed' and 'ok', owner is shown list of only his books that have a borrowed status, owner clicks on book to see description, borrower, and rate.

|Case Name|View Lent out Book's information|
|----|--------------|
|Participating Actors|Owner 
|Goal|Owner finds the information on a list of the books that he or she has lent out. |
|Trigger|Owner clicks on 'library' button then clicks on 'filter-by'
|Precondition|Owner inside User profile|
|Postcondition|On Success, owner gets to see his or her books' lent out status and information |
|Basic Flow|  |
|1|Owner is inside User Profile page
|2|Owner clicks on 'Library' button|
|3|System directs to filtering page with a pop up message for owner to choose the filtering criteria|
|4|Owner can choose from the filter options of 'status', 'borrowed', and 'ok'.|
|5|Upon clicking the button 'ok', system shows a list of books with status of each item. 
|6|Owner can click on any item and systems directs to the item's page with description, borrower, and rate
|Exceptions| 
|-----|

User Tests:

* user has no books being borrowed, filters his book list by borrowed: System should display "no results found" background.

_**RETURNING:**_

**US 07.01.01**
>As an owner, I want to set a borrowed thing to be available when it is returned.

Owner in my books 'library' list, owner clicks on borrowed book, owner clicks on returned, book is set to available and the bid rate is cleared.

|Case Name|Returned Item |
|----|--------------|
|Participating Actors|Owner 
|Goal|Owner cleared the status and bid rate of a returned book |
|Trigger|Owner clicks on 'Returned' button
|Precondition|Owner inside the 'Library' page|
|Postcondition|On Success, owner cleared a book's status and bid rate. |
|Basic Flow|  |
|1|Owner is inside Library page.
|2|Owner clicks on an item then clicks on 'Returned'.
|3|The book becomes available and the bid rate is reseted. 
|Exceptions| 
|-----|


_**PHOTOGRAPHS:**_

**US 09.01.01**
> As an owner, I want to optionally attach a photograph to a book listing of mine

Inside the Item page, click on 'Edit' to make changes.

|Case Name|Add Book Photo|
|----|--------------|
|Participating Actors|Owner 
|Goal|Add photo to book description|
|Trigger|Owner Clicks on 'Edit' button
|Precondition|Owner inside book description page, Has device with camera|
|Postcondition|On Success, book photo is attached to book description page
|Basic Flow|  |
|1|Owner is inside 'My Books' page
|2|Owner clicks on one book listing |
|3|System opens new page with full book description
|4|Owner clicks on 'Edit' |
|5|System opens editable book description page and owner clicks 'Add Photo'
|6|System opens external camera and does not return until photo is taken and accepted|
|7|Owner clicks 'Save' to save edited description
|8|System adds photo and returns to book description page|
|Exceptions| 
|4.0|Owner doesn't add photo|
|4.1|system returns to editable book description page
|5.0|User is offline
|5.1|System opens camera to take and choose
|5.2|Owner clicks on 'SAVE'
|5.3|The information is saved
|5.4|System is Online.
|5.5|The new photo is added.

**US 09.02.01**
> As an owner, I want to delete any attached photograph for a thing of mine.

Inside the Item page, click on 'Edit' to make changes.

|Case Name|Delete Book Photo|
|----|--------------|
|Participating Actors|Owner 
|Goal|Delete photo from book description|
|Trigger|Owner Clicks on 'Edit' button
|Precondition|Owner inside book description page|
|Postcondition|On Success, book photo is removed from book description page
|Basic Flow|  |
|1|Owner is inside 'My Books' page
|2|Owner clicks on one book listing |
|3|System opens new page with full book description
|4|Owner clicks on 'Edit' |
|5|System opens editable book description page and owner clicks 'Delete Photo' underneath the photo
|6|Owner clicks 'Save' to save edited description|
|8|System deletes photo and returns to book description page|
|Exceptions| 
|5.0|User is offline
|5.1|User clicks 'Delete Photo' underneath the photo
|5.2|Owner clicks on 'SAVE'
|5.3|The information is saved
|5.4|System is Online.
|5.5|The photo is deleted.


_**LOCATION:**_

**US 10.01.01**

> As an owner, I want to specify a geo location on a map of where to receive a book, when I accept a bid on a book

After owner clicks 'Accept Bid' button on a particular bid, the owner will be directed to a google map where they can select the place they wish for the book to be picked up 

|Case Name|Specify Pickup Location|
|----|--------------|
|Participating Actors|Owner
|Goal|Specify Book Pickup Location on Map|
|Trigger|Accept Bid
|Precondition|Owner has Google Maps app|
|Postcondition|On Success, pickup location marked and saved on book description page only for borrower to see
|Basic Flow|  |
|1|Bid is accepted
|2|Book is marked as borrowed and borrower receives notification that bid was accepted|
|3|On book page, owner clicks button 'Select Pickup Location'
|4|Owner is directed to google maps where they select the location|
|5|Owner clicks done and is brought back to book page, with their location saved
|Exceptions
|5.0|owner clicks done but hasn't selected location
|5.1|pop up reminds owner they must select location to continue|

**US 10.02.01**

> As a borrower, I want to view the geo location of where to receive a book I will be borrowing. 

After owner clicks 'Accept Bid' button on a particular bid, they will be able to view the geolocation of the loaner's desired pickup location on a google map. 

|Case Name|View Pickup Location|
|----|--------------|
|Participating Actors|Borrower
|Goal|View Book Pickup Location on Map|
|Trigger|Borrower's book bid is accepted
|Precondition|Borrower has Google Maps app|
|Postcondition|On Success, pickup location marked and saved on book description page 
|Basic Flow|  |
|1|Bid is accepted
|2|Book is marked as borrowed and borrower receives notification that bid was accepted|
|3|Borrower on book page, clicks 'View Pickup Location'
|4|Borrower is directed to google maps where they can view the location|
|5|Owner clicks done and is brought back to book page
|Exceptions
|3.0|Borrower clicks button but does not have google maps
|3.1|App reminds borrower they cannot view the location without Google maps, must download to continue|

**WOW**

> As a user, I want the app to be in the same language as my phone, or English if language not supported. 
(Languages supported: English, Arabic, French.) 

When the app begins to run on the phone, the user will be able to view in Arabic or French according to the language of his or her phone. Otherwise, the app is running in English. 

|Case Name|Display Language|
|----|--------------|
|Participating Actors|User
|Goal|Using the app in English, Arabic or French|
|Trigger|Click to run the app|
|Precondition|The language chosen in user's phone other than English|
|Postcondition|On Success, the app is running in Arabic or French or English 
|Basic Flow|  |
|1|User's phone language is set to Arabic, French or other languages besides English.
|2|User clicks to run the app.|
|3|The app starts in Arabic or French or English for languages not supported.
|Exceptions
|3.0|The app is not able to display properly by the specified language.
|3.1|The app results in errors while it's running on the phone |