CampusPulse Report is a small, frontend-only webapp that lives at https://report.campuspulse.app

Its goal is to help simplify the process of reporting things to the university service desk (powered by servicenow) by creating easy, accessible forms for reporting specific problems (late busses, etc), and then using that information to guide students through the process of reporting that issue in the most effective way possible.


More documentation on how the site works is available at https://report.campuspulse.app/docs

The repository for the site is located at https://github.com/campuspulse/report 

There is also a serverless worker for handling insertion of data into various intermediate database solutions such as airtable. This code is located at https://github.com/CampusPulse/airtable-ingest-serverless/