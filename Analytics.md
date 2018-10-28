We use Google Tag Manager (GTM) coupled with Google Analytics (GA) to implement analytics.
We have a digitalData object served from our api, the route is `/api/digitalData`, this endpoint is populated with user information from passport, as well as populated via client side javascript. This object is a constant work in progress, where we house any data about the page, user, browser, screen size, etc so we can have an easier way to track analytics.

Analytics tracking is written in custom js within GTM. The tags are then passed to our GA suite, where the analytics are saved.

As more events are captured, we will add ones we wish to capture and document them here.

# Events captured
### User
| Event Category | Event Action | Event Label (logged in) | Event Label (not logged in) |
|    :---:     |     :---:      |     :---:     |     :---:     |
| User Data    | User           | firstName: Jason , lastName: Schmitt , teamName: Slingers  | firstName: guest , lastName: guest , teamName: guest    |
| Click     | Header Username       | n/a      | n/a      |
| git diff     | git diff       | git diff      | git diff      |

Event Label: (if logged in) firstName: Jason | lastName: Schmitt | teamName: Slingers
Event Label: (if not logged in) firstName: guest | lastName: guest | teamName: guest
