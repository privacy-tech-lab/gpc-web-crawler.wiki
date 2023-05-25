Currently, we are using a local crawler, but in case we return to using a cloud crawler, here are instructions on how to deploy a Selenium Docker image to Cloud Run.

## • How to deploy a Selenium Docker image to Cloud Run:

1. Install Docker desktop on your computer. 

2. In a terminal, log in to your Google Cloud account by running the following command: gcloud auth login

3. Find the project id of your project by running the following command in the terminal: gcloud projects list

4. Then, with docker running, pull the selenium image from Docker Hub by running: docker pull selenium/standalone-firefox:dev

5. Tag your pulled docker image using the command: docker tag selenium/standalone-firefox:dev [us.gcr.io](http://us.gcr.io/)/<PROJECT_ID>/selenium/standalone-firefox:dev
We tagged the image with the hostname [us.gcr.io](http://us.gcr.io/), but you can use a different hostname if you are in a different location. More information can be found at https://cloud.google.com/container-registry/docs/pushing-and-pulling

6. Push the image to the container registry using the following command: docker push [us.gcr.io](http://us.gcr.io/)/<PROJECT_ID>/selenium/standalone-firefox:dev

7. After the image has been pushed to the container registry, you can deploy it using the following command: gcloud run deploy --image [us.gcr.io](http://us.gcr.io/)/<PROJECT_ID>/selenium/standalone-firefox:dev --port 4444 --memory 2G

The terminal output of the deployment will give you the link to the deployed image. If you load the link in a browser, you will be taken to the Selenium Grid UI, where you can see data about active sessions. To use the deployed image when crawling, edit docker-crawler.js so that when creating the driver variable, you use your deployed link: .usingServer( <your deployed link> )
