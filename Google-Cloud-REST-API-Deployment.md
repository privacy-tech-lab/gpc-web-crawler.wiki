## • Primary deployment
1. Make sure you download the source code of rest api [here](https://github.com/privacy-tech-lab/gpc-web-crawler/tree/main/rest-api).
2. Before deploying rest api to GCP, make sure rest api works locally. It is always easier to debug locally. Instructions on how to test rest api locally can be found [here](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Running-Locally).
3. Configure your `gcloud cli` properly. Instructions can be found [here](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Google-Cloud-Configurations).
2. Navigate to the root directory of rest api in terminal by running:
```
cd rest-api
```
3. Run
```
gcloud run deploy
```

Fill the `gcloud` prompts in as follows:
```
Source code location: hit <enter> so it uses your current project directory
Service name: hit <enter> which will default to your directory name rest-api
Enable run.googleapis.com?: y
Specify a region: Get from GCP > SQL > ‘acme’ > Overview > Configuration pane > “Located in” value
Enable artifactregistry.googleapis.com?: y
Continue?: y
Allow unauthenticated? y
```
NOTE: If you get an error about "PERMISSION DENIED: Cloud Build API has not been used in project", go to the link in that error to enable it with a button click. Then rerun the above command.

If it’s successful, you will see something like this:

<img width="600" alt="Screen Shot 2023-02-11 at 21 00 32" src="https://user-images.githubusercontent.com/102534933/218325431-4416ca66-b27d-4fae-8f32-d4b0a361eb89.png">


4. Open that <Service URL> in a browser. It should work fine, which indicates that you have completed primary deployment of the rest api. Open <Service URL>/analysis. You will get `Service Unavailable`. Follow the [next instructions](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Google-Cloud-REST-API-Deployment/_edit#-set-up-gcp-socket-path).

## • Set up `GCP socket` path 
1. Go to [console.cloud.google.com](https://console.cloud.google.com/) > Cloud Run. You should see something like this

<img width="1000" alt="Screen Shot 2023-02-11 at 21 00 32" src="https://user-images.githubusercontent.com/102534933/218325872-f1618b31-d0b2-4bab-9682-f2c05ae1882e.png">

2. Click on "rest-api". 

3. Click “Edit & Deploy New Revision”

4. Click the “Connections” tab

5. Click “Add Connection”. Select your MySQL database (In our case, "gpc-crawler-376916"). Also click the “Enable Cloud SQL Admin API”.

6. Click "Deploy".

<img width="800" alt="Screen Shot 2023-02-11 at 21 00 32" src="https://user-images.githubusercontent.com/102534933/218326190-d95b6d78-9f93-4671-8fa2-f79744f9f5fe.png">

These steps create a new container revision with these updated settings and deploy it directly from the GCP UI.

## • Store DB Credentials in Secrets Manager
In order to access the database, your container needs to have DB credentials. If you look carefully, there is a section in the last image that says "Secrets". You will store all your DB credentials there. Below are the instructions for creating "Secrets".
1. Go to [console.cloud.google.com](https://console.cloud.google.com/) > Secrets Manager
2. Create 3 secrets with these names:
   - `DB_USER` (Your SQL database username)

   - `DB_PASS` (Your SQL database user password)

   - `DB_NAME` (Your SQL database name)

   For Google Cloud MySQL configurations, reference [here](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Google-Cloud-MySQL-Configurations).


