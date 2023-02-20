## • Allowlist your IP address in Google Cloud MySQL instance
1. Copy your IP address [here](https://www.whatsmyip.org/).
2. Navigate to your Google Cloud SQL instance overview tab. You should see something like this
<img width="700" alt="Screen Shot 2023-02-11 at 21 00 32" src="https://user-images.githubusercontent.com/102534933/218288931-d87c7f4f-9189-4e4a-a45f-241de610ea94.png" >
<img width="700" alt="Screenshot 2023-02-20 at 9 47 08 AM" src="https://user-images.githubusercontent.com/40359590/220137725-5f9e281f-435c-4cc9-aca3-72e9222149b6.png">


3. Click on "Edit". Scroll down to "Connections". Click on "ADD NETWORK". Paste your IP address from Step1. Click "Done".
<img width="700" alt="Screen Shot 2023-02-11 at 21 10 22" src="https://user-images.githubusercontent.com/102534933/218289272-081b010c-cbab-49d0-a375-8e0dab5b99c5.png">
<img width="700" alt="Screenshot 2023-02-20 at 9 52 04 AM" src="https://user-images.githubusercontent.com/40359590/220138849-49dedc07-6b85-415e-99b4-a39c5c8572e3.png">


4. Scroll down to bottom of the page and click on "SAVE".
5. You have allowed your IP address for SQL connection.

## • Add your user account in Google Cloud MySQL instance
1. Click on "Users" on the sidebar of your Google Cloud SQL instance overview tab. You should see something like this
<img width="700" alt="Screen Shot 2023-02-11 at 21 17 15" src="https://user-images.githubusercontent.com/102534933/218289328-7c8670e4-eeb7-4b02-bdee-de45e26b1899.png">
<img width="700" alt="Screenshot 2023-02-20 at 9 53 02 AM" src="https://user-images.githubusercontent.com/40359590/220139061-0f09c091-6839-4d7c-b3e1-a2c106a09a1d.png">


2. Click on "ADD USER ACCOUNT". Follow the instructions on the pop-up window to add your username and password.

## • Create Database
1. Click on "Databases" on the sidebar of your Google Cloud SQL instance overview tab. You should see something like this
<img width="700" alt="Screen Shot 2023-02-11 at 21 20 05" src="https://user-images.githubusercontent.com/102534933/218289441-fd158da1-b2cb-49a4-a6fc-461c8d3ba966.png">
<img width="700" alt="Screenshot 2023-02-20 at 9 54 33 AM" src="https://user-images.githubusercontent.com/40359590/220139345-998f59ce-451c-4ce3-b7ed-87c9532c3e50.png">


2. Click on "CREATE DATABASE". Follow the instructions on the pop-up window to add your database name and create the database.

## • How to perform MySQL operations
1. You can download [MySQLWorkbench](https://www.mysql.com/products/workbench/) and add connection to our Google Cloud MySQL database. Then you will have a nice GUI for performing operations.
2. You can click on "Activate Cloud Shell" at the top right corner of your Google Cloud SQL instance overview tab. You will have a cloud terminal that you can perform SQL operations. Detailed instructions can be found [here](https://cloud.google.com/sql/docs/mysql/connect-instance-cloud-shell).

