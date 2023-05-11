## Data flow diagram


![media-nav-backend](https://github.com/yazsul/media-nav/assets/50853828/9d76f747-b5f2-42c8-b67b-0c99908654ff)

## Specification:
### Gateway: 
Handles requests received from the front-end and performs routing tasks. Request body is expected to contain a JSON file that indicates how the internal services are going to be used, this is decided by the gateway.
### Scraping service: 
Performs the web scraping tasks and returns the data to be processed (JSON).
### Data analysis service wrapper: 
This is just a wrapper to facilitate the integration of the actual data analysis service. It receives data in JSON format, or the location of the data, passes it to the actual service, and returns what the actual service has returned. The response is returned to the front-end by the gateway.

## Considerations (for discussion):
* Gateway can be implemented by us, or we can use Spring gateway, each solution is sufficient for our purposes, but this decision will reflect on how the other services are implemented, this needs a follow-up.
* We could use news APIs.
