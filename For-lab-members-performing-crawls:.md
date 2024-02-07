A list of things to check before starting a crawl:
1. the correct csv file name is in local-crawler.js
2. the rest api is started with the `debug` table on
3. the `entries` and `debug` tables are cleared (do this in phpmyadmin by navigating to Operations and selecting TRUNCATE at the very bottom)
<img width="600" alt="Screenshot 2024-02-06 at 8 42 38 PM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/d16d478a-a9d0-46c5-b7e1-fae21ea9c148">

4. the VPN is on and connected to a LA IP address
5. the xpi file is updated
6. the Mac's display settings ensure that the display won't turn off:
<img width="600" alt="Screenshot 2024-02-06 at 8 41 30 PM" src="https://github.com/privacy-tech-lab/gpc-web-crawler/assets/40359590/3395dd3b-7443-4fcd-b57d-62b64c5c1e38">

7. all screenshots are cleared from the error-logging folder (error-logging.json will be overwritten); this isn't necessary, just convenient to know which screenshots are from the current crawl

