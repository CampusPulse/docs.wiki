CampusPulse Events is a project within CampusPulse that aims to solve the problem of "too many emails" on campus.

The project aims to create a useful data feed of all (public) events on campus to help enable more cool student projects like:

* Discord bots that can help student clubs and discord servers create a curated event feed tailored to that groups interests
* Projects that help people find cool events happening around them (maybe by gamifying the process?)
* Any other creative alternatives to help put event information where it is most contextually relevant to students


This project consists of several repositories:
* https://github.com/CampusPulse/event-data-ingest - The (overkill) scraper that actually fetches event data from various places
* https://github.com/CampusPulse/event-data-schema - The pydantic schema definitions for the normalized/standardized event feed
* https://github.com/CampusPulse/event-ingest-public-worker/ - The Github actions that run the scraper periodically and send the data to the API
* https://github.com/CampusPulse/events-api - The API that handles and processes the data and serves the endpoints
* https://github.com/CampusPulse/events-frontend - The frontend website visible on https://events.campuspulse.app


Note: The data scraping pipeline in use here has been adapted (several times) and is originally based on the open source pipeline that was used to run the vaccinatethestates vaccine finder website during COVID. There are likely references to vaccines, housing, and various other incorrect documentation throughout the scraper portions of the project. Help is absolutely wanted in cleaning these old references up, so feel free to open a Pull Request