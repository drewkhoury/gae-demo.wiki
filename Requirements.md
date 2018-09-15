# Requirements

## 1) Docker
Make sure you can run docker commands on your workstation.

https://www.docker.com/products/docker-desktop

## 2) Development Container (For a local env)
Build the development container (based on google/cloud-sdk):

`cd gcp-dev && docker build -t gcp-dev . && ../`

## 3) Authenticate to Google (For Deployments)
Use your Google Account to authenticate to Google Cloud.

Note: You'll need "an active trial" or "valid payment method" configured before you can create cloud resources).

This command will create a container that we'll use to make API calls for AutomatedDevOps(tm):

`docker run -ti --name gcloud-config google/cloud-sdk gcloud auth login`