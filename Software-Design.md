## Data flow diagram

![media-nav-dfd](https://user-images.githubusercontent.com/50853828/229929213-6ee06e9a-a786-41cc-93a6-4a3568163106.png)

## Specifications:
### Gateway: 
Handles requests received from the front-end and performs routing tasks. Request body is expected to contain a JSON file that indicates how the internal services are going to be used, this is decided by the gateway.
### Scraping service: 
Performs the web scraping tasks and returns the data to be processed (JSON).
### Data analysis wrapper service: 
This is just a wrapper service to facilitate the integration of the actual data analysis service. It receives data in JSON format, or the location of the data, passes it to the actual service, and returns what the actual service has returned. There might be a need to wrap the response, this can be decided later.
### Plotting preparation service: 
Prepares the data to be read from the front-end libraries, it returns JSON files that contain the data in the format needed from the front-end.

## Considerations (for discussion):
* Gateway can be implemented by us, or we can use Spring gateway, each solution is sufficient for our purposes, but this decision will reflect on how the other services are implemented, this needs a follow-up.
* We could use news APIs.
