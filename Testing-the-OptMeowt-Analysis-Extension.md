After making modifications to the OptMeowt Analysis extension, it must be re-packed into an XPI file (instructions [here](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Pack-Extension-in-XPI-Format)). Then, it can be tested to ensure it is analyzing sites properly.

The extension can be tested either by running the crawler, where extension installation and site loading is done by Selenium, or by dragging and dropping the XPI file into a Firefox Nightly browser, where you have installed the extension and are loading sites. Regardless of the installation and site loading method, the extension will automatically start analysis after a site has loaded, and you must be running the REST API for analysis data to be added to the database. The advantage of installing the extension by dragging and dropping it into a Firefox Nightly browser is that you are not using Selenium to load the site. Many sites will block you if you use Selenium to load it too many times.

Visually, a proper analysis sequence will look like this: 1) site loads 2) after 7 seconds, the extension logo turns yellow 3) site reloads 4) after 7 seconds, extension logo turns back to blue 5) data for that site should be in the database. If this sequence doesn’t happen, it is useful to look at the logs in the debugging table to see where things went wrong. Any debugging logs are posted to the debugging table in `analysis.js` using the function `post_to_debug`.

Look to make sure that data was added to the database and that the REST API is still running. Then, you should verify that the data added to the database is correct. To do this, compare the data in the database to the data you manually collect for that site before and after a GPC signal is sent. GPC signals can be sent in Firefox Nightly by visiting `about:config` and toggling the two settings below to true:

<img width="950" alt="Screenshot 2024-03-11 at 12 47 20 AM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/a2553e2f-888e-410a-b9fe-474b56a621f9">. 

To collect manual data, open the Firefox developer tools by holding down the fn key and pressing f12 (on a Mac). You can manually check that correct data was collected for all database columns, but usually it suffices to just check the ones you have modified.

APIs: Check that the USPS and GPP data returned by their respective APIs in the console log matches the data logged in the database by the extension. Use the following commands:

- `__uspapi('getUSPData', 1, (data) => { console.log("USP Data: ", data); });`
- `__gpp('ping', (data, success) => {console.log(data, success ); });`
- if the site has GPP version 1 and you can't see a GPP string from the ping result, use this command instead: `__gpp('getGPPData', (data, success) => {console.log(data, success ); });`.

Here's an example of what this looks like when the site has both implemented.

<img width="950" alt="Screenshot 2024-03-11 at 12 19 40 AM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/c4ea45f3-3e4d-4eb3-9fdd-7c68c658bcef">  

If a reference error is returned for an API call (like below), the database should have the value null for that column.

<img width="599" alt="Screenshot 2024-03-11 at 12 42 12 AM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/3613ac54-66cf-4b34-b49b-a7964e67c50d">  

Cookies: Check that the values for the US privacy (named usprivacy or us_privacy), OptanonConsent, OneTrustWPCCPAGoogleOptOut, and OTGPPConsent cookies in the first party cookies under the Storage section of the browser developer tools matches the data logged in the database by the extension. 

Here's an example of what this looks like when all cookies exist. 

<img width="950" alt="Screenshot 2024-03-11 at 12 30 27 AM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/7b897d4b-659f-4b54-bad9-230f63969f23">  

If a cookie does not exist, the database should have a value of null for that cookie.