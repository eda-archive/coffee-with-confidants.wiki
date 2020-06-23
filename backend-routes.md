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
* `GET /api/confidants/:id` - returns a particular confidant
* `POST /api/confidants` - signs up a new confidant
* `PATCH /api/confidants/:id` - allows editing a confidant, perhaps to change conurbations or host status
* `DELETE /api/confidants/:id` - it is unethical to disallow a confidant from quitting CWC entirely (this behavior will be disabled for the demo user)
### `confabs`
* `GET /api/conurbations/:location_id/confabs` - returns confabs from a conurbation
* `GET /api/confabs/:id` - returns a single confab
* `POST /api/conurbations/:location_id/confabs` - creates a new confab
* `PATCH /api/confabs/:id` - allows a host to edit a confab, perhaps to change its `end_time`
* `DELETE /api/confabs/:id` - allows a host to delete a confab
### `conflations`
* `POST /api/confabs/:confab_id/conflations` - allows a confidant to join a confab as a conflation
* `DELETE /api/confabs/:confab_id` - allows a confidant to unjoin a confab by removing the conflation (the `ccId` from state will be used in conjunction with the `confab_id` to access the exact conflation)