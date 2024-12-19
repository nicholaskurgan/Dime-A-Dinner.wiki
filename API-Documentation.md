# Purpose
* Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.

# API Endpoints

* In total we have 3 API calls between 2 different APIs

## Spoonacular: complex search endoint (used twice, https://api.spoonacular.com/recipes/complexSearch)
* The complex search allows you to feed the API parameters to return a list of recipes which
* match the conditions along with detailed information about them. The first call was used
* to list out recipes in the search tab white the second was to retrieve recipes the user saved

## Pixabay: api endpoint (https://pixabay.com/api/)
* Pixabay's API provides images which we used for getting indrediant pictures

# Request and Response Formats

## Spoonacular:
* The first API call uses 5 parameters for the get request. The two major query parameter are "includeIngredients" (string) and "diet" (string).
* "includeIngredients" takes from the search bar, having the API only return results featuring that ingredient. "diet' takes
* a user doc variable unique to each account where the user can press buttons in-app to change to a different dietary
* restriction for the API results to follow (or none) such as vegan and paleo. The other 3 are "addRecipeInformation" (bool) where the API returns
* a ton of extra information for each recipe, "number" (integer) which determines how many items the API should return, and "apiKey" (string)

* The second Spoonacular call uses only 4 parameters; The "apiKey," "addRecipeInformation," and 2 others. This version of the API call is
* is used for retrieving recipes a user saved for display. When a user saves a recipe, the title is saved as a string. "titleMatch" is used
* in the API call so the API can be fed a recipe's name and return information on it. "addRecipeInstructions" is also used to retrieve the
* recipe instructions so the user can make it

* The API returns a JSON file containing the amount of recipes set through "number" (or just one for the second call as it is a specific title)
* and a lot of information on each recipe due to use of "addRecipeInformation." the information where are interest includes namely the title and
* image path for listed recipes but also information on the ingredients/instructions for saved recipes in the second call. Each piece of information
* is labeled and on its own line.

##Pixabay

* Our use of Pixabay involves 2 paramaters. The first is "key" (API key) and the second is "q" (query). The API is being used to retrieve images of
* ingredients in saved recipes for when you tap on them to show more info by feeding the ingredient name into the query parameter.

* Pixaby returns a large amount of information on the image pages in list (JSON format) but we are interested in the image URL to display in our app.

# Authentication

* Our API authentications were through the use of API keys obtained from spoonacular and Pixabay. Due to the frequency of 
* having to switch out our spoonacular key (limited calls with free version) we used an app state variable we could easily change
* attached to both versions of the API call.

