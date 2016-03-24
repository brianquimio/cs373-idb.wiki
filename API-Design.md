Our RESTful API currently returns data for the static pages on our site. These pages come in three classes: State, City, and Friendly Neighborhood. The purpose of our site is to help newly hired young professionals choose their career destination city. As the API currently stands it retrieves static information highlighted below - and as we proceed with our development it will retrieve the dynamic information.

We used the API Blueprint on APIary to create our API. 

**State Information**

The User can request information about a single state, multiple states, or all states. 

A sample call to http://www.virtual-address.space/api/state=CA will produce the following output. 

    {
                "State": "California",
                "Stateid": "CA",
                "Property Type": "All Properties",
                "Num Properties": 36309,
                "Avg Listing": 759071,
                "resourceURI": "http://api.trulia.com/webservices.php?library=TruliaStats&function=getStateStats&state=CA&startDate=2016-01-01&endDate=2016-03-22&statType=listings&apikey=nctn3tmtxydytsqj6bmzjzrg"
                    }