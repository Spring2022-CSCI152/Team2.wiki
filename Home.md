
***
# Welcome to the Team2 wiki!

## Group Members:
John Eagan: AI/ML, Backend

Mary Valencia: Frontend

Anthony Marin: Frontend

Travis Quigg: Full Stack 

Mitchell Maltezo: Backend

1. Introduction
 * Purpose
 * Scope
2. Project Description 
3. Project Features/Requirements
4. Diagrams
5. References



## 1.Introduction
### 1.1 Purpose
Not For Thieves is a web based service made to cross check digital art with OpenSeas to check and see if it has been minted. We have provided a wiki here to describe what this service will do and what features will be included. The following provides a more detailed overview of the objectives and priorities of the project.

### 1.2 Scope

Digital Artists will now have an application to cross check their digital artwork to see if it has been minted and stolen for monetary gain outside of the artists' locust of control. They will be able to edit their profiles and see all of their digital artwork in a gallery. They will also will be alerted for any artwork that have been stolen. 

## 2. Project Description
### 2.1 Product Summary
Not for Thieves is a website where users can upload their digital artwork and have it cross reference OpenSeas to see if it has been minted. Outside Users can browse through the other profiles and see others' digital artwork as well. 

### 2.2 Product Functions
Database Integration - The database software used to store the website's data will be MongoDB, AWS, and Google Authentication. The data will handle reads to display user information and writes to update user information aka images and user descriptions. 

Login and Registration - A user will be able to register an account with the website by providing a username/email and a password. They should then be able to login to the website and access their personal account.  

Profile Pages - Each user that is a digital Artist will be able to utilize our drag and drop feature to instantly upload any images they have created. They will also be able to update their description such as name, user descriptors, and social media links. 

Alerts Pages - This is where the user will be alerted for any stolen artwork. It will leave a description of where it was minted. 

2.2.1 Client

the client in our project is the website we created. The website will be able to let users explore other user profiles and examine their artwork. It will also allow users to create their own profile. The information in these profiles will be stored in MongoDB and AWS. The website will be an organized platform to let the users store their artwork safely and will be notified of any infringes on their property.

2.2.2 Server

The Server will connect the client and the database. It will take the users input for which kind of labor they are interested in and send it to the web server to search through all of the users' profiles. The server sees which ones match the keywords the user is looking for. It will also take the users' profile information and store it into a database.

### 2.3 User characteristics
The users of Not for Thieves will consist of one type: Independent artists that are wanting to protect their private property aka artwork. The artist will have their artwork only prescribed to that said artist and will prevent any illegal minting. 

Artists will be able to update their information and will be able to display their artwork for the general public.

### 2.4 Constraints

Design Constraints

1. Ability to implement adequate data security measures, such as encrypted password storage using hashing techniques.
2. Lack of Time to implement social media links 

Resource Constraints
1. Lack of budget to use paid cloud services (ie. AWS, MongoDB)
2. Lack of time due to the small timeframe given to create a fully fleshed out website with unique features.
3. Inability to implement Twitter Login feature due to unauthorized access to Twitter. 


## 3. Project Features/ Requirements
### 3.1 UI Requirements
UI Requirements
The general UI requirements will contain a home/landing page, login, user profile, profile editing, search page, and finally a navigation bar. Future changes and additions will be added on and updated as we go.

UI 1: Landing page

* Description: Initial home page that will contain the general information that will be used by the customer and the worker. It will house login, logout, and register options in the top right corner of the site
* Rationale: The initial page contains a search option for customers looking for workers, a login/register button for workers, functional navigation, and leads to the result page after a search. It also could also contain ads and a logo for stylizing. 
* Dependency: In terms of style, none. In terms of functionality,  it will require UI 2 - 6.

UI 2: Login/Register

* Description: Assuming the user is on the landing page, the worker can click on the login icon provided on an area of the landing page to either log in or register an account. Account registration is for labor workers to create a profile for customers to look up and/or review. The worker can also link their social media accounts to their registered account.
* Rationale: Developed for the worker to be able to promote their craft and social media connections.
* Dependency: UI 1

UI 3: User Profile

* Description: A worker profile that the customer will be able to access as a results page after a search. It is the page that the worker can freely access and edit their profile. The profile includes photos, social media, description, location, etc.
* Rationale: Serves as an advertisement for the worker to promote themselves. It is shown on the results page or after specific search results.
* Dependency: UI 1 - 2

UI 4: Profile editing

* Description: Allows the user to edit their work page; I.E. how they upload photos, contact, experience, etc.
* Rationale: For the user to be able to update their profile and to make their page more appealing.
* Dependency: UI 1 - 3

UI 5: Search Bar

