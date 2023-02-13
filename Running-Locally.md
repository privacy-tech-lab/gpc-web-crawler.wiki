## • Download the local version
1. Currently there is only cloud version in our repo. By cloud version, I mean the rest api and selenium standalone firefox has been deployed to the Google Cloud Run. The so-called local version of analysis extension still uses Google Cloud MySQL as the database. For a completely local analysis extension, check Step 12. 
2. To get the local version, I recommend checkout the commit `49d250185e7c54e59b7d0f7d88e55a7ea9bd8906`. Make sure you have git command line tool installed. Clone the `gpc-web-crawler` repo. Open a terminal and navigate under the project directory, run
```console
git checkout 49d250185e7c54e59b7d0f7d88e55a7ea9bd8906
```
## • How to run REST API and analysis extension locally

1. navigate to the `rest-api` folder, and run

```console
npm install
```

2. Create a `.env` file. Enter hostname, database name, username, password, and database instance name according to the following template:

```console
DB_HOST=12.345.678.910
DB_NAME=yourdbname
DB_USER=yourusername
DB_PASS=yourpassword
DB_INSTANCE_NAME=yourdbinstancename
```

3. To run the REST API and test if the connection with Google Cloud MySQL is established, under the `database` folder, run

```console
node index.js
```

4. If the `ETIMEDOUT` error appears, follow the instructions [here](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Google-Cloud-MySQL-Configurations#-allowlist-your-ip-address-in-google-cloud-mysql-instance) to allowlist your IP address in the Google Cloud Instance. 

5. If no error is displayed, open a browser and navigate to `http://localhost:8080/analysis` and check if you can see the analysis data.

6. An alternative way to check your connection and obtain a GUI for MySQL:

Download MySQL workbench [here](https://www.mysql.com/products/workbench/). Follow the instructions to add your MySQL connection and see if it is successful.

7. Make sure your REST API is running on one terminal. Open another terminal, navigate to the `gpc-analysis-extension` folder. Build the project by running `npm run build`, which will create a built for Firefox in `.../gpc-optmeowt/dist/firefox/`.

8. Open a Firefox browser, navigate to the addons page with developer privileges at `about:debugging#/runtime/this-firefox`.

9. Under `Temporary extensions`, click `Load Temporary Add-on...`.

10. Select the manifest from the directory where you built OptMeowt, by default `/gpc-analysis-extension/dist/firefox/manifest.json/`.

11. After the extension is installed, you should be able to see the extension icon turning yellow. After about 10 seconds, the icon will turn back to blue. This means one analysis run is complete. You can view the analysis result at `http://localhost:8080/analysis`.

12. You can also get analysis data through downloading the csv data. You can use the keyboard shortcuts for downloading the csv by pressing `Option + Shift + C` (For Mac). This step does not require the rest api. Analysis data is stored in the browser database. This functionality is preserved in the cloud crawler as well.

## • How to run a completely local crawler
1. navigate to the `selenium-optmeowt-crawler` folder, and run

```console
npm install
```
2. The crawler runs in a headless browser (browser with not GUI) by default. To use a headful browser, replace `headless` in the crawler script with `headful`.

3. To start the crawler, run
```console
node local-crawler.js
```

4. If you are using a headless crawler, you can check the terminal for the status of your crawler. If you are using a headful crawler, you should see a newly opened Firefox Nightly browser. 

## • How to run a docker crawler locally
1. Make sure you have [docker](https://www.docker.com/) installed. I recommend installing the docker desktop. 
2. Navigate to the `selenium-optmeowt-crawler` folder, and on the terminal, run

```console
npm install
```
3. On your terminal, run
```console
docker run -d -p 4444:4444 -v /dev/shm:/dev/shm selenium/standalone-firefox:dev
```
Check your docker desktop > Container. You should see a running container with IMAGE `selenium/standalone-firefox:dev` and PORT(S) `4444:4444`.
4. Open a browser and visit http://localhost:4444. You should see `Selenium Grid` running.