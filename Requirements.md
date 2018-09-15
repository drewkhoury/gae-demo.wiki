# Requirements

## 1) Docker
Make sure you can run docker commands on your workstation.

https://www.docker.com/products/docker-desktop

## 2) Development Container (For a local env)

Note: You should get this container automatically by following the docker-compose instructions, however feel free to pull manually ahead of time, or build your own version of this container.

`docker pull drewkhoury/gcp-dev:latest`

or... build the development container yourself (based on google/cloud-sdk):

```
git clone https://github.com/drewkhoury/gcp-dev
cd gcp-dev && docker build -t gcp-dev .
```

## 3) Authenticate to Google (For Deployments)
Use your Google Account to authenticate to Google Cloud.

Note: You'll need "an active trial" or "valid payment method" configured before you can create cloud resources).

This command will create a container that we'll use to make API calls to Google Cloud:

```
docker volume create gcloud-config-volume
docker run -ti --name gcloud-config-container -v gcloud-config-volume:/root/.config google/cloud-sdk gcloud auth login
```