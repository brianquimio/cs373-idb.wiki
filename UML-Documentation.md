**Data Model**

**State Table**

The State Table has a one to many relationship with the city table. 

The state table's fields and types are:

    State_id: integer
    date: date
    state_name: string
    property_type: string
    num_properties: integer
    avg_listing_price: integer

The primary key is state_id. 

**City Table**
The City Table has a one to many relationship with the Neighnborhood table, and the state table has a many to one relationship with the city table. 

The city table's fields and types are:

    city_id: integer
    date: date
    city_name:string
    property_type: string
    num_properties: integer
    avg_listing_price: integer
    state_id: integer

The primary key is city_id and the foreign key to the state table is state_id.

**Neighborhood Table**

The neighborhood table has no dependent classes and the city table has a many to one relationship with it. 

    Neighborhood_id: integer
    date: date
    neighborhood_name: string
    property_type: string
    num_properties: integer
    avg_listing_price: integer

The Neighborhood Table's primary key is neighborhood_id and it's foreign keys are city_id and state_id. 