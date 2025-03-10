**Note**: We Dockerized our Crawler. Please follow the instructions in the readme to set up the [Crawler with Docker](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#4-development). The following instructions are for setting up our Crawler pre-Dockerization, which is deprecated. You can find the files of the pre-dockerized crawler in the [June 2024 release](https://github.com/privacy-tech-lab/gpc-web-crawler/releases/tag/V2.0.3), for which these instructions apply. 


1. Set up a local SQL database by following the instructions in the [Wiki](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Setting-Up-Local-SQL-Database).

2. Run the REST API by following the instructions in the [Wiki](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/How-to-run-REST-API).

3. With the REST API running, open a new terminal, and navigate to the root directory of selenium-optmeowt-crawler in terminal by running:

   ```console
   cd selenium-optmeowt-crawler
   ```

4. Open sites.csv and enter the URLs of the sites you want to analyze in the first column. Some examples are included in the file.

5. Ensure Firefox Nightly is installed on your computer per the [official Firefox documentation](https://www.mozilla.org/en-US/firefox/channel/desktop/). Depending on where you install it, you may need to change the location of your Firefox Nightly installation in the [Crawler](https://github.com/privacy-tech-lab/gpc-web-crawler/blob/main/selenium-optmeowt-crawler/local-crawler.js). Navigate to line 38 and change change the value following `.setBinary` to Nightly's executable path on your machine. 

6. Install the Crawler's dependencies by running from within the [Crawler directory](https://github.com/privacy-tech-lab/gpc-web-crawler/tree/main/selenium-optmeowt-crawler):

   ```console
   npm install
   ```

7. To start the Crawler, run from within the Crawler directory:
   - For macs:
   ```console
   node local-crawler.js -m
   ```
   - For Windows OS:
   ```console
   node local-crawler.js -w
   ```
   - If you receive the error `WebDriverError: Process unexpectedly closed with status 0`, update Firefox Nightly to the latest version.
   - If you receive the error "Error: Could not locate Firefox on the current system" then find the location of the firefox binary, the default locations can be found in the [official Firefox documentation](https://developer.mozilla.org/en-US/docs/Web/WebDriver/Capabilities/firefoxOptions#:~:text=of%20Firefox%20are%3A-,System,-Default%20location), and run:
   ```console
   node local-crawler.js -bin /path/to/firefox
   ```

 
8. To check the analysis results, open a browser and navigate to <http://localhost:8080/analysis>. Ports may be different depending on your local server setup. So, you would ned to adjust the URL or your configuration accordingly.