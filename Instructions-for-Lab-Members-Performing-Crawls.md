This page provides guidance for running and saving data from a crawl of our complete 11,708-site dataset. Performing a full crawl involves three main stages:

- Crawling `crawl-set-pt1.csv` through `crawl-set-pt8.csv` (our crawl set divided into 8 batches)
- Creating and crawling `redo-sites.csv` (which you'll generate based on the initial crawl results)
- Parsing the crawled data and saving it to Google Drive

Below, we outline the steps involved in each stage.

## Crawling the First 8 Batches

0. Ensure that the XPI file is up to date. Each time the crawler code is changed you must [re-package the Extension in XPI Format](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Pack-Extension-in-XPI-Format). Check commit history of this repo against the date on the XPI file to make sure the XPI was last repackaged with the most recent crawler code changes. The updated XPI file must be pushed to the GitHub along with the crawler code changes.

1. Set the [Mullvad VPN](https://mullvad.net/en) to the appropriate location you wish to crawl for:
- For CA crawls we set the location to Los Angeles, California.
- For CO crawls we set the location to Denver, Colorado.
- For NJ_NY crawls we set the location to Secaucus, New Jersey. NOTE: Mullvad's NJ VPN uses an NY IP address, see [Mullvad's New Jersey VPN](https://github.com/privacy-tech-lab/gpc-web-crawler/blob/main/README.md#74-mullvads-new-jersey-vpn) for more information.
- For CT crawls we perform the crawl from Wesleyan University's campus (if we are not on campus, we use the [Wesleyan VPN](https://wesleyanedu.service-now.com/sp?id=kb_article_view&sysparm_article=KB0011325); however, if possible, we try to not use a VPN for CT).


2. Before starting the crawl, ensure you've set up Docker and cloned the crawler repository.
   - If you haven't already, follow steps 1–4 in the [README](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#4-development) to install and initialize Docker and set up the `gpc-web-crawler` repository:

      - Install Docker Desktop.
      - Authenticate Docker.
      - Clone the repository.
3. In your Terminal, navigate to the `gpc-web-crawler` directory.

4. Remove previous crawl outputs if present:
      ```bash
      rm -rf crawl_results
      ```

5. Run the following command to verify that the Docker compose stack (`gpc-web-crawler`) isn't already running:
   ```bash
   make check-if-up
   ```
   - If the command prints `true` (the stack is running), run `make stop` to shut down the compose stack.
   - If it prints `false` (the stack is not running), proceed to the next step.

6. For each batch number `n` (where `n` is from 1 to 8), repeat these steps:

   1. If using a Mac to perform the crawl, open a new terminal window and run the command:
   ```caffeinate```
   This prevents your Mac from falling asleep during the crawl while it is running without altering its              settings. Command C to end the caffeinated session. Otherwise adjust your settings to prevent your laptop from sleeping/shutting down during the crawl. Generally we advise to not close your laptop during the crawl, if you must it is okay, but keep in mind closing your laptop pauses the crawl so we avoid doing this.
   2. Run:
      ```bash
      make start-debug
      ```
   3. When prompted for a number between 1 and 8, enter your chosen batch number (`n`).
   4. Once the crawl is complete, shut down the compose stack:
      ```bash
      make stop
      ```
   5. Inside the `crawl_results` folder, find the corresponding batch folder for the crawl you just performed. Locate `analysis.json` and `debug.json`, and affix the batch number to their name. ie, `analysis.json` should be renamed to `analysis-pt1.json`, and `debug.json` to `debug-pt1.json` for batch 1.
   6. Save the terminal output as a text file, named similarly to `Terminal Saved Output-pt1.txt`, to the batch folder, affixing the batch number as before.
   7. Open the batch folder, and ensure `well-known-data.csv` and `well-known-errors.json` are inside the folder entitled `Extra`. Sometimes, these files don't appear. If this is the case, you should redo the crawl. We also have a [dedicated well-known/gpc.json Python Script](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#82-well-knowngpcjson-python-script) to only perform a .well-known crawl. However, for data consistency, we have done a full redo crawl in the past. A possible remedy for repeated non-generation issues is restarting your computer and using a new terminal. Please also note that `well-known-errors.json` is not generated immediately after the crawler finishes gathering data and it can take up to 10 minutes to appear in the batch folder.
   8. Inside Docker, locate the `crawl_driver1` container. Copy the output and save it as an .rtf file named similarly to `logs-pt1.rtf` inside of the `Extra` folder, affixing the batch number as before.
   9. Navigate to the localhost, and export the entries table as a .csv file. Save this to the `Extra` folder, naming it similarly to `entries-pt1.csv`, affixing the batch number as before.

7. With all 8 baches completed, generate the merged `well-known-data.csv` file by running the following command, and rename its folder from `well-known` to `Extra`
```bash
./merge_well_known_data.sh
```

8. Rename `crawl_results` to `St_Crawl_Data_Mon_Year`, where St is the state name, Mon is the month the crawl took place, and Year is the year the crawl took place.
9. Upload the renamed `crawl_results` directory to the [Web Crawler folder](https://drive.google.com/drive/folders/1r6H2zUWoo538bpEHR_j7TS0GlQCm2O-z?usp=drive_link) in Google drive.

   Alternatively, you may create a `Crawl_Data_Mon_Year` folder in the Web Crawler folder and upload each batch as you complete it, instead of uploading all of them at once.

10. Upon finishing the crawl, open an issue in this repo "Back up crawl data Mon Year", where Mon is the month the crawl took place, and Year is the year the crawl took place. Assign it to @SebastianZimmeck.

## Identifying and Crawling Redo Sites

After completing the initial crawl of the 8 batches, the next stage involves identifying and crawling the "redo sites." Redo sites are those that failed during the initial crawl due to issues with their subdomains. These sites will be recrawled without their subdomains.

To complete this stage:

1. Go into your google drive and access `MyDrive`. Verify that that the [GPC folder](https://drive.google.com/drive/folders/1JGILzKsKkbYq8NgpmDy7XQYYRjqttdvr) is accessible from `MyDrive`. If it isn't, the Colab notebook will not work and you must first perform the following steps:
   - Find the [GPC folder](https://drive.google.com/drive/folders/1JGILzKsKkbYq8NgpmDy7XQYYRjqttdvr) either by clicking the hyperlink or looking inside `Shared with me`
   - Right click on the [GPC folder](https://drive.google.com/drive/folders/1JGILzKsKkbYq8NgpmDy7XQYYRjqttdvr), click on `Organize`, and then click on `Add shortcut` 
   - Navigate to `All locations`, click on `MyDrive`, and finally click `Add`.

2. Open the [following Colab notebook](https://colab.research.google.com/drive/1VimzKijxJ_K-EE4POkWS3XUHSimeMRde?ouid=101816896699583089244&usp=drive_link).

3. Update the variable `path1` in the notebook to reference your most recent crawl dataset.

4. Execute the notebook to produce the following files:
   - `redo-sites.csv`: Lists sites requiring a second crawl (with subdomains removed).
   - `redo-original.csv`: Stores the original URLs (including subdomains) for reference.

5. Upload both `redo-sites.csv` and `redo-original.csv` into a folder named similarly to `Crawl_Data_Mon_Year` (corresponding to the month and year of your crawl) within the designated Google Drive directory.

6. In your Terminal, navigate to the `gpc-web-crawler` directory.

7.
   Run the following command to verify that the Docker compose stack (`gpc-web-crawler`) isn't already running:
   ```bash
   make check-if-up
   ```
   - If the command prints `true` (the stack is running), run `make stop` to shut down the compose stack.
   - If it prints `false` (the stack is not running), proceed to the next step.

8. Update the contents of `selenium-optmeowt-crawler/crawl-sets/sites.csv` with the contents of `redo-sites.csv`

9. Run a custom batch on the list of redo-sites:
   1. Run:
      ```bash
      make custom
      ```
   3. Once the crawl is complete, shut down the compose stack:
      ```bash
      make stop
      ```

10. In the newly created `crawl_results` folder, find the folder prefixed `CUSTOMCRAWL` and rename it to `redo`.

11. As for the other batches 1-8, create the `Extra` folder, move files around, save outputs, and rename files appropriately. Instead of affixing the batch number, affix `-redo`. ie, rename `analysis.json` to `analysis-redo.json`

12. Upload the newly renamed folder `redo` to `Crawl_Data_Mon_Year`.

## Post Processing the Crawl Data:

After completing all crawl batches including the redo crawls, you may now move on to post processing the data.

1. Make sure that the [GPC folder](https://drive.google.com/drive/folders/1JGILzKsKkbYq8NgpmDy7XQYYRjqttdvr) is accessible from `MyDrive`. If it isn't, follow the instructions under Step 1 of `Identifying and Crawling Redo Sites`.

2. Begin by parsing the crawl data into the appropriate state google sheet (for example see [Crawl_Data_CA](https://docs.google.com/spreadsheets/d/1xDz4RS5tlWBmAS33xVEOk2rqtc21lSkdInRv9J02ZFs/edit?usp=sharing)) by using the [Parse_Data_For_Google_Sheet colab](https://colab.research.google.com/drive/1EL8JJVcWl2BkY_ht2aDfgTWPw4MkRU34?usp=drive_link). Edit the crawl_time, sheet_name, and data_path to define the month and state of the new crawl. Also create a new empty tab in appropriate state google sheet with the name of the monthyear of the crawl (This must match the sheet_name variable). Then run the colab and the sheet should be populated with all the crawl data.

3. Inside of the `Crawl_Data_<state>` sheet, populate the BlankCellsCount and Counts tabs, and then copy these values into the `<state>_Figures_Over_Time` tabs. 
   1. For BlankCellsCount, add an extra row, and populate it following the previous pattern. You should use the equations `=COUNTBLANK('<monthYear>'!1:11709)` for column B, `=COUNTBLANK('<monthYear>'!M1:M11710)` for column C, and `=COUNTBLANK(<monthYear>!N1:N11709)` for column D, where `<monthYear>` is the tab name for the data you're adding. Then, make sure to update the equations in the totals row such that they include this new data in their calculation.
   2. For the Counts tab, fill in a new row at the bottom, continuing the previous pattern. You'll use the following general format of equation `=COUNTIF('NonCompliantSites<monthYear>'!reasonsColumn>, "*<applicable reason>s*")`. To be clear, `'NonCompliantSites<monthYear>'` refers to a tab inside the sheet. For an example of how this equation is used, column D, corresponding to Invalid_uspapi, should read `=COUNTIF(NonCompliantSites<monthYear>!P:P, "*Invalid_uspapi*")`. Small note: after the August 2025 crawl, the Reasons_Non_Compliant column has changed from O to P, since Tranco ranks were added into the data at column O. This is why the column referenced in the equation is different for crawls pre-Jan2026.
   3. Once you have all the new data filled out, navigate to the corresponding `<state>_Figures_Over_Time` sheet, and locate the similarly named tabs in there entitled BlankCellsCount and Counts. Manually copy the new data over into these tabs.

In event that changes are made to the [Parse_Data_For_Google_Sheet colab](https://colab.research.google.com/drive/1EL8JJVcWl2BkY_ht2aDfgTWPw4MkRU34?usp=drive_link), the post processing for all previous datasets must be redone. This can be done by simply re-running the colab on each dataset **EXCEPT FOR** the February 2024 CA crawl, which cannot be processed by the colab due to its raw data being lost (see [#314](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/314) for more information). Instead, the February 2024 CA crawl can only be updated by creating specialized scripts to convert the old results to a newer version (e.g., the script made for issue #[329](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/329)).

Note: The [Processing_Analysis_Data colab](https://colab.research.google.com/drive/12e87xF7nPhIRE-JR4zAcNaWR88Yutv9Q?usp=sharing) serves as a library for the other colabs. 

## Creating a new release
After a full crawl, we also want to publish a new image to the container repository and create a new release for the crawl. To do so, see the following steps:
1. If you haven't already, create a Personal Access Token (PAT) with write:packages permission here: https://github.com/settings/tokens/new?type=classic. Make sure to save the token when you create it, you can only view it once.
2. Open a new terminal.
3. In the `gpc-web-crawler` root directory, run the following command, replacing `YOUR_PAT` with the access token from step 1 and `YOUR_GITHUB_USERNAME` with your Github username:
   ```
   echo YOUR_PAT | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
   ```
4. Follow the instructions to [Pack Extension in XPI Format](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Pack-Extension-in-XPI-Format)

5. Run the following commands:
   ```
   docker compose build
   docker compose push
   ```
   This will push the images to the Github container registry with a tag value of "latest".

6. In your browser, navigate to https://github.com/orgs/privacy-tech-lab/packages.

7. For every package, click the three buttons circled in the following image:
   ![Screenshot 2025-04-17 184758](https://github.com/user-attachments/assets/4358a283-dc6e-4e6f-8109-7a420022696f)

8. Copy the value of `sha256` and save it somewhere.
9. Write the changelog of the release normally. At the end, include the following lines:
   ```
   To pull the exact image versions used in this release:

   docker pull ghcr.io/privacy-tech-lab/crawl-driver@sha256:<SHA256 PLACEHOLDER>
   docker pull ghcr.io/privacy-tech-lab/well-known-crawl@sha256:<SHA256 PLACEHOLDER>
   docker pull ghcr.io/privacy-tech-lab/rest-api@sha256:<SHA256 PLACEHOLDER>
   docker pull ghcr.io/privacy-tech-lab/mariadb-custom@sha256:<SHA256 PLACEHOLDER>
   ```
   Make sure to replace the SHA256 placeholder with the value you found in step 7 for the specific image.

10. Publish the release.

## How to see the crawler browser
1. Delete lines `115` and `116` in `compose.yaml`. These lines start the crawl_browser with VNC mode off, effectively mirroring a headless crawler.
2. Start the crawler.
3. In your browser, navigate to the Selenium Grid Hub located at `localhost:4444`. You should see a page that looks like this:
   ![image](https://github.com/user-attachments/assets/0b75474a-3b84-4243-b1eb-1a9a115deb22)
4. Hit sessions on the left of the screen.
5. On the single running session, hit the camera all the way on the left.
6. When prompted for a password, enter `secret`.

## Accuracy Check Protocol 

**IMPORTANT NOTE**: The accuracy check compares what the crawler reports vs your manual observation (i.e., ground truth) of the **SAME DATA INSTANCE**. You manually check whether the result the crawler reports for a site is the same you see in the data. The accuracy check does **NOT** involve any existing results from our regular crawls because over time a website may change its third party integrations. There may also be non-determinism, e.g., some site elements appear in one site load but not in another. That is why we have to perform the accuracy check **FOR THE SAME SITE LOAD**. See issue [#214](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/214) for more details.

### High-level accuracy check system: 
We will be conducting accuracy check once every few months alternating between the three different locations (CO, CT, CA, NJ_NY, ...). Since we are crawling different locations using the same crawler and with the same methodology, one location chosen for an accuracy check would suffice as our general goal is to confirm whether our crawler is working as expected. To decide which state to use, check previous states used for accuracy check in [Web_Crawl_Accuracy_Overtime](https://docs.google.com/spreadsheets/d/1ZNE0hywsv-rVlcgsFpEgwta5d2Mmx5ik4DWxAvTaNFM/edit?gid=2089868373#gid=2089868373), and choose one that has not been used recently.

Additional Note: While our goal is to confirm the validity and consistency of the data acquired from both the crawler and manual check at the same time, should we find an error that could fall under any of the category [here](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#types-of-errors-that-may-be-logged), we should note down the error statement and include it in our codebase so that it will be flagged as an error appropriately in the following automated crawl.

### Random Selection Sample of Sites
We choose random sample of sites from our batches using [Google Apps Script](https://script.google.com/u/0/home/projects/1d3Y6KMDDV3pq_sTNGundnJ7OnzkJTq6CVJFpPvNR6EaUpPAXSSeZvvOz). The script focuses on relevant columns of interest (uspapi, usp cookies, OptanonConsent, gpp, usps, Well-known, gpp_version, etc...) and checks if a row has valid non-null data in at least one of these columns. For each column of interest, 5 random rows with valid data are selected and added to an output sheet titled something like `Crawl_Data_<state>_<monYear>_ReviewSites` for manual ground truth analysis. In order to generate a sample of random sites, follow the steps below:

1. Navigate to the relevant Google Sheet in the [Overall Crawl Results Folder](https://drive.google.com/drive/u/0/folders/1Li5Ixlv3V8XrVYDK91Txag56Cun6tQ4j) of the Google Drive for the desired crawl location.
2. Select the sheet tab corresponding to the month you want to evaluate.
3. Run the attached Google App Script function called `selectRandomSites` for that month's tab to generate a random sample of sites.
   - To run the App Script, navigate to Extensions/AppScript in the Tool Bar at the top of the sheet and then select run.
4. After running the script, it will output a test list of sampled sites to a tab titled `Crawl_Data_<state>_<monYear>_ReviewSites` inside the [Web Crawler Accuracy Overtime](https://docs.google.com/spreadsheets/d/1ZNE0hywsv-rVlcgsFpEgwta5d2Mmx5ik4DWxAvTaNFM/edit?gid=1030654467#gid=1030654467) spreadsheet. Use the sites in this list for the accuracy check, and colour the blank cells using the legend according to the following rules. When done, rename the tab to follow the naming scheme of the other tabs.

### Setting up VNC for accuracy check: 
1. To ensure the possibility of a manual check while the crawl is running, we need a VNC interface that would be smooth. While Selenium Grid is an accessible and friendly VNC for the viewing of the crawler, We found TigerVNC to offer a better option for manual verification involving accessing the cookie storage and putting commands on the console. 
2. Download the [self-contained binaries for TigerVNC](https://github.com/TigerVNC/tigervnc/releases) appropriate to your local device. 
3. Update the compose.yaml file in the codebase to add the port 5900:5900 for the crawl_browser and delete the line 
`environment: - SE_START_VNC=false`. These changes ensure that the VNC would be accessible and visible; it will look like this in the end: 
   <img width="988" alt="Screenshot 2025-03-21 at 6 12 37 PM" src="https://github.com/user-attachments/assets/d9d7cc40-be07-4099-820f-f43c454973ab" />

### Accuracy Check Methodology
You will need the following commands to copy within TigerVNC:
```
__uspapi('getUSPData', 1, (data) => { console.log("USP Data: ", data); });
```
```
__gpp('ping', (data, success) => { console.log(data, success); });
```
```
__gpp('getGPPData', (data, success) => { console.log(data, success); });
```
To copy the commands over easily, open a new tab in TigerVNC and visit https://privacytechlab.org/gpccode.html (it can alternatively be included as the first site on the custom crawl list). If on mac, make sure to use "control" instead of "command" when using the copy/paste shortcuts. Alternatively, the text can be highlighted and right-clicked the achieve the same effect. As a final note, you must type 'allow pasting' into the console after you paste for the first time.

Pressing the up arrow while typing into the console will cycle through previous commands. This is the recommended method of interacting with the console after the above commands have all been pasted. Additionally, adjusting the filters in the top right of the console tab to only show "Logs" addresses most situations where a website's debug messages obscure the output of the pasted commands. 

While adjusting the filters as described above is advised, please do not use the "filter output" textbox at the top of the console. While filtering for "__" will successfully filter out all irrelevant debug messages, it also occasionally hides the output of the console commands, resulting in an incorrectly-assigned NULL value. 

Given the short time for gathering data before the gpc signal + refresh, it is recommended to screen record or use a physical log to quickly capture values. In the event that not all of the data was collected in a single attempt, the missing data must be obtained by crawling the website again. The following directions should be followed for every crawl:

1. Increase Timeout in line 62 of webcrawler.js to 120000 or 180000 to allow time for manually writing the commands in the console before and after gpc signal is detected 
2. Load subset of custom sites to crawl to sites.csv. It's recommended to do the accuracy check in batches of ~5 sites given the relatively slow interface of the VNC.
3. Start the crawler following the steps outlined in the [ReadMe](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#4-development). Importantly, ensure before every crawl you run 
```bash
make stop && make clean
make custom
```
4. Open TigerVNC app on your local device and follow the steps to see the crawler browser. Please note that instead of `localhost:4444`, the VNC server inputted in TigerVNC should be `localhost:5900`. Connect with the password 'secret' if prompted.
5. Determine the value of the US Privacy String Value by (1) checking the site's cookies via the Inspect site Storage Tab and (2) calling the USPAPI from the Web Console
6. Determine the GPP String value by calling the GPP CMPAPI from the Web Console
7. Determine OneTrust’s OptanonConsent cookie value by checking the site’s cookies via the Storage Tab
8. After a few seconds, the crawler will send a gpc signal and the site will refresh. Repeat steps 4-7 and log these values under their "after gpc" variants. If any of the console commands return `undefined` or `Uncaught ReferenceError: "command" is not defined`, that is to be logged as a null value. Similarly, Cookies are given a null value if the website doesn't list them in the storage tab. Otherwise, the output should be recorded as it is presented. 
9. Determine .Well-known value by appending /.well-known/gpc.json to the URL path
10. After the crawler has completely visited the sites in sites.csv, check that the data from steps 5-8 for each website matches the data in crawl_results/analysis.json (**the comparison should be on live crawl data** – not on crawl data from when the original crawl was conducted, so you should be comparing the results that appear in the newly created analysis.json against the manual values recorded in steps 5-8)

If the manually collected values differ from what the crawler reports, we must determine whether that discrepancy arose from user error or from the crawler itself. While the methodology described above produces accurate results for most sites, there are cases where it's insufficient. In such edge cases, an ad-hoc investigation needs to be launched to determine the reason behind the discrepancy. As a starting point for future investigations, here are a list of previously encountered discrepancies and their causes: 
- [Issue #269](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/269) documents a website for which the crawler found a gpp string, but the usual gpp commands didn't reveal anything. The solution required looking at the website's local storage instead of using the gpp commands.
- [Issue #332](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/332) documents a website with a ground truth uspapi value of `1-Y-`, that the crawler incorrectly reported as `1-N-`. This was an edge case where running the crawler with VNC mode effected the crawler's output. When the crawler was ran with VNC mode disabled, it correctly logged `1-Y-`. 
- [Issue #332](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/332) documents a website whose well-known resource wasn't detected by the crawler, but completely accessible by us. The accompanying debug message within docker revealed that the crawler was getting blocked by bot detection.


## [Google Drive](https://drive.google.com/drive/folders/1r6H2zUWoo538bpEHR_j7TS0GlQCm2O-z) directories: 
For detailed information about the folders and files, please check out the Google Drive [ReadMe](https://docs.google.com/document/d/1C85ZZRmqWh08p_1WKckUBpcCQkq5ceKUTn5K52Z7huw/edit?usp=sharing)

## General info about data analysis in the colabs:

### GPP String decoding:

The GPP String encoding/decoding process is described by the IAB [here](https://github.com/InteractiveAdvertisingBureau/Global-Privacy-Platform/blob/main/Core/Consent%20String%20Specification.md). The IAB has a [website](https://iabgpp.com/#) to decode and encode GPP strings. This is helpful for spot checking and is the quickest way to encode/decode single GPP strings. They also have a [JS library](https://www.npmjs.com/package/@iabgpp/cmpapi) to encode and decode GPP strings on websites. Because we cannot directly use this library to decode GPP strings in Python, we converted the JS library to Python and use that for decoding (Python library found [here](https://drive.google.com/drive/folders/1b542jvVWm4ny9h_12fplL_VRvBfEVxFX?usp=drive_link)). The Python library will need to be updated when the IAB adds more sections to the GPP string. More information on updating the Python library and why we use it can be found in [issue 89](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/89). GPP strings are automatically decoded using the Python library in the colabs. 

## Updating the Crawler:

If you make a change to the crawler code, you must [re-package the Extension in XPI Format](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Pack-Extension-in-XPI-Format). The updated XPI file must be pushed along with the crawler code changes.




