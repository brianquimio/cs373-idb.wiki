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
        
## GET A Specific City 

+ Parameters
    + City (required, string) 

A call to http://www.virtual-address.space/api/cities/<city> will return the housing data for the specified city. The city is the city name, a unique string. For instance, to retrieve the data for Seattle you simply need to enter Seattle as the required string.. A GET request for Seattle will return the following json.


                "Seattle": {
                "City": "Seattle",
                "name": "Washington",
                "Property Type": "All Properties",
                "Num Properties": 505,
                "Avg Listing": 758123,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getCityStats&city=Seattle&state=WA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }



Other calls to virtual-address.space/api/cities/<city> with differing parameters will produce differing output.

##Friendly Neighborhoods


Our final class, Friendly Neighborhoods, helps users find the right district of their city to settle down in. Neighborhoods all have a unique identifying id_key, so they do not need to use the city or state class to identify neighborhoods. 

Our API supports two calls that return json information about real estate data for different neighborhoods in US cities. The json files return the following information: neighborhood, neighborhoodID, City, State Code, type of property, number of properties, average listing price for the state's properties, and the trulia resource uri. 

We do not provide housing data for every neighborhood in America. Rather we provide information for neighborhood in cities that people are likely to move to. A user can request data for either a single neighborhood or every neighborhood in our database. 

## GET All Neighborhoods

http://www.virtual-address.space/api/neighborhoods

To make a GET request for all state data a user makes a call to http://www.virtual-address.space/api/neighborhoods

This GET request will return a json array of neighborhood information. Our front end uses this call to populate all nieghborhood pages. 

A sample single state call to http://www.virtual-address.space/api/neighborhood will produce a json output similar to the following output, only it will contain the following information for every neighborhood in our database, not just 2.

        {
                "Castro":{
                "Neighborhoods": "Castro",
                "nID": 1394,
                "City": "San Fransisco",
                "StateID": "CA",
                "Property Type": "All Properties",
                "Num Properties": 10,
                "Avg Listing": 849000,
                "# of "1-bed" Properties": 195,
                "Average '1-bed' Listings": 185000,
                "# of "2-bed" Properties: 65,
                "Average '2-bed' Listing": 264000,
                "# of '3-bed' Listings": 40,
                "Average '3-bed' Listing": 312000,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getNeighborhoodStats&neighborhoodId=1394&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    },
                    "Neighborhoods": "Tenderloin",
                    "nID": 1395,
                    "City": "San Fransisco",
                    "StateID": "CA",
                    "Property Type": "All Properties",
                    "Num Properties": 1,
                    "Avg Listing": 849000,
                    "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getNeighborhoodStats&neighborhoodId=1394&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                       }

## Pick A Specific Neighborhood 

http://www.virtual-address.space/api/neighborhood/<1394>

+ Parameters
    + nID(required, integer) - ID number of the neighborhood
        

A call to http://www.virtual-address.space/api/neighborhood/<nID> will return the housing data for the specified neighborhood. The nID is a unique number identify, every neighborhood has it's own nID so there is no need to use city or state to look up neighborhood. For instance, if you wanted to look up housing information for the Castro in San Francisco you would call http://www.virtual-address.space/api/neighborhood/<nID> A GET request for the Castro will return the following json.

        {
                "Castro":{
                "Neighborhoods": "Castro",
                "nID": 1394,
                "City": "San Fransisco",
                "City_url": "/static-city-san-francisco",
                "StateID": "CA",
                "State_url": "static-state-california",
                "Property Type": "All Properties",
                "Nearby Parks": "Golden Gate Park"
                "Num Properties": 10,
                "Avg Listing": 849000,
                "# of "1-bed" Properties": 195,
                "Average '1-bed' Listings": 185000,
                "# of "2-bed" Properties: 65,
                "Average '2-bed' Listing": 264000,
                "# of '3-bed' Listings": 40,
                "Average '3-bed' Listing": 312000,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getNeighborhoodStats&neighborhoodId=1394&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    },
        }

Other calls with differing parameters for nID will return different data. 
