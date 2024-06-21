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