* Description: The page that is linked from the Landing after a descriptive search by a customer. Contains a list of size N worker profiles with their reviews and related work tags for the customer to review.
* Rationale: Will be a result of the search bar on landing, allowing the user to filter their options. A search/advanced search bar to continue another search for profile and location based listing.
* Dependency: UI 1 - 4

UI 6: Search Page

UI 7: Navigation bar

* Description: A top navigation bar below the logo but above the search bar for users to easily navigate.
* Rationale: Links to every page needed. Results page from search functionality will not be located here. Logging in unlocks profile navigation. Can add extras later down the line.
* Dependency: UI 1, UI 3

### 3.2 Functional Requirements

ID: FR1

Search/Filter
* Description: The user will be able to search and filter different profiles using a search bar and filtering options. The results will be collected using a query through the database for potential laborers.
* Rationale: Users need to have a method for searching for laborers based on their profile information, such as type of work, service rate, experience, etc. This provides the customer the ability to find the type of laborer they need.
* Dependencies: FR2

ID: FR2

Database
* Description: The website will be able to read/write data to a database, which will store information about users including their login information and profile data.
* Rationale: The data about users and their profiles needs to be stored somewhere and be accessible for display on the website.
* Dependencies: None

ID: FR3

Writing Reviews
* Description: The users will be able to write their own reviews on a laborer’s profile.
* Rationale: Users should be able to add reviews on the website according to their experience with a laborer’s work.
* Dependencies: FR2

ID: FR4

NLP Analysis of Reviews
* Description: A Natural Language Processing model will be able to analyze the collection of reviews associated with a specific laborer and determine the sentiment of each review as good, bad, or neutral.
* Rationale: Users need to be able to get a rough idea of how good or bad a laborer is. By analyzing past reviews, the NLP model can provide an estimation of how other people rated a laborer’s performance to the user.
* Dependencies: FR2, FR3

ID: FR5

Account Registration
* Description: The users will be able to register an account on the website using a registration form. The users will be able to provide a username, email, password, phone number, and labor keywords when registering their account.
* Rationale: Users need to be able to create and register an account on the website so other users can distinguish them through their account names and profile information.
* Dependencies: UI2, FR2

ID: FR6

Profile Edit
* Description: The users will be able to edit the information displayed on their profile, which includes their username, location, labors, user bio, phone information, and profile picture.
* Rationale: Users need to be able to edit their profile pages to reflect their work experience, describe their expertise and types of labor, and to allow other users to see this information.
* Dependencies: UI4, FR2

### 3.3 Non-functional Requirements

NFR: Security

* Authentication: Use emails to authenticate each user. Random secret key will be used to encrypt user data.
* Authorization: Uses twitter API login to ensure that the user is authorized. Will also confirm that tokens are authentic to each user. These tokens will be used to then confirm their username for the web scrape script.
* Availability: Website will need to be at least available 95% of the time.

NFR: Ease of Use

* Search Performance: Needs to make sure that search results come quick enough as to not feel slow to the user. This average will be defined as 2 seconds.

## 4. Diagrams 

### 4.1 Wireframes

<img width="878" alt="Landing Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403865-9e81b977-e752-4bc8-9578-6b2e04ede788.png">

<img width="870" alt="About Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403867-c422e4b9-e080-45a9-b2b7-e96f372d90a1.png">

<img width="876" alt="Login Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403870-4c1383b3-7efc-42ab-9f75-a57d6dea5ca3.png">

<img width="877" alt="Registration Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403871-a84f262d-079b-47fc-9d74-a97073f29dd7.png">

<img width="878" alt="Search Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403888-50689f35-1deb-4a69-a215-949d19e1e0ad.png">


<img width="879" alt="Account Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403897-09b5e55b-307f-4690-adb6-0e236a5c13a3.png">

<img width="877" alt="Edit Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403902-9ca61d85-d005-4829-a468-8d221eeb5373.png">

<img width="876" alt="Gallery Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403904-c703ba04-c970-4feb-82e8-c5c88c33041e.png">

<img width="879" alt="Alert Page Wireframe" src="https://user-images.githubusercontent.com/80990614/166403908-f90213c7-0ce8-4b2b-a970-d48335dfa3fb.png">

### 4.2 Sequence Diagram

<img width="879" alt="Sequence Diagram 1" src="https://user-images.githubusercontent.com/80990614/166404143-90327c30-15e7-4063-b67c-3eadd2b97143.png">

<img width="879" alt="Sequence Diagram 2 " src="https://user-images.githubusercontent.com/80990614/166404152-bf8491bc-8964-413e-af9f-89399a57abb0.png">

### 4.3 ER Diagram

![ER Diagram](https://cdn.discordapp.com/attachments/943316130074865680/971078808163721296/ERD_with_colored_entities_UML_notation.png)






