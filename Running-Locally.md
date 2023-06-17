## • How to run REST API

1. navigate to the `rest-api` folder, and run

```console
npm install
```

2. Create a `.env` file with the following information: 
```console
DB_CONNECTION=mysql
DB_HOST=localhost
DB_DATABASE=analysis
DB_USERNAME=root
DB_PASSWORD=
```

3. To run the REST API, run

```console
node index.js
```

4. Open a browser and navigate to `http://localhost:8080/analysis` and check if you can see the analysis data.