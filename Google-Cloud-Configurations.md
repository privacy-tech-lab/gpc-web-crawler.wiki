## • Setup gcloud CLI
1. Install the gcloud CLI [here](https://cloud.google.com/sdk/docs/install)
2. Open a terminal locally and run
```
gcloud auth login
```
This will prompt you to log in your google account via browser. To access the lab google account, ask lab members for help. 

3. To check the list of `Credentialed Accounts`, run
```
gcloud auth list
```

4. To set the active account (in case you have multiple accounts), run
```
gcloud config set account `ACCOUNT`
```

5. To configure your `gcloud` for the first time, open a terminal locally and run
```
gcloud init
```
6. Follow the instructions on your terminal. Reference [here](https://cloud.google.com/sdk/docs/initializing) for additional help. By the end of the process, you should have something like
<img width="500" src="https://user-images.githubusercontent.com/102534933/218316636-0cbba046-8bf5-4fc8-bcc4-017055a46aa9.png">