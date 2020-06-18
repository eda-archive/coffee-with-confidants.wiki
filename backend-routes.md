# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `conurbations`
* `GET /api/conurbations` - returns information concerning the cities available to the app. Useful primarily for filtering database entries of all other types and potentially in implementation of a method allowing confidants to switch conurbations if they move or travel.
### `confidants`
* `GET /api/:location_id/confidants` - 
### `confabs`
* `GET /api/:location_id/confabs` - returns confabs occurring in a particular 
### `conflations`