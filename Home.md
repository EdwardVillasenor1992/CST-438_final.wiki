Welcome to the CST-438_final wiki!

# Name: LookBook.

# Team members:
### Eduardo Villasenor/ Testing manager
* email:evillasenor@csumb.edu 
* github username: https://github.com/EdwardVillasenor1992
* slack username: @Edward

### Erhan Mikael Sanlioglu/ System Engineer
* Email: Esanlioglu@csumb.edu
* Github: https://github.com/Sanlioglu
* Slack: @erhan

### Carlos Garcia/ Project Manager
* email:cargarcia@csumb.edu 
* github username: garc2586
* slack username: garc2586

### Brieg Oudea/ Software architect
* email:boudeacoumar@csumb.edu
* github: https://github.com/OudeaBrieg
* Slack: @Brieg Oudea

# Deliverables:
* Lookbook is a mobile application that can give reviews on searched books and filter items based on certain categories. It will allow users to log in to an account and save books to a must-read list. Furthermore, the user will be able to use a location to be able to find bookstores in the area.

# Motivation:
* To allow users to easily find book reviews and bookstores in the given area.

# Approach and Technologies:
### Approach:
* The first thing that we need to do is build a framework for the application.
* we need to add functionality to the application so that the user can navigate through it.
* use an API in order to review searched books.
* Another API will be used in order to find locations
### Technologies:
* Android Programming
The bulk of the work will be written in android programming in order to create a mobile application.
* Google books API
Google books API will allow for users to see searched books 
* Google maps API.
Google maps API will give locations in which the user can see 
* Room
Room will allow us to store information on the mobile device in order to save a list of books that the user is interested in reading.

# Dependencies and risks:
* If we cant get any of the API's to work than the app is basically useless.
* one risk is if we don't finish on-time.
* another risk is if the app does not work as its suppose to.
* If we are a team member short.
* If the project is too big.

# Milestone 1:
* build a framework to give a feel for the app. This would allow us to add or take away things that the project requires. This would also give us the opportunity to design the app the way we'd like. 

# Milestone 2:
* Getting the API's to work properly in order to display the searched book would be the biggest milestone. If we can manage that the bulk of the app will be completed. Because the API's are the most important the app would be useless without it.

# Milestone 3:
* The finishing touches would be that the app will be easy to navigate and work properly so that the design can help the user to use the application. without any trouble.

# User stories 
### User story #1) As a user, I should be able to search for books using ISBN-10/13 so that I can be able to find the exact book I’m looking for.
* Input area where I can type in ISBN-10
* Input area where I can type in ISBN-13
* When I click on the search button, input area is cleared, and my book will show up
* When I press enter, input area is cleared, and my book will show up
* My book will show up instantly after pressing enter or clicking on the search button

### User story #2) As a user, I should be able to search for books using the name of the book so that I can be able to find the book I’m looking for if I don’t know the ISBN-10/13
* Input area where I can type in the name of the book 
* When I click on the search button, input area is cleared, and my book will show up
* When I press enter, input area is cleared, and my book will show up
* My book will show up instantly after pressing enter or clicking on the search button
* Books with different editions will also show up

### User story #3) As a user, I should be able to add my book to a list so that I can have it on my phone for later use. 
* I should be able to have a list of my favorite books
* I should be able to sort my books on my list
* When I click on “Add to list” it should be saved in my list
* I should be able to remove a book from my list
* Updates in my list should happen in real time

### User story #4) As a user, I should be able to find bookstores in my area so that I can be able to go there and purchase books.
* Input area where I can type in my current location
* When I click search stores, I should get a list of bookstores in my area
* When I press enter, I should get a list of bookstores in my area
* I should be able to see the opening hours for the stores
* I should be able to see the address for the stores

### User story 5#) As a user, I should be able to get reviews on the book I’m searching for so that I can be able to decide whether I want it or not.
* When I type in the name of the book it should show me the reviews on that book
* When I type in the ISBN-10/13 it should show me the reviews on that book
* I should be able to sort the reviews form 1-5 stars
* I should be able to see how many reviews there is for that book
* I should be able to see the most recent reviews 

### User Story #6) As a user, I should be able to have a link for the book that I looked up that takes me to the Amazon bookstore so that we can have the option to buy that book.
* Link should be the book title 
* Link should redirect to amazon book store
* Links that have been clicked should be different color to indicate this.
* Links should be able to be copied to the clipboard
* Links should redirect user to the correct Amazon listing 
 
### User Story #7) As a user, I should be able to have a link to stores in my area that have the book I am looking for so that I have options to buy the book.
* The stores should only show up if they are in close proximity to the user
* Clicking on the store should take user to the stores webpage with the book loaded up
* There should be a distance of how far away the stores are
* The stores should be ordered from closest to furthest distance.
* Each store should show up once even if there are multiple copies of the same book

### User Story #8) As a user, I should be able to see the price of the book.
* The price should show up next to the book listing
* The price should be in US dollars
* The price should come from the Amazon website
* The price should be the correct price for the book
* The price will be shown next to the book

### User Story #9) As a user, I should be able to see a picture of the book.
* The cover from the Google books API listing should. E displayed when searching for a book. 
* Clicking on the picture of the book should enlarge the picture to make it easier for the user to see
* The picture should be the one matching the book
* If no picture is available for the book or the app was unable to retrieve a picture there should be a default picture
* The picture should not. We excessively large to take up a large portion of the app area.

### User Story #10) As a user, I should be able to see a description of the book.
*  A description should be available for the user
* The description should not be too long so it doesn't take up too much space
* The description will be taken from Goodreads API
* The description will be visible once the user click on the description button next to the book listing
* The description should match the book

# Mocks:
* The following link is a platform to visualize prototypes of applications. Some features are not present but navigation through the app is possible.
* https://share.proto.io/L6JUR4/
