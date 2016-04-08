#Routing

Routing is done in app.py . It overrides app.route with various inputs. All functions return json data to pages that match the function call. For calls without specific parameters, they return all the data for the particular model. For calls with specific parameters the function returns the json only for that specific city, state, or neighborhood.

For instance


@app.route('/api/cities/<cityID>')

def api_city_spec(cityID):

will take the cityID for the given city and then use that key to access the data in our database with it. This is then returned as a json file by the function. This json is used by the front end to populate the webpage with city data. There are 6 api functions:

@app.route('/api/state/')

def api_state_all():

@app.route('/api/state/<statecode>')

def api_state_spec(statecode):

@app.route('/api/cities/')

def api_cities_all():

@app.route('/api/cities/<cityID>')

def api_city_spec(cityID):

@app.route('/api/neighborhoods/')

def api_neighborhood_all():

@app.route('/api/neighborhood/<nID>')

def api_neighborhood_spec(nID):

