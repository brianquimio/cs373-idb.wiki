##Overview
The most functional version of our front-end is `df0f2b9816db3596a1d1de7505c91dbe8ef65554`, and the code can be found at `/app/static/js/app.js`.

That design was based on a one page concept, which would show and hide sections of HTML based on the category of page. The problem with this model is that it doesn't update the URL or allow for simple browser navigation. 

However, it does allow for testing of core ideas, such as map embedding and dynamic tables.

##**Controllers** & _functions_

**mainController** is attached to the `body` portion of the html.  This controller is attached to `$rootScope`, and handles updates to the core data for the view. There is really only one function in the controller which matters: `getAPIcall(url)`.

 - **mainController**._getAPIcall(url)_ uses `$http.get(url)` to retrieve the resource, and upon success, updates `$rootScope.data` with the response body. 

**navbarController** gets attached to the navbar, and is also attached to `$rootScope`; this should be changed later, but it is currently necessary for updating `$rootScope.currentPage`. It handles building and updating the navbar through the following functions:

 - **navbarController**._addLink(link)_ expects an object `{'display':'text to display', 'ref':'url'}` and adds that to a rootScoped array of links which is used to build the navBar. The initial thought was that another controller might need to be able to update the navbar, but this is a poor design decision and should be amended.

 - **navbarController**._isActive(pageName)_ does a simple string comparison between `$rootScope.currentPage` and `pageName`. It's useful for dynamically adjusting the class of a navbar pill to make it active or not.

 **contentController** is attached above everything after the navbar, and is also rootScoped. This is another case where the rootScoping isn't necessary, and should be made locally scoped when possible. _To be honest, this controller is only necessary with this one page design, as it only has one role_, accomplished by:

 - **contentController**._showContent(category)_ expects a string, and compares that string to a rootScoped attribute. The concept here was that only content related to the category would display; this is only useful with a one-page design, and once front-end routing is implemented, this entire controller can be retired.

 **tableController** ought to be attached above any tables in the HTML; it is locally scoped, and contains several functions to dynamically create and update tables in the view, utilizing the dynamically created `headers`, `rows`, `sorting`, and `shownColumns` attributes. There are several helper functions which are easy to decipher, so I'll focus on the key functions here:

 - **tableController**_buildTable()_ resets and rebuilds all the attributes in the table `$scope`, by reading an array of row objects. The keys of the first row object are used for the headers (and are also added as keys to `shownColumns`), and then each row is passed into the `rows` array attribute. _It will need an update to accept passed data, since it currently relies on a static data object for testing purposes. Once this happens, it should be possible simplify the building of the rows._

 - **tableController**_colIsShown(columnName)_ returns the value in `shownColumns`, which should be a boolean. There  are a _showCol(columnName)_ and a _hideCol(columnName)_ functions to mutate this attribute.

 - **tableController**_sortBy(columnName)_ mutates the `sorting` object, `{"column": "","descending": false}`. It checks the current value of `column`, and if not matched to `columnName`, updates it to `columnName`; if it is matched, then it flips the boolean value of `descending`.

**mapController** is currently rootScoped, though a later design should easily be able to locally scope it. It should be attached around an iframe. It has only one function at the moment, though it might be good to adjust this later, depending on needs (such as sizing control).

 - **mapController**._mapSrcBuilder(data) expects a data object containing the following attributes: `state` (required), `city` (optional), `neighborhood` (optional). If no object is passed, it currently defaults to `$rootScope.data`, though this was only for testing purposes and should be defaulted to something more reasonable. This function builds the appropriate url for the given location to get an embeddable map though Google's Embedded Map API. _Note: the API key in the github is set to only accept referrals from our website, so you'll need to use your own._

##Pros and Cons

The current design definitely suffers several weaknesses as far as scoping goes, and the one-page design, and noted before, prevents us from using proper linking.

However, the most important controllers, table and map, are functional and should be easily included into any other design with minor adjustments. 

##Next Steps

Routing from the front end is still missing, which will be necessary for providing a properly interactive website. The biggest block I've been running into has been trying to get templateURLs to load using ng-view. The idea of using components was appealing, but I haven't been able to find decent documentation or examples on how to utilize that design model.