We have three different data models: State, City, and Neighborhood. State has a one to many relationship with city and city has a one to many relationship with neighborhood. 

##State

State contains housing information at a state level. 

| Name of Data       | What Kind of Data           | 
| ------------- |:-------------:| 
| State_id   | unique numeric id for the state | 
| state_code     | two letter abbreviation for the state name      |  
| state_name | the name of the state      | 
| property_type | the listing type |
| avg_listing_price | the average listing price |



##City

City contains housing information at a city level

| Name of Data | What Kind of Data |
| ------------ | :----------------: |
| city_id  | unique numeric id for the city |
| city_name | the name of the city | 
| state_code | the name of the state the city is in |
| property_type | the listing type |
| avg_listing_price | the average listing price |

##Neighborhood

Neighborhood contains housing information at a neighborhood level

| Name of Data | What Kind of Data |
| ------------ | :----------------: |
| neighborhood_id  | unique numeric id for the neighborhood |
| neighborhood_name | the name of the neighborhood | 
| state_code | the name of the state the neighborhood is in |
| city_id  | unique numeric id of the city the neighborhood is in |
| property_type | the listing type |
| avg_listing_price | the average listing price |
