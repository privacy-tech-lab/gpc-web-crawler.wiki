This page provides guidance for running and saving data from a crawl of our complete 11,708-site dataset. Performing a full crawl involves three main stages:

- Crawling `crawl-set-pt1.csv` through `crawl-set-pt8.csv` (our crawl set divided into 8 batches)
- Creating and crawling `redo-sites.csv` (which you'll generate based on the initial crawl results)
- Parsing the crawled data and saving it to Google Drive

Below, we outline the steps involved in each stage.

## Crawling the First 8 Batches

1. Before starting the crawl, ensure you've set up Docker and cloned the crawler repository.
   - If you haven't already, follow steps 1–4 in the [README](https://github.com/privacy-tech-lab/gpc-web-crawler?tab=readme-ov-file#4-development) to install and initialize Docker and set up the `gpc-web-crawler` repository:

      - Install Docker Desktop.
      - Authenticate Docker.
      - Clone the repository.
2. In your Terminal, navigate to the `gpc-web-crawler` directory.

3. Remove previous crawl outputs if present:
      ```bash
      rm -rf crawl_results
      ```

4. Run the following command to verify that the Docker compose stack (`gpc-web-crawler`) isn't already running:
   ```bash
   make check-if-up
   ```
   - If the command prints `true` (the stack is running), run `make stop` to shut down the compose stack.
   - If it prints `false` (the stack is not running), proceed to the next step.

5. For each batch number `n` (where `n` is from 1 to 8), repeat these steps:
   1. Run:
      ```bash
      make start-debug
      ```
   2. When prompted for a number between 1 and 8, enter your chosen batch number (`n`).
   3. Once the crawl is complete, shut down the compose stack:
      ```bash
      make stop
      ```
6. With all 8 baches completed, generate the merged `well-known-data.csv` file by running the following command:
```bash
./merge_well_known_data.sh
```
7. Rename `crawl_results` to `Crawl_Data_Mon_Year` where Mon and Year are the month and year, respectively, of the crawl.
8. Upload the renamed `crawl_results` directory to the [Web Crawler folder](https://drive.google.com/drive/folders/1r6H2zUWoo538bpEHR_j7TS0GlQCm2O-z?usp=drive_link) in Google drive.

## Identifying and Crawling Redo Sites

After completing the initial crawl of the 8 batches, the next stage involves identifying and crawling the "redo sites." Redo sites are those that failed during the initial crawl due to issues with their subdomains. These sites will be recrawled without their subdomains.

To complete this stage:

1. Open the [following Colab notebook](https://colab.research.google.com/drive/1VimzKijxJ_K-EE4POkWS3XUHSimeMRde?ouid=101816896699583089244&usp=drive_link).

2. Update the variable `path1` in the notebook to reference your most recent crawl dataset.

3. Execute the notebook to produce the following files:
   - `redo-sites.csv`: Lists sites requiring a second crawl (with subdomains removed).
   - `redo-original.csv`: Stores the original URLs (including subdomains) for reference.

4. Upload both `redo-sites.csv` and `redo-original.csv` into a folder named similarly to `Crawl_Data_Mon_Year` (corresponding to the month and year of your crawl) within the designated Google Drive directory.

5. In your Terminal, navigate to the `gpc-web-crawler` directory.

6.
   Run the following command to verify that the Docker compose stack (`gpc-web-crawler`) isn't already running:
   ```bash
   make check-if-up
   ```
   - If the command prints `true` (the stack is running), run `make stop` to shut down the compose stack.
   - If it prints `false` (the stack is not running), proceed to the next step.

7. Update the contents of `selenium-optmeowt-crawler/crawl-sets/sites.csv` with the contents of `redo-sites.csv`

8. Run a custom batch on the list of redo-sites:
   1. Run:
      ```bash
      make custom
      ```
   3. Once the crawl is complete, shut down the compose stack:
      ```bash
      make stop
      ```
9. In the newly created `crawl_results` folder, find the folder prefixed `CUSTOMCRAWL` and rename it to `redo`.
10. Upload the newly renamed folder `redo` to `Crawl_Data_Mon_Year`.

## Parsing/analyzing crawl data:

After the full crawl is done and the data is saved in the correct format, parse the data using [this colab](https://colab.research.google.com/drive/1EL8JJVcWl2BkY_ht2aDfgTWPw4MkRU34?usp=drive_link). The parsed data will appear in [this google sheet](https://docs.google.com/spreadsheets/d/1xDz4RS5tlWBmAS33xVEOk2rqtc21lSkdInRv9J02ZFs/edit?usp=sharing). Graphs for that month can be created by running [this colab](https://colab.research.google.com/drive/17lW63ZBBFwozuMQ3TmzVXQNZFwGQwmot?usp=drive_link). Graphs comparing data from multiple crawls can be created using [this colab](https://colab.research.google.com/drive/1wiSRCBXstgzePLBCZ7sEWnbxdkBA_b3T?usp=sharing). Figures are automatically saved to [this folder](https://drive.google.com/drive/folders/1xPtZGu-rXlXfv3AD6giJezaNRgXRGRs_?usp=drive_link). [This colab](https://colab.research.google.com/drive/12e87xF7nPhIRE-JR4zAcNaWR88Yutv9Q?usp=sharing) serves as a library for the other colabs. 

## How to see the crawler browser
1. Delete lines `115` and `116` in `compose.yaml`. These lines start the crawl_browser with VNC mode off, effectively mirroring a headless crawler.
2. Start the crawler.
3. In your browser, navigate to the Selenium Grid Hub located at `localhost:4444`. You should see a page that looks like this:
4. Hit sessions on the left of the screen.
5. On the single running session, hit the camera all the way on the left.
6. When prompted for a password, enter `secret`.

## [Google Drive Web_Crawler](https://drive.google.com/drive/folders/1r6H2zUWoo538bpEHR_j7TS0GlQCm2O-z) directories and files: 

- `crawl-set-pt1.csv/` -- `crawl-set-pt8.csv/`: Files of 8 batches of crawl set.
- `Crawl_Data_Month_Year_` (e.g., Crawl_Data_April_2024): Folders of the result of our past crawls.
- `Crawl_Data`: A file that compiles all the Crawl Data accumulated over the series of crawls (a compiled version of the `Crawl_Data_Month_Year_`).
- `sites_with_GPP` :  A file that collates all the sites with GPP (as of December 2023); this analysis is now reflected as statistics as a figure in `Processing_Analysis_Data`.
- `Ad_Network_Analysis`: A file that has the result of the manual analysis of up to 70 ad networks' privacy policies.
- `Web_Crawl_Domains_2023`: A file that has a collation of detailed information regarding sites in our crawl set (i.e., their ad networks, contact information, Tranco ranks).
- `Collecting_Sites_To_Crawl`: A folder with files that explain and justify our methodology and process of the collection of sites to crawl ([ReadMe](https://docs.google.com/document/d/1MpixNs2A9kxtbEDWE6sAgagknOjIt6TfRTMRAiGsh9k/edit?usp=sharing) and [Methodology](https://docs.google.com/document/d/1pflk5ledbwyBheqYFDn0pzi01uc-SMGzonUAV378Hts/edit?usp=sharing)).
- `similarweb`: A folder of our analysis that process the SimilarWeb data and determine what Tranco rank would have sufficient traffic to be subject to the CCPA.
- `GPC_Detection_Performance`: A folder of ground truth data collection on validation sets of sites for verifyiing the USPS and GPP strings via the USPAPI value, OptanonConsent cookie, and GPP string value, each before and after sending a GPC signal.
- `Processing_Analysis_Data`: A folder that has all the colabs for parsing, processing and analyzing the crawl results and the figures created from the analysis.

## General info about data analysis in the colabs:

### GPP String decoding:

The GPP String encoding/decoding process is described by the IAB [here](https://github.com/InteractiveAdvertisingBureau/Global-Privacy-Platform/blob/main/Core/Consent%20String%20Specification.md). The IAB has a [website](https://iabgpp.com/#) to decode and encode GPP strings. This is helpful for spot checking and is the quickest way to encode/decode single GPP strings. They also have a [JS library](https://www.npmjs.com/package/@iabgpp/cmpapi) to encode and decode GPP strings on websites. Because we cannot directly use this library to decode GPP strings in Python, we converted the JS library to Python and use that for decoding (Python library found [here](https://drive.google.com/drive/folders/1b542jvVWm4ny9h_12fplL_VRvBfEVxFX?usp=drive_link)). The Python library will need to be updated when the IAB adds more sections to the GPP string. More information on updating the Python library and why we use it can be found in [issue 89](https://github.com/privacy-tech-lab/gpc-web-crawler/issues/89). GPP strings are automatically decoded using the Python library in the colabs. 




