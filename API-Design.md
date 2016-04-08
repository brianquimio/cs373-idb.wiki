##RESTful API

[Apiary](http://docs.teambask.apiary.io/)

Our RESTful API currently returns data for the static pages on our site. These pages come in three classes: State, City, and Friendly Neighborhood. The purpose of our site is to help newly hired young professionals choose their career destination city. As the API currently stands it retrieves static information highlighted below - and as we proceed with our development it will retrieve the dynamic information from our database. 

The State, City, and Neighborhood information comes from the trulia API. The park information comes from the Active Campground API

We used the API Blueprint on APIary to create our API. All requests use http GET

##States

http://www.virtual-address.space/api/state

Our API supports two calls that return json information about real estate data for US states. The json files return the following information: stateid, state name, property type, number of properties, average listing price for the state's properties, and the trulia resource uri. 

The user can request housing information about a single state or for all states. To compare information for two states a user must make multiple single state calls. 

##GET List of All States

To make a GET request for all state data a user makes a call to http://www.virtual-address.space/api/state

This GET request will return an array of state information. Our front end uses this call to populate all state pages. 

A sample single state call to http://www.virtual-address.space/api/state will produce a json output similar to the following output, only it will contain the following information for all 50 states, not just 3.

        {
        "Stateid": "CA",
        "California": {
            "State": "California":{
                 "Cities": [{
                    "City": "Los Angeles",
                    },
                    {"City": "San Francisco"
                    },
                    {"City": "Sacremento"}],
            "Date": 2016-03-22,
            "# of 'All' Properties": 300,
            "Average Listing": 225000,
            "# of '1-Bed' Properties": 195,
            "Average '1-Bed' Listing": 185000,
            "# of '2-Bed' Properties": 65,
            "Average '2-Bed' Listing": 264000,
            "# of '3-Bed' Properties": 40,
            "Average '3-Bed' Listing": 312000,
            "Date": 2016-03-22,
            "Num Properties": 300,
            "Avg Listing": 49017,
            "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getStateStats&state=CA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }
            },
        "New York": {
            "State": "NY",
            "State": "New York":{
                 "Cities": [{
                    "City": "New York City",
                    },
                    {"City": "Brooklyn"
                    },
                    {"City": "Queens"}],
            "Date": 2016-03-22,
            "# of 'All' Properties": 300,
            "Average Listing": 225000,
            "# of '1-Bed' Properties": 195,
            "Average '1-Bed' Listing": 185000,
            "# of '2-Bed' Properties": 65,
            "Average '2-Bed' Listing": 264000,
            "# of '3-Bed' Properties": 40,
            "Average '3-Bed' Listing": 4000,           
            "Date": 2016-03-15
            "Num Properties": 700,
            "Avg Listing": 89210,
            "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getStateStats&state=NY&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    },
        "Texas": {
            "Stateid": "TX",
            "State": "Texas":{
                 "Cities": [{
                    "City": "Austin"},
                    {"City": "Houston"},
                    {"City": "Dallas"}],
            "Date": 2016-03-22,
            "# of 'All' Properties": 300,
            "Average Listing": 225000,
            "# of '1-Bed' Properties": 195,
            "Average '1-Bed' Listing": 185000,
            "# of '2-Bed' Properties": 65,
            "Average '2-Bed' Listing": 264000,
            "# of '3-Bed' Properties": 40,
            "Average '3-Bed' Listing": 312000,
            "Date": 2016-03-15
            "Num Properties": 300,
            "Avg Listing": 49017,
            "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getStateStats&state=NY&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }
                }
        }

##GET Single State Information

+ Parameters
    + Stateid (required, string) 

A call to http://www.virtual-address.space/api/state/<stateid> will return the data for the specified state. The stateid is a two letter abbreviated code which is unique to the state. For instance, the code for California is CA. A GET request with the CA code will return the following json.

        {
         "Stateid": "CA",
        "California": {
            "State": "California":[{
                 "Cities": [{
                    "City": "Los Angeles",
                    "url": "#"
                    },
                    {"City": "San Francisco"
                    "url": "#"
                    },
                    {"City": "Sacremento",
                    "url": "#"}],
                    "Date": 2016-03-22,
                    "# of 'All' Properties": 300,
                    "Average Listing": 225000,
                    "# of '1-Bed' Properties": 195,
                    "Average '1-Bed' Listing": 185000,
                    "# of '2-Bed' Properties": 65,
                    "Average '2-Bed' Listing": 264000,
                    "# of '3-Bed' Properties": 40,
                    "Average '3-Bed' Listing": 312000,
            "Date": 2016-03-22,
            "Num Properties": 300,
            "Avg Listing": 49017,
            "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getStateStats&state=CA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }


##Cities

http://www.virtual-address.space/api/cities

Our API supports two calls that return json information about real estate data for US cities. The json files return the following information: stateid, state name, property type, number of properties, average listing price for the state's properties, and the trulia resource uri. 

Every state has a number of cities. We do not provide housing data for every single city in the United States - rather we pick certain cities that are more likely to  They can again request information for a single city or all the cities in our database. 

## GET All Cities 

To make a GET request for all state data a user makes a call to http://www.virtual-address.space/api/cities

This GET request will return a json array of state information. Our front end uses this call to populate all state pages. 

A sample single state call to http://www.virtual-address.space/api/cities will produce a json output similar to the following output, only it will contain the following information for every city in our database, not just 3.
http://www.virtual-address.space/api/City=SanFrancisco

        {
            "Cities":[{    
                "Austin": {
                "City": "Austin": [
                "State": "Texas",
                "Neighborhoods": [{"neighborhoods": "West Campus" },
                    {"neighborhoods": "North University"},
                    {"neighborhoods": "Hyde Park"}],
                "Date": 2016-03-22
                "# of 'All' Properties": 300,
                "Avg Listing": 225000,
                "# of "1-bed" Properties": 195,
                "Average '1-bed' Listings": 200,000,
                "# of "2-bed" Properties: 65,
                "Average '2-bed' Listing": 264000,
                "# of '3-bed' Listings": 40,
                "Average '3-bed' Listing": 312000,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getCityStats&city=Seattle&state=WA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                }],
                "Date": 2016-03-15,
                "# of Properties": 10,
                "Avg. Listing Price:": 50000
                },
                "Houston": {
                "City": "Houston",
                "State": "Texas",
                "Neighborhoods": [{"neighborhoods": "Cypress"},
                    {"neighborhoods": "Bellaire"},
                    {"neighborhoods": "Alief"}],
                "Date": 2016-03-22
                "# of 'All' Properties": 300,
                "Avg Listing": 225000,
                "# of "1-bed" Properties": 195,
                "Average '1-bed' Listings": 185000,
                "# of "2-bed" Properties: 65,
                "Average '2-bed' Listing": 264000,
                "# of '3-bed' Listings": 40,
                "Average '3-bed' Listing": 312000,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getCityStats&city=Seattle&state=WA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                },
                "Dallas": {
                "City_url": "static-city-austin"
                "City": "Dallas",
                "State": "Texas",
                "Neighborhoods": [{"neighborhoods": "Cypress"},
                    {"neighborhoods": "Bellaire"},
                    {"neighborhoods": "Alief"}],
                "Date": 2016-03-22
                "# of 'All' Properties": 300
                "Avg Listing": 225000,
                "# of "1-bed" Properties": 195,
                "Average '1-bed' Listings": 185000,
                "# of "2-bed" Properties: 65,
                "Average '2-bed' Listing": 264000,
                "# of '3-bed' Listings": 40,
                "Average '3-bed' Listing": 312000,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getCityStats&city=Seattle&state=WA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                },
            }]
        }
        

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