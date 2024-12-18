# Purpose
* Document the Web APIs and your own cloud functions used by the app, including endpoints, request methods, and data formats.

# API Endpoints
* List of API endpoints with descriptions of their purpose.

*In total we have 4 API calls between 2 different APIs

## Spoonacular: complex search endoint (used twice, https://api.spoonacular.com/recipes/complexSearch)
* The complex search allows you to feed the API parameters to return a list of recipes which
* match the conditions along with detailed information about them. The first call was used
* to list out recipes in the search tab white the second was to retrieve recipes the user saved

## Spoonacular: ID and price breakdown endpoints (https://api.spoonacular.com/recipes/[id]/priceBreakdownWidget.json)
* Complex search can return recipe IDs which can then be used in this version of the API call
* to retrieve price breakdown data. This was used for providing price estimates when tapping on a recipe


# Request and Response Formats
* Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.

*

# Authentication
* Description of any authentication mechanisms used (e.g. API keys and how they are managed).

* Our API authentications were through the use of API keys obtained from spoonacular an

