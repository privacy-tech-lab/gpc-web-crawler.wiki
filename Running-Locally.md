## • Download the local version
1. Currently there is only cloud version in our repo. By cloud version, I mean the rest api and selenium standalone firefox has been deployed to the Google Cloud Run. The so-called local version still uses Google Cloud MySQL as the database. To get the local version, I recommend checkout the commit `49d250185e7c54e59b7d0f7d88e55a7ea9bd8906`. See Step2
2. Make sure you git command line tool installed. Clone the `gpc-web-crawler` repo. Open a terminal and navigate under the project directory, run
```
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

## • How to run the crawler locally