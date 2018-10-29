We use Google Tag Manager (GTM) coupled with Google Analytics (GA) to implement analytics.
We have a digitalData object served from our api, the route is `/api/digitalData`, this endpoint is populated with user information from passport, as well as populated via client side javascript. This object is a constant work in progress, where we house any data about the page, user, browser, screen size, etc so we can have an easier way to track analytics.

Analytics tracking is written in custom js within GTM. The tags are then passed to our GA suite, where the analytics are saved.

As more events are captured, we will add ones we wish to capture and document them here.

# Events captured
### User
| Event Category | Event Action | Event Label (logged in) | Event Label (not logged in) | Description |
|    :---:     |     :---:      |     :---:     |     :---:     |     :---:     |
| User Data    | User           | firstName: Jason , lastName: Schmitt , teamName: Slingers  | firstName: guest , lastName: guest , teamName: guest    | Gather user info |
| Click     | Header Username       | n/a      | n/a      | Click on username in the header (not a link, just the users text name) |
| git diff     | git diff       | git diff      | git diff      | desc |


