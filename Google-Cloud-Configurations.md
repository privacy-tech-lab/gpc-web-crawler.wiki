## • Setup gcloud CLI
1. Install the gcloud CLI [here](https://cloud.google.com/sdk/docs/install)
2. Open a terminal locally and run
```console
gcloud auth login
```
This will prompt you to log in your google account via browser. To access the lab google account, ask lab members for help. 

3. To check the list of `Credentialed Accounts`, run
```console
gcloud auth list
```

4. To set the active account (in case you have multiple accounts), run
```console
gcloud config set account `ACCOUNT`
```

5. To configure your `gcloud` for the first time, open a terminal locally and run
```console
gcloud init
```
6. Follow the instructions on your terminal. Reference [here](https://cloud.google.com/sdk/docs/initializing) for additional help. By the end of the process, you should have something like
<img width="500" src="https://user-images.githubusercontent.com/102534933/218316636-0cbba046-8bf5-4fc8-bcc4-017055a46aa9.png">

## • Accessing lab project
1. Make sure you log into the lab google account at step 2 of [set up gcloud CLI](https://github.com/privacy-tech-lab/gpc-web-crawler/wiki/Google-Cloud-Configurations/_edit#-setup-gcloud-cli).
2. In the terminal, run
```console
gcloud projects list
```
You should see something like this

<img width="600" src="https://user-images.githubusercontent.com/102534933/218318620-e06b2b7b-547f-49d2-86fb-ad42a634128e.png">


3. If there are multiple projects, make sure you are using `gpc-crawler`. To change your project, run
```console
gcloud config set project $MY_PROJECT_ID
```

## • Service Account

To set up a service account:

Navigate to IAM & Admin in the google cloud console. Select service accounts from the side menu. Select create service account, and enter a name and id for the account. Then you can select which privileges the account has and which users have access to the account. The privileges/roles will depend on the purpose of the account. If you have already created the service account but you want to add or remove privileges, you can just click on the service account name and select “grant access” under the permissions tab. Then you can select any privileges you want to add or remove.

You can also act as the service account from the terminal. This would be useful if you could not log in as the owner of the account but still needed to perform actions (such as pushing an image to the container registry or deploying an image to cloud run). After the correct permissions are configured for your specific use, create a key for the service account. To create a key, select the service account you want and then navigate to the keys tab. Click add key, and create a json key. You can then download the key. To log in as the service account, run the command: 

```console
gcloud auth activate-service-account ACCOUNT --key-file=KEY-FILE
```
where ACCOUNT is the service account's email address and the KEY-FILE is the path to the key you created. Then, you will be able to act as the service account.