##RESTful API

[Apiary API](http://docs.teambask.apiary.io/)

Our RESTful API currently returns data for the static pages on our site. These pages come in three classes: State, City, and Friendly Neighborhood. The purpose of our site is to help newly hired young professionals choose their career destination city. As the API currently stands it retrieves static information highlighted below - and as we proceed with our development it will retrieve the dynamic information from our database. 

The State, City, and Neighborhood information comes from the trulia API. The park information comes from the Active Campground API

We used the API Blueprint on APIary to create our API. All requests use http GET

##States

/state

The fields associated with state can be found in the UML section of our wiki.

The user can request housing information about a single state, multiple states, or all states. The syntax which will return all state data or multiple state data from the database is not currently set up but below is the API for single states. 

A sample single state call to http://www.virtual-address.space/api/state=CA will produce a json output similar to the following output.

    {
                "State": "California",
                "Stateid": "CA",
                "Property Type": "All Properties",
                "Num Properties": 36309,
                "Avg Listing": 759071,
                "State Parks": "Yosemite, Joshua Tree, Golden Gate Park"
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getStateStats&state=CA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }

Other calls to virtual-address.space/api/state= with differing parameters for the primary key, state_id, will produce differing output. 

To return all state information: 
A call to virtual-address/space/api/state will return the information for all states. 

##Cities

/City

The fields associated with city can be found in the UML section of our wiki.

Every state has a number of cities, using our service a user will be able to to compare housing cost and other quality of life factors in later iterations. They can again request information for a single city, multiple cities, or all the cities - either in the same state or in another. Our site will display this information side by side. 

In our sample situation, a user wants to compare housing in San Francisco to housing in Seattle then two calls would be made to our server. These will return a json object similar to the  two sample outputs listed below. 

http://www.virtual-address.space/api/State=CA/City=SanFrancisco

http://www.virtual-address.space/api/State=WA/City=Seattle

                "San Francisco": {
                "City": "San Francisco",
                "State_name": "California",
                "Property Type": "All Properties",
                "Num Properties": 195,
                "Avg Listing": 1669854,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getCityStats&city=San%20Francisco&state=CA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }




                "Seattle": {
                "City": "Seattle",
                "name": "Washington",
                "Property Type": "All Properties",
                "Num Properties": 505,
                "Avg Listing": 758123,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getCityStats&city=Seattle&state=WA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }



Other calls to virtual-address.space/api/state= with differing parameters for the primary key, city, and the foreign key, state_id, will produce differing output. 


To return a json object of cities in a state: 
www.virtual-address.space/state=##/cities

To return all cities:

www.virtual-address.space/cities

##Friendly Neighborhoods

/FriendlyNeighborhood

The fields associated with Friendly Neighborhood can be found in the UML section of our wiki.


Our final class, Friendly Neighborhoods, helps users find the right district of their city to settle down in. Neighborhoods all have a unique identifying id_key, so they do not need to use the city or state class to identify neighborhoods. Below is a sample call and the approximate json object it would return for the Castro district in San Francisco. 

http://www.virtual-address.space/api/FriendlyNeighborhood=1394

    {
                    "Neighborhoods": "Castro",
                    "nID": 1394,
                    "City": "San Fransisco",
                    "StateID": "CA",
                    "Property Type": "All Properties",
                    "Num Properties": 1,
                    "Avg Listing": 849000,
                    "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getNeighborhoodStats&neighborhoodId=1394&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                       }

Other calls to www.virtual-address.space/api/neighborhood=#### with differing parameters for the primary key, neighborhood_id, will produce differing output. 

To return a json object all neighborhoods call

www.virtual-address.space/api/neighborhood