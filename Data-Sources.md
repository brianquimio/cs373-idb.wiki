# Trulia

## RESTful API

The [Trulia API](http://developer.trulia.com) offers two libraries for accessing dataset.

[LocationInfo](http://developer.trulia.com/index.php/docs/LocationInfo): Offers geographical location information, including longitude and latitude for the following classes:

* Neighborhoods in a City
* Cities in a State
* Counties in a State
* List of all 50 States
* Zip codes in a State

[TruliaStats](http://developer.trulia.com/index.php/docs/TruliaStats): Allows you to access the following statistics pertaining to Trulia's web traffic and for sale listing data on Trulia:

** Avg. and median listing price of homes on Trulia
** Avg. and median listing price of homes on Trulia by number of bedrooms
** Number of listed homes on Trulia
** Number of listed homes on Trulia by number of bedrooms
** Percent of total Trulia traffic to locations of interest

## Python API Wrapper

Virtual Address Space provides a python class for accessing the Trulia API. Our methodology for doing so was to create a class for each Trulia library. Each instance of these classes accept 
```
>>> from static.other.locations import *`
>>> stats = Stats('My_API_Key')
```

The instance of the Location and Stats classes you just created can be used to query Trulia's RESTful API using the accessor methods.

### Location methods
These methods can be used to construct a class that can access dimensional data related to Neighborhoods, Zipcodes, Cities, or States.

* Constructor: In order to have create an instance of the Location class, you must first register for an API key (string) with Trulia. Once you have that, you can instantiate this class with a call the constructor method:

`>>> example_locations = Location(My_API_Key)`

Accessors -- The Trulia data can be accessed via the following class methods:
get_cities_in_state(state): This method can be called to get a list of OrderedDicts that represent each city. Each OrderedDict contains the fields below.
* 'cityId' : a string that is used as a unique identifier for that city
* 'name' : a string that is the name for that city
* 'longitude' : the longitudinal coordinates of the city center
* 'latitude' : the latitudinal coordinates for the city center

Example call:

`>>> example_locations = Location(My_API_Key)`

`>>> cities_example = example_locations.get_cities_in_state('TX')`

`>>> city = cities_example[0]`

`OrderedDict([('cityId', '00100'), ('name', 'Abbott'), ('longitude', '-97.0802300051232'), ('latitude', '31.8941355016836')])`