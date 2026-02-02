CampusPulse Access is a directory/map of accessible infrastructure (such as door buttons and elevators) on campus allowing students to easily see what accessible devices are broken *before* it makes them late to class. The site also features an easy way to report broken access points to both other students and RIT.


Check out the playlist of videos about the project at https://www.youtube.com/watch?v=-KsZjtUtoFA&list=PLtsVLA5whdqD7fMxTWadywcnZyeQYuflz


CampusPulse access consists of the following pieces:


- Primary web app (https://access.campuspulse.app): python/flask frontend based on a heavily modified fork of the Tunnelvision codebase (https://tunnelvision.csh.rit.edu).
  - the backend for this app is postgres for the data (access points, statuses, etc) and S3 (backed by a minio) for storing images
- reporting form (https://report.campuspulse.app, see [CampusPulse Report](./CampusPulse-Report)) - github pages site with HTML forms submitting to.....
- serverless function adapter layer (https://github.com/CampusPulse/airtable-ingest-serverless) - hosted using vercel functions free tier. This is what sends the discord notifications and adds the form data to the...
- Incoming reports list: an airtable database where our team manually reviews incoming reports of problems and files FMS tickets for them.
- email-to-url service - This is a feature of the email forwarding service provided by Nearlyfreespeech.net for about 3 cents a day ($11/year).
    - this allows us to add our systems email address to the serviceNow FMS tickets we file so that any updates to those tickets can be sent to an endpoint of our web app and automatically added to the database (thus updating the website).
- suggestion form (https://suggest.campuspulse.app) - another github pages site that just links to some google forms, docs, and jotforms to allow people to learn what access points we still need information/photos for so people can help us expand to covering more things (like door buttons) faster. 
