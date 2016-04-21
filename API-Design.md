##RESTful API

[Apiary](http://docs.teambask.apiary.io/)

Our RESTful API currently returns data for the static pages on our site. These pages come in three classes: State, City, and Friendly Neighborhood. The purpose of our site is to help newly hired young professionals choose their career destination city. As the API currently stands it retrieves static information highlighted below - and as we proceed with our development it will retrieve the dynamic information from our database. 

The State, City, and Neighborhood information comes from the trulia API. The park information comes from the Active Campground API

We used the API Blueprint on APIary to create our API. All requests use http GET

##States

http://www.virtual-address.space/api/states

Our API supports two calls that return json information about real estate data for US states. The json files return the following information: stateid, state name, property type, number of properties, average listing price for the state's properties, and the trulia resource uri. 

The user can request housing information about a single state or for all states. To compare information for two states a user must make multiple single state calls. 

##GET List of All States

To make a GET request for all state data a user makes a call to http://www.virtual-address.space/api/state

This GET request will return an array of state information. Our front end uses this call to populate all state pages. 

A sample single state call to http://www.virtual-address.space/api/state will produce a json output similar to the following output, only it will contain the following information for NY, CA, TX, WA (our areas of interest).

```
{
  "CA": {
    "latitude": "37.261463",
    "longitude": "-119.61164",
    "state_code": "CA",
    "state_name": "California"
  },
  "NY": {
    "latitude": "42.946097",
    "longitude": "-75.507057",
    "state_code": "NY",
    "state_name": "New York"
  },
  "TX": {
    "latitude": "31.497160",
    "longitude": "-99.358380",
    "state_code": "TX",
    "state_name": "Texas"
  },
  "WA": {
    "latitude": "47.367338",
    "longitude": "-120.42532",
    "state_code": "WA",
    "state_name": "Washington"
  }
}

##GET Single State Information

+ Parameters
    + Stateid (required, string) 

A call to http://www.virtual-address.space/api/states/<state_code> will return the data for the specified state. The stateid is a two letter abbreviated code which is unique to the state. For instance, the code for Texas is TX. A GET request with the TX code will return the following json that includes a list of cities in that state as well as a summary of listing data for that state.

{
  "cities": {
    "05000": {
      "city_id": "05000",
      "city_name": "Austin",
      "latitude": "30.265887",
      "longitude": "-97.745876",
      "state_code": "TX"
    },
    "07396": {
      "city_id": "07396",
      "city_name": "Bellevue",
      "latitude": "33.6338544894988",
      "longitude": "-98.0163214693602",
      "state_code": "TX"
    },
    "19000": {
      "city_id": "19000",
      "city_name": "Dallas",
      "latitude": "32.775728",
      "longitude": "-96.798477",
      "state_code": "TX"
    },
    "35000": {
      "city_id": "35000",
      "city_name": "Houston",
      "latitude": "29.754839",
      "longitude": "-95.365104",
      "state_code": "TX"
    }
  },
  "stats": {
    "51": {
      "avg_listing_price": "389681",
      "id": 51,
      "med_listing_price": "277473",
      "num_properties": "39109",
      "property_type": "All Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "52": {
      "avg_listing_price": "399421",
      "id": 52,
      "med_listing_price": "137555",
      "num_properties": "588",
      "property_type": "1 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "53": {
      "avg_listing_price": "246210",
      "id": 53,
      "med_listing_price": "169593",
      "num_properties": "3097",
      "property_type": "2 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "54": {
      "avg_listing_price": "285476",
      "id": 54,
      "med_listing_price": "215097",
      "num_properties": "15975",
      "property_type": "3 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "55": {
      "avg_listing_price": "422477",
      "id": 55,
      "med_listing_price": "341389",
      "num_properties": "14038",
      "property_type": "4 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "56": {
      "avg_listing_price": "667787",
      "id": 56,
      "med_listing_price": "456424",
      "num_properties": "3748",
      "property_type": "5 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "57": {
      "avg_listing_price": "1592651",
      "id": 57,
      "med_listing_price": "771707",
      "num_properties": "321",
      "property_type": "6 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "58": {
      "avg_listing_price": "2597785",
      "id": 58,
      "med_listing_price": "982114",
      "num_properties": "74",
      "property_type": "7 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "59": {
      "avg_listing_price": "2208287",
      "id": 59,
      "med_listing_price": "1553000",
      "num_properties": "22",
      "property_type": "8 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "60": {
      "avg_listing_price": "5250080",
      "id": 60,
      "med_listing_price": "2178571",
      "num_properties": "13",
      "property_type": "9 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "61": {
      "avg_listing_price": "3008709",
      "id": 61,
      "med_listing_price": "2965786",
      "num_properties": "6",
      "property_type": "10 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-12"
    },
    "62": {
      "avg_listing_price": "415439",
      "id": 62,
      "med_listing_price": "289450",
      "num_properties": "24685",
      "property_type": "All Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "63": {
      "avg_listing_price": "525410",
      "id": 63,
      "med_listing_price": "148500",
      "num_properties": "373",
      "property_type": "1 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "64": {
      "avg_listing_price": "256589",
      "id": 64,
      "med_listing_price": "182245",
      "num_properties": "1877",
      "property_type": "2 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "65": {
      "avg_listing_price": "298659",
      "id": 65,
      "med_listing_price": "224900",
      "num_properties": "9672",
      "property_type": "3 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "66": {
      "avg_listing_price": "437791",
      "id": 66,
      "med_listing_price": "348250",
      "num_properties": "9150",
      "property_type": "4 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "67": {
      "avg_listing_price": "695985",
      "id": 67,
      "med_listing_price": "468498",
      "num_properties": "2551",
      "property_type": "5 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "68": {
      "avg_listing_price": "1752797",
      "id": 68,
      "med_listing_price": "897450",
      "num_properties": "210",
      "property_type": "6 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "69": {
      "avg_listing_price": "2965977",
      "id": 69,
      "med_listing_price": "1407250",
      "num_properties": "57",
      "property_type": "7 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "70": {
      "avg_listing_price": "2111666",
      "id": 70,
      "med_listing_price": "1846250",
      "num_properties": "13",
      "property_type": "8 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "71": {
      "avg_listing_price": "6697849",
      "id": 71,
      "med_listing_price": "4250000",
      "num_properties": "10",
      "property_type": "9 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    },
    "72": {
      "avg_listing_price": "3025000",
      "id": 72,
      "med_listing_price": "3025000",
      "num_properties": "3",
      "property_type": "10 Bedroom Properties",
      "state_code": "TX",
      "week_of": "2016-03-19"
    }
  }
}
```

##Cities

http://www.virtual-address.space/api/cities

Our API supports two calls that return json information about real estate data for US cities. The json files return the following information: stateid, state name, property type, number of properties, average listing price for the state's properties, and the trulia resource uri. 

Every state has a number of cities. We do not provide housing data for every single city in the United States - rather we pick certain cities that are more likely to  They can again request information for a single city or all the cities in our database. 

## GET All Cities 

To make a GET request for all state data a user makes a call to http://www.virtual-address.space/api/cities

This GET request will return a json array of state information. Our front end uses this call to populate all state pages. 

A sample single state call to http://www.virtual-address.space/api/cities will produce a json output similar to the following output, only it will contain the following information for every city in our database, not just 3.


http://www.virtual-address.space/api/cities/<cityID>

```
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
```
       
## GET A Specific City 

+ Parameters
    + City ID (required, string) 

A call to http://www.virtual-address.space/api/cities/<cityID> will return the housing data for the specified city. The city ID is the unique identifier for a city. For instance, to retrieve the data for Austin you simply need to enter the City ID returned in the response received at the all cities query. A GET request for Austin will return a list of all neighborhoods in a city as well as the summary of listing statistics for that city in the following json.

```
{
  "neighborhoods": {
    "11756": {
      "city_id": "05000",
      "neighborhood_id": "11756",
      "neighborhood_name": "Meadows Of Brushy Creek",
      "state_code": "TX"
    },
    "29023": {
      "city_id": "05000",
      "neighborhood_id": "29023",
      "neighborhood_name": "Pecan Bottom On Lake Austin",
      "state_code": "TX"
    },
    "29024": {
      "city_id": "05000",
      "neighborhood_id": "29024",
      "neighborhood_name": "Lake Austin Village",
      "state_code": "TX"
    },
    "29025": {
      "city_id": "05000",
      "neighborhood_id": "29025",
      "neighborhood_name": "The Golf Club At Avery Ranch",
      "state_code": "TX"
    },
    "29026": {
      "city_id": "05000",
      "neighborhood_id": "29026",
      "neighborhood_name": "Sonesta West",
      "state_code": "TX"
    },
    "29027": {
      "city_id": "05000",
      "neighborhood_id": "29027",
      "neighborhood_name": "Valle Escondido",
      "state_code": "TX"
    },
    "29028": {
      "city_id": "05000",
      "neighborhood_id": "29028",
      "neighborhood_name": "The Village Of Angus Valley",
      "state_code": "TX"
    },
    "29030": {
      "city_id": "05000",
      "neighborhood_id": "29030",
      "neighborhood_name": "Pioneer Hill",
      "state_code": "TX"
    },
    "29031": {
      "city_id": "05000",
      "neighborhood_id": "29031",
      "neighborhood_name": "Angel Pass",
      "state_code": "TX"
    },
    "29032": {
      "city_id": "05000",
      "neighborhood_id": "29032",
      "neighborhood_name": "Spicewood Bend",
      "state_code": "TX"
    },
    "29035": {
      "city_id": "05000",
      "neighborhood_id": "29035",
      "neighborhood_name": "Watersedge At River Place",
      "state_code": "TX"
    },
    "29036": {
      "city_id": "05000",
      "neighborhood_id": "29036",
      "neighborhood_name": "Canyon Rim",
      "state_code": "TX"
    },
    "29037": {
      "city_id": "05000",
      "neighborhood_id": "29037",
      "neighborhood_name": "Bridgehead",
      "state_code": "TX"
    },
    "29038": {
      "city_id": "05000",
      "neighborhood_id": "29038",
      "neighborhood_name": "Oakchase",
      "state_code": "TX"
    },
    "29040": {
      "city_id": "05000",
      "neighborhood_id": "29040",
      "neighborhood_name": "Sanctuary At Coldwater",
      "state_code": "TX"
    },
    "29041": {
      "city_id": "05000",
      "neighborhood_id": "29041",
      "neighborhood_name": "Hillcrest Village",
      "state_code": "TX"
    },
    "29043": {
      "city_id": "05000",
      "neighborhood_id": "29043",
      "neighborhood_name": "Palladio Point",
      "state_code": "TX"
    },
    "29045": {
      "city_id": "05000",
      "neighborhood_id": "29045",
      "neighborhood_name": "The Terraces",
      "state_code": "TX"
    },
    "29046": {
      "city_id": "05000",
      "neighborhood_id": "29046",
      "neighborhood_name": "The Market At Three Points",
      "state_code": "TX"
    },
    "29047": {
      "city_id": "05000",
      "neighborhood_id": "29047",
      "neighborhood_name": "Windmill Bluff Estates",
      "state_code": "TX"
    },
    "29048": {
      "city_id": "05000",
      "neighborhood_id": "29048",
      "neighborhood_name": "Shadow Oaks",
      "state_code": "TX"
    },
    "29049": {
      "city_id": "05000",
      "neighborhood_id": "29049",
      "neighborhood_name": "Bull Creek Ranch",
      "state_code": "TX"
    },
    "29050": {
      "city_id": "05000",
      "neighborhood_id": "29050",
      "neighborhood_name": "Panther Hollow",
      "state_code": "TX"
    },
    "29051": {
      "city_id": "05000",
      "neighborhood_id": "29051",
      "neighborhood_name": "Silverado Mobile Home Park",
      "state_code": "TX"
    },
    "29052": {
      "city_id": "05000",
      "neighborhood_id": "29052",
      "neighborhood_name": "Shepherd Mountain",
      "state_code": "TX"
    },
    "29209": {
      "city_id": "05000",
      "neighborhood_id": "29209",
      "neighborhood_name": "Universal Heights",
      "state_code": "TX"
    },
    "29210": {
      "city_id": "05000",
      "neighborhood_id": "29210",
      "neighborhood_name": "North Central Estates",
      "state_code": "TX"
    },
    "29211": {
      "city_id": "05000",
      "neighborhood_id": "29211",
      "neighborhood_name": "Rio Robles",
      "state_code": "TX"
    },
    "6149": {
      "city_id": "05000",
      "neighborhood_id": "6149",
      "neighborhood_name": "Windsor Park",
      "state_code": "TX"
    },
    "6150": {
      "city_id": "05000",
      "neighborhood_id": "6150",
      "neighborhood_name": "Windsor Road",
      "state_code": "TX"
    },
    "6151": {
      "city_id": "05000",
      "neighborhood_id": "6151",
      "neighborhood_name": "Wooten",
      "state_code": "TX"
    },
    "6152": {
      "city_id": "05000",
      "neighborhood_id": "6152",
      "neighborhood_name": "Zilker",
      "state_code": "TX"
    }
  },
  "stats": {
    "48": {
      "avg_listing_price": "1008492",
      "city_id": "05000",
      "id": 48,
      "med_listing_price": "482866",
      "num_properties": "1497",
      "property_type": "All Properties",
      "week_of": "2016-03-12"
    },
    "49": {
      "avg_listing_price": "380986",
      "city_id": "05000",
      "id": 49,
      "med_listing_price": "297693",
      "num_properties": "28",
      "property_type": "1 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "50": {
      "avg_listing_price": "451373",
      "city_id": "05000",
      "id": 50,
      "med_listing_price": "383435",
      "num_properties": "100",
      "property_type": "2 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "51": {
      "avg_listing_price": "589139",
      "city_id": "05000",
      "id": 51,
      "med_listing_price": "403899",
      "num_properties": "481",
      "property_type": "3 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "52": {
      "avg_listing_price": "842246",
      "city_id": "05000",
      "id": 52,
      "med_listing_price": "460005",
      "num_properties": "596",
      "property_type": "4 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "53": {
      "avg_listing_price": "1524909",
      "city_id": "05000",
      "id": 53,
      "med_listing_price": "967686",
      "num_properties": "212",
      "property_type": "5 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "54": {
      "avg_listing_price": "4682337",
      "city_id": "05000",
      "id": 54,
      "med_listing_price": "3147143",
      "num_properties": "35",
      "property_type": "6 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "55": {
      "avg_listing_price": "7125791",
      "city_id": "05000",
      "id": 55,
      "med_listing_price": "4478571",
      "num_properties": "13",
      "property_type": "7 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "56": {
      "avg_listing_price": "9999000",
      "city_id": "05000",
      "id": 56,
      "med_listing_price": "9999000",
      "num_properties": "2",
      "property_type": "8 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "57": {
      "avg_listing_price": "4839286",
      "city_id": "05000",
      "id": 57,
      "med_listing_price": "4839286",
      "num_properties": "2",
      "property_type": "9 Bedroom Properties",
      "week_of": "2016-03-12"
    },
    "58": {
      "avg_listing_price": "1121668",
      "city_id": "05000",
      "id": 58,
      "med_listing_price": "514670",
      "num_properties": "1064",
      "property_type": "All Properties",
      "week_of": "2016-03-19"
    },
    "59": {
      "avg_listing_price": "367443",
      "city_id": "05000",
      "id": 59,
      "med_listing_price": "250000",
      "num_properties": "19",
      "property_type": "1 Bedroom Properties",
      "week_of": "2016-03-19"
    },
    "60": {
      "avg_listing_price": "522402",
      "city_id": "05000",
      "id": 60,
      "med_listing_price": "395600",
      "num_properties": "53",
      "property_type": "2 Bedroom Properties",
      "week_of": "2016-03-19"
    },
    "61": {
      "avg_listing_price": "640076",
      "city_id": "05000",
      "id": 61,
      "med_listing_price": "435888",
      "num_properties": "324",
      "property_type": "3 Bedroom Properties",
      "week_of": "2016-03-19"
    },
    "62": {
      "avg_listing_price": "910047",
      "city_id": "05000",
      "id": 62,
      "med_listing_price": "462995",
      "num_properties": "436",
      "property_type": "4 Bedroom Properties",
      "week_of": "2016-03-19"
    },
    "63": {
      "avg_listing_price": "1592174",
      "city_id": "05000",
      "id": 63,
      "med_listing_price": "1148248",
      "num_properties": "168",
      "property_type": "5 Bedroom Properties",
      "week_of": "2016-03-19"
    },
    "64": {
      "avg_listing_price": "4448251",
      "city_id": "05000",
      "id": 64,
      "med_listing_price": "3396250",
      "num_properties": "31",
      "property_type": "6 Bedroom Properties",
      "week_of": "2016-03-19"
    },
    "65": {
      "avg_listing_price": "7480129",
      "city_id": "05000",
      "id": 65,
      "med_listing_price": "6506000",
      "num_properties": "12",
      "property_type": "7 Bedroom Properties",
      "week_of": "2016-03-19"
    },
    "66": {
      "avg_listing_price": "3500000",
      "city_id": "05000",
      "id": 66,
      "med_listing_price": "3500000",
      "num_properties": "2",
      "property_type": "9 Bedroom Properties",
      "week_of": "2016-03-19"
    }
  }
}
```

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

```
{
  "1008": {
    "city_id": "60102",
    "neighborhood_id": "1008",
    "neighborhood_name": "Centennial",
    "state_code": "CA"
  },
  "10084": {
    "city_id": "35000",
    "neighborhood_id": "10084",
    "neighborhood_name": "Lindsey",
    "state_code": "TX"
  },
  "1009": {
    "city_id": "60102",
    "neighborhood_id": "1009",
    "neighborhood_name": "Farm Hill",
    "state_code": "CA"
  },
  "1010": {
    "city_id": "60102",
    "neighborhood_id": "1010",
    "neighborhood_name": "Friendly Acres",
    "state_code": "CA"
  },
  "1011": {
    "city_id": "60102",
    "neighborhood_id": "1011",
    "neighborhood_name": "Oak Knoll - Redwood Park",
    "state_code": "CA"
  }
}
```

## Pick A Specific Neighborhood 

http://www.virtual-address.space/api/neighborhoods/<nID>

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