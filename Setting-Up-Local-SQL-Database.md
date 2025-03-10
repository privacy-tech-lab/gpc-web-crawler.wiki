**Note**: We Dockerized our Crawler. Please follow the instructions in the readme to set up the [Crawler with Docker](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#4-development). The following instructions are for setting up our Crawler pre-Dockerization, which is deprecated. You can find the files of the pre-dockerized crawler in the [June 2024 release](https://github.com/privacy-tech-lab/gpc-web-crawler/releases/tag/V2.0.3), for which these instructions apply. 

## 1. Install and Configure XAMPP

Install xampp from here: https://sourceforge.net/projects/xampp/files/XAMPP%20Mac%20OS%20X/8.0.2/. After installing, there will be xampp folder in your Applications. Open xamppfiles folder, and find the manager-osx file of type application. Open it and start MySQL database and Apache Web Server under manage servers. 

<img width="650" alt="Screenshot 2023-06-01 at 10 22 17 PM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/d2ad7fb0-2dc7-4ba1-a27b-1fb472d5f318">

## 2. Set up SQL Database

Go to http://localhost/phpmyadmin/ to set up the database. Click New and create a database called “analysis”. Then, with the analysis database selected, navigate to the SQL tab.

<img width="650" alt="Screenshot 2023-06-01 at 10 28 46 PM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/064fa2c2-6021-47f3-9f58-ac36127a09a5">

Paste in the following query and click “Go” at the bottom of the page to create a table named “entries”:

```console
CREATE TABLE entries (id INTEGER PRIMARY KEY AUTO_INCREMENT, site_id INTEGER, domain varchar(255), sent_gpc BOOLEAN, gpp_version TEXT, uspapi_before_gpc varchar(255), uspapi_after_gpc varchar(255), usp_cookies_before_gpc varchar(255), usp_cookies_after_gpc varchar(255), OptanonConsent_before_gpc varchar(255), OptanonConsent_after_gpc varchar(255), gpp_before_gpc TEXT, gpp_after_gpc TEXT, urlClassification TEXT, OneTrustWPCCPAGoogleOptOut_before_gpc BOOLEAN, OneTrustWPCCPAGoogleOptOut_after_gpc BOOLEAN, OTGPPConsent_before_gpc TEXT, OTGPPConsent_after_gpc TEXT);
```

## 3. Debugging Table (optional)

This is an optional table that can be set up using the command: 
```console 
CREATE TABLE debug (id INTEGER PRIMARY KEY AUTO_INCREMENT, domain varchar(255), a varchar(4000), b varchar(4000));
```

This table is used as a console log since we have not found a good way to have a console log for the analysis extension during crawls. The purpose of the debugging table is to help identify bugs in the analysis extension as well as help people understand the flow of how a site is analyzed. The columns allow for logging the domain as well as 2 other things of choice. In general, the debugging statements we have included log the line number in column a and the function that contains this line in column b. These statements are used to confirm that the functions are running as expected. The function in analysis.js that posts to the debug table is called post_to_debug. 

To use the debugging table after you set it up, you must run the rest api with: 
```console 
node index.js debug
```

If you don't want to use the debugging table, run the rest api with the usual command:
```console
node index.js 
```

Your choice to use or not use the debugging table will not influence the performance of the Crawler.