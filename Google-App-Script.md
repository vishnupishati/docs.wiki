### Actions that can be detected.
* New row added can be detected.
* Edit row can detected.
* Delete can't be detected. We need to cache the past data to detect the item deleted.

### App script to Backend
* App script can call backend apis but viceversa is not true. we can use below workaround
* We can use triggers and call an api say for every 1 minute (polling) to get the result back. Because App script is Synchronous.

### Deployment Options
* For local running and testing, we can directly execute the scripts
* For production and commercial distribution use the Add ons
Steps to Create an Add-on
* 1️⃣ Develop your Google Apps Script logic.
* 2️⃣ Use Google Apps Script UI or HTML Service for a user interface.
* 3️⃣ Deploy as a Google Workspace Add-on (via Google Cloud Console).
* 4️⃣ Publish to the Google Workspace Marketplace (optional).

### Scalability
* execution time - 6 minutes max per script run
* Trigger frequency - 1 minute
* API calls - 90 calls /min per user
* concurrent users - 30 concurrent executions
* daily quota - 20000 script executions /day user account