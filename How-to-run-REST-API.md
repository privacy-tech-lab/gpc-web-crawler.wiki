**Note**: We Dockerized our Crawler. Please follow the instructions in the readme to set up the [Crawler with Docker](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#4-development). The following instructions are for setting up our Crawler pre-Dockerization, which is deprecated. You can find the files of the pre-dockerized crawler in the [June 2024 release](https://github.com/privacy-tech-lab/gpc-web-crawler/releases/tag/V2.0.3), for which these instructions apply. 

1. Navigate to the `rest-api` folder, and run

   ```console
   npm install
   ```

2. Create a file named `.env` with the following information: 

   ```console
   DB_CONNECTION=mysql
   DB_HOST=localhost
   DB_DATABASE=analysis
   DB_USERNAME=root
   DB_PASSWORD=
   ```

3. To run the REST API without the debugging table, run

   ```console
   node index.js
   ```

   To run the REST API with the debugging table, run 

   ```console
   node index.js debug
   ```

   For more information on the debugging table, see the [Wiki](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Setting-Up-Local-SQL-Database#3-debugging-table-optional).

4. Open a browser and navigate to `http://localhost:8080/analysis` and check if you can see the analysis data.