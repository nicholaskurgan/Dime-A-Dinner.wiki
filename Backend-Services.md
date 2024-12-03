# Purpose
* Spoonacular API is integrated for recipe searches
* dietary restrictions can be added to searches from users to limit results

# Authentication
* Authentication is handled with an email and a password set by the user upon account creation
* external authentication is not used such as google, facebook, etc

# Cloud Functions
* due to api limitations, there are no cloud functions used currently, mainly due to needing to do key rotations frequently
* api key dependent functions would need to be moved to the cloud before a full public release

# Database Security
* Describe database security rules and how/where they are set.
* database rules are set from flutterflow, and are currently more open for development purposes
* rules will need to be changed for a full release

# Metrics/Analytics
* firebase collects and aggregates our analytics
* these are specific actions or data outputs from the app
* logins, signups, items made, account creation date, etc
* data is fed into google analytics to be organized and displayed in the firebase backend

# Remote Configuration
* If Remote Configuration is used with your app, then describe the configurations controlled by it and the typical instances in which a component would be updated.
* currently no remote config features