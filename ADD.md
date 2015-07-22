# Objective #
Renty, a local marketplace that help neighbours rent, exchange and sell secondhand product quickly from their phones  .
 - save money and earn money .
 - Help community and support..
 - no shipping, no waiting, no extra fees.
 - it's all nearby.
 - no calls or emails, just chats .

#Audience#
* Rental from Professionals Rental between Individuals . 
* Target :  sellers, renters ...(Any Country, Gender )
* Target audience age : Millenials, 18-50
* Time : Minimal, 1-5 minutes (to add a product or look for a certain product).
* Inspiration : amazon app, offerup, zilock, craigslist, Renthing .
 
#Experience#
* Renty is the social marketplace for Renting, exchanging and selling with friends and neighbours!  (with people nearby)
* you upload a new item very quickly, you choose if you want to rent it or sell it or exchange it  .
* you will have access to the items you need, listed by locals.... (map)
* When you find something you like, all you need to do is have a quick chat with the seller or add the item to your watching list..
* Do you need a specific item?  Search for the items you want by categories (Electronics, Fashion, Automobile, etc.)
*      
     - Follow other users
     - View product posted by other users
     - Post product
     - Customize product with filters.
     - Delete product
     - Chat with users
     - Open product
     - Search for product(tags, location )
     - Flag product 

#Technical#

* External Services : 
  - punnub with parse for texting(chat). 
  - google maps API for location.

* Views, View Controllers, and Other Swift Classes: : 
  - HomepageViewController (product page). 
  - SearchPageViewController (categories, map...).
  - AddItemViewController.
  - ItemDetailPageViewController .
  - MessagingPageViewController. 
  - MyStuffPageViewController.
  - LoginScreenViewController (Landing page for new user).
  - AccountCreationPageViewController.
  

* Data Model : 
  - User : 
        - var userFirstName: String
        - var userLastName: String
        - var userProduct: Array
        - var userImage: UIImage
        - var userLocation: CLLocation
        - var userEmail: String
        - var userFollowingList: Array
        - var password: String
        - var userName: String           
     
 new User class is created whenever a user sign up with an email address or Facebook account.   This name is used to log in and it displayed in the app when the user creates posts(products)or contact (chat) with other user .

 - Product :
       - var productphotos: UIImage
       - var title: String
       - var Description: String
       - var price: String
 
 A Product class is created for each Product in a deck.The most important properties of a product are the photos, title, price...
 
 - FlaggedContent  : 
 stores which content was flagged by which user. When a user flags a post, a FlaggedContent object is created
   

#MVP Milestones#

* Friday, July 10th, 2015
  - [x] Make wireframes design . 
  - [x] Setting up Parse .
  - [x] Creating the Data Model in Parse .
  - [x] Setting up the Xcode Project .
  - [x] Connecting to our Parse Backend .

* Friday, July 17th, 2015
  - [x] Setting up the App Structure (UITabBarController, ViewController)
  - [x] Adding Product (Taking Photos, adding information, uploading )
  - [X] Fetching Data(products)from Parse .
  - [ ] Building the Timeline(product page).

* Friday, July 24th, 2015
  - [ ] Creating a Custom Post Table View Cell.
  - [ ] Decorating the Post Table View Cell.
  - [ ] Keeping the UI up to Date .
  - [ ] Creating profile page .

* Friday, July 30th, 2015
  - [ ] Implementing location ,Pull-To-Refresh and Endless Scrolling (researching).
  - [ ] Implementing a product Search with Parse (researching).
  - [ ] Implementing chat (MESSAGING WITH PARSE)(researching).

* Friday, August 7th, 2015
  - [ ] Adding a Signup and Login Screen .
  - [ ] Fixing a Memory Issue.
  - [ ] Adding Basic Error Handling.
  - [ ] Improving the Design.
  - [ ] Critical : Polish .
  - [ ] Clean-up code .
  - [ ] Fix bugs .
  - [ ] Testing .