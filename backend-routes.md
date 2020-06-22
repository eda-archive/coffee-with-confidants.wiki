# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `session`
* `POST /api/session` - logs in a confidant
* `DELETE /api/session` - logs out a confidant
### `conurbations`
* `GET /api/conurbations` - returns information concerning the cities available to the app. Useful primarily for filtering database entries of all other types and potentially in implementation of a method allowing confidants to switch conurbations if they move or travel.
### `confidants`
* `GET /api/confidants` - returns confidants filtered by `data / params`
* `GET /api/confidants/:id` - returns a particular confidant
* `POST /api/confidants` - signs up a new confidant
* `PATCH /api/confidants/:id` - allows editing a confidant, perhaps to change conurbations or host status
* `DELETE /api/confidants/:id` - it is unethical to disallow a confidant from quitting CWC entirely
### `confabs`
* `GET /api/:location_id/confabs` - returns confabs from a conurbation
* `GET /api/:location_id/confabs/:id` - returns a confab from a conurbation
* `POST /api/:location_id/confabs` - creates a new confab
* `PATCH /api/:location_id/confabs/:id` - allows a host to edit a confab, perhaps to change its `end_time`
* `DELETE /api/:location_id/confabs/:id` - allows a host to delete a confab
### `conflations`
* `POST /api/:location_id/confabs/:confab_id/conflations` - allows a confidant to join a confab as a conflation
* `DELETE /api/:location_id/confabs/:confab_id/conflations` - allows a confidant to unjoin a confab by removing the conflation