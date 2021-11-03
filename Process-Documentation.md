Process documentation represents all documents produced during development and maintenance that describe… well, process. The common examples of process documentation are project plans, test schedules, reports, standards, meeting notes, or even business correspondence.



**First Iteration: **
| Issue #| User Story title | User story description | Priority | Notes
| --- | --- | --- | --- | --- |
| 9 | Home page template  |As a user I want a home page template so that it has a constant theme. | Must have | A base or template for the home page 
| 11 | Set Up database| As a user I want to start the Techeria website and have the option to see all the products that there will be, and any other data stored on the website. | Must have | Setup the Techeria website by creating the start of a Python and Django website. Setup the Techeria_db database using SQL that will be used by the website for displaying products storing information on users, categories, etc
| #7 | Sign Up option | As a user I want a signup option so that I can be able to signup for an account.  | Must have | In the dropdown for the signin element at the top there should be an option to ‘Create account’. On the signin page for creating an account, there are boxes to enter in your name, email, phone number and password. This should add in a value in the Users table of the database, so that one can signin using this account. This newly added value in the Users table doesn’t need to actually update in techeria_db sql database in the public repository-creating an account can be temporary data on your local machine. 

[Burndown Chart](https://drive.google.com/file/d/1rW2WweOVpmj4qDBmsBySF-GR1sVpRAiV/view?usp=sharing)
<img width="717" alt="burndown" src="https://user-images.githubusercontent.com/29221005/140175601-2c4bd57f-22ef-40a6-9014-18c4e840bc2d.png">

[Design Documentation](https://drive.google.com/file/d/1McFVzV1mPetkPiEpymJnguyTArGQQhGx/view?usp=sharing)
![Techeria](https://user-images.githubusercontent.com/29221005/140175954-0026b8c8-93ab-4ee1-92e3-fcbf6abab9f0.jpg)

[First Iteration Slides](https://docs.google.com/presentation/d/1ufpiEIKrGky3ex37Dozu0uHwyVyw93Wke8uA6Gz1ZPk/edit?usp=sharing)








**Second Iteration **
| Issue #| User Story title | User story description | Priority | Notes
| --- | --- | --- | --- | --- |
| 3 | Sign In |As a user I want a sign-in option at the top so that I can log into my account. | Must have | Signin added to the top is a dropdown for signing in as well as creating an account. Clicking the sign in option should lead to a page that asks for a username and password. The usernames and passwords should come from the database, so a Users table should be created in the database. Signing in should bring you to the home page showing that you are signed in.
| 16 | Connect pages to toolbar |As a user I want to be able to click on different webpages that I can access through the toolbar | Must have | Connect all the webpages in the toolbar, like about, contact, etc in the Techeria website, so that users can click on them and it will bring them to that webpage.
| 13 | Database Table |As a user I want to be able to have personal data for Buyers (database table) such as an email and password and any other information that I need for logging into the Techeria website. | Must have | Update the SQL database techeria_db by creating a Buyers data table and inserting some made-up buyers data into the table such as emails, passwords, phone numbers, etc.
| 21 | Sign Up backend |As a user I want to be able to sign-up. (backend) | Must have | Completing the backend of the user sign-up.
| 22 | Database Table for Sellers |As a user I want to be able to have personal data for Sellers (database table) such as an email and password and any other information that I need for logging into the Techeria website. | Must have | Update the SQL database techeria_db by creating a Sellers data table and inserting some made-up sellers data into the table such as emails, passwords, phone numbers, etc.
| 2 | Toolbar |As a user I want a toolbar at the top so that I can be able to see other related options. | Must have | Toolbar can have a categories section, that gives a dropdown of categories. Categories are taken from the database, categories table should be added into the database. Other additional sections can be added to the toolbar.
| 27 | Categories in Toolbar |As a user I want to be able to access the categories from the toolbar.  | Must have | Adding a dropdown to the categories in the toolbar.
| 29 | Dropdown Category |As a user I want to be able to access the categories from the toolbar.| Must have | Adding a dropdown to the categories in the toolbar.
| 23 | Authentication |As a user I want to be able to be authenticated.| Must have | Completing user authentication.
| [6](https://github.com/lianahasan/Techeria/issues/6) | Search Item |As a user I want to be able to click on an item in the search results and see the information on the Item Page. | Must have | Upon clicking an item, it sends you to a page that displays all the information about that item. All the information should be taken from the database.
| [4](https://github.com/lianahasan/Techeria/issues/4) | Shopping Cart |As a user I want a shopping cart at the top so that I can access my shopping cart.  | Must have | Add in the shopping cart logo at the top, that sends you to a webpage that is your shopping cart.
| [39](https://github.com/lianahasan/Techeria/issues/39) | Recently Viewed Products |As a user I want to see Recently viewed products | Must have | I expect to have a quick glance at the recent viewed products. 
| [36](https://github.com/lianahasan/Techeria/issues/36) | Products | As a user I expect product pages | Must have | I want to make sure I see all the products available on the e-commerce site when I click on the product page.
| [1](https://github.com/lianahasan/Techeria/issues/1) | Logo | As a user I want a logo at the top so that I can see it and be able to get to the home page from it. | Must have | Create a logo and add it to the top of the website. Logo should be clickable and leads to the home page.
| [12](https://github.com/lianahasan/Techeria/issues/12) | Product Database table | As a user I want to to have the option to find all the Products (database table) on the website and all the data for them. | Must have | Update the SQL Database techeria_db by adding all the products in the Products table. A good amount of products should be added into the database, and any other columns or information needed relating to the Products.
| [37](https://github.com/lianahasan/Techeria/issues/37) | Trending Products | As a user I want to see the trending products | Must have | As a user, I expect to see the trending product on the product page. 
| [10](https://github.com/lianahasan/Techeria/issues/10) | Top deals | As a user I want top deals on the home page so I can see the top deals. | Must have | On the home page, the top deals are shown in a carousel. The top deals would be products with images taken from the database.
| [40](https://github.com/lianahasan/Techeria/issues/40) | Navbar on all pages | As a user I want to be able to use the navbar easily on all webpages. | Must have | Make sure navbar is the same throughout all the webpages that follow the template.
| [5](https://github.com/lianahasan/Techeria/issues/5) | Search bar on navbar | As a user I want a search bar at the top so that I can search for items. | Must have | The search bar and search button should be at the top. Should be able to search for a phrase, click search, and send you to a page that displays all the items related to that phrase. Should use the database for the products displayed, add more products to the database. Each item should have an image associated with it, with some details like the price. Can have some suggested searches as the phrase is written into the search bar.
| [45](https://github.com/lianahasan/Techeria/issues/45) | Unit testing | As a user I want all the functionalities of the website to be functioning properly. (Unit Testing) | Must have | Create a tests folder and do unit testing on some backend parts of the website.

[Architecture Diagram](https://miro.com/app/board/o9J_lmWY0AY=/?invite_link_id=859367827099)
![Architecture (3)](https://user-images.githubusercontent.com/29221005/140175121-5c253e0c-ef9d-4d26-bb39-10dddf3baa40.jpg)