##Approach

Like many search engines, we decided to put our search bar in the middle of the home (splash) page. We noticed our neighborhoods data set includes everything we need for search. This is because a neighborhood object also includes the city ID and state code it is located in. Therefore, given search input we can iterate over the neighborhood data set to generate our search results. Because of this, our search is more front-end heavy.  

We created 2 dictionaries, an OR dict and an AND dict, that is used to store our results. Each dictionary object has 2 properties, the id, which is used for linking to a URL, and the name, which is used for displaying in the search results table. We also have created a hash table that maps city ID to it's respective city name and state code to it's respective state name. To prevent duplicates, we used a set. 

##How it Works
When the search button is pressed, we call an HTTP GET to obtain the neighborhoods data set. We then iterate over every neighborhood object, obtaining the neighborhood name, city ID, and state code. Given the city ID and state code we use our hash table to obtain the city name and state name. With these 3 names (state, city, and neighborhood) we compare it to the search query for any matches. If there is any match we add the result name and the result id to the OR dict It is also added to the set to ensure that there are no duplicates. After iterating over all the neighborhood objects, we should have every OR result in our OR dict.

To generate the AND results, we iterate over our OR dict and compare the values to our search query. We iterate over the OR dict because we know that the AND results are a subset of the OR results. If every value in the search query matches the values in the OR dict, we add the result to our AND dict and to our set. 

##Capabilities
* Input is delimited with spaces and/or commas
* Input can be upper and lowercase
* If there's no correct input, you'll still be taken to the search results page but the table will be empty.
* No AND results displayed if the input is only 1 word