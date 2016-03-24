Our RESTful API currently returns data for the static pages on our site. These pages come in three classes: State, City, and Friendly Neighborhood. The purpose of our site is to help newly hired young professionals choose their career destination city. As the API currently stands it retrieves static information highlighted below - and as we proceed with our development it will retrieve the dynamic information.

We used the API Blueprint on APIary to create our API. All requests use http GET

**State Information**

The user can request housing information about a single state, multiple states, or all states. 

A sample single state call to http://www.virtual-address.space/api/state=CA will produce the following output. 

    {
                "State": "California",
                "Stateid": "CA",
                "Property Type": "All Properties",
                "Num Properties": 36309,
                "Avg Listing": 759071,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getStateStats&state=CA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }

**City Information**

Every state has a number of cities, using our service a user will be able to to compare housing and other quality of life factors. They can again request information for a single city, multiple cities, or all the cities - either in the same state or in another. 

In our sample situation, a user wants to compare housing in San Francisco to housing in Seattle then two calls would be made to our sever. Below are two sample outputs. 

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
