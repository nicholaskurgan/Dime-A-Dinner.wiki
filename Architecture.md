# Purpose
* The app displays users saved recipes, and list items, as well as lets the user add new ones.
* The app makes api calls to the spoonacular api to fetch recipes and handle dietary restrictions.
* The backend holds user data for use, such as the saved recipes and items, specifically the details of these things like the name and descriptions.
* the app populates its lists using the data stored in the firestore backend.

# Architecture Diagram
* Visual representation of the system architecture, showing the interaction between different components.

# Frontend Architecture
* The front end is broken up into multiple pages the user navigates with a bottom nav bar
* there is a login and signup page to make or log into an account
* the recipe page has a saved recipes tab, and a search recipes tab which allows the user to enter search restrictions, and to add recipes displayed to the saved tab
* the items page has a pantry list tab and a shopping list tab, both tabs can have items directly added, and there is a button to switch items between each list
* The ingredients page has a search feature to let users search ingredients with restrictions, and to press a button to add ingredients to the shopping list tab in the items page
* lastly The settings page lets the user change their email or password, as well as to be able to log out of the app

# Backend Architecture
* Overview of the backend structure, including the server, database, and third-party services
* The backend consists of a google firebase firestore system to hold user information and collect analytics
* there is also calls to the spoonacular API for recipe searches
* backend server is called when the user adds or removes saved things on the app, as the backend stores what the user has 
