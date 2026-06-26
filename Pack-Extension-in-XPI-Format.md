Our Crawler is developed using Selenium. We use a Selenium built-in function `driver.installAddon(PATH_TO_EXTENSION)` to install our analysis extension on the automated browser. This function only takes an Firefox add-on in [xpi format](https://www.lifewire.com/xpi-file-2622582). Every time you make edits to the crawler code, you must repackage the extension into XPI format. To pack the extension into XPI format, follow the below instructions precisely:

0. Node.js v22 or higher and npm must be installed.

1. Navigate to the `gpc-web-crawler/gpc-analysis-extension` directory. Install dependencies:

   ```
   npm install
   ```

2. Build the project by running:

   ```
   npm run build
   ```

3. Copy the file to the crawler directory and rename it as an XPI:
   ```
   cp dist/packages/ff-optmeowt-2.0.1.zip ../selenium-optmeowt-crawler/ff-optmeowt-2.0.1.xpi
   ```

4. To test if your extension is packed successfully, you can open a Firefox Nightly browser and directly drag `ff-optmeowt-2.0.1.xpi` file into your browser window. If a pop-up window appears and asks if you want to install the add-on, you have successfully converted your extension into xpi format. If the pop-up window tells you the extension appears to be corrupt, make sure you have done all the above steps correctly. Check if you performed each step under the correct directory. If the pop-up window tells you the extension is unsigned, check Step 5.

5. The extension you just packed into xpi format can only work in a Firefox Nightly browser. Open a Firefox Nightly browser and navigate to `about:config`. Search `xpinstall.signatures.required` and set it to `false`. Try to install your xpi extension again.

