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