You should be able to use `docker-compose up new-deploy` or `docker-compose up re-deploy`, however after inspecting the compose file, you may want to make modifications, or run docker commands yourself.

*Note: Because deployments only require the google sdk, you can use `google/cloud-sdk:alpine` (55mb) instead of building `gcp-dev` ... however if you already have `gcp-dev` that will work just fine too.*

You can create a new project, "google-app-engine" app, and do deployments in a single container:
```
MY_PROJECT=$(mktemp -u devops-demo-XXXXXX| tr '[:upper:]' '[:lower:]')
echo $MY_PROJECT

docker run --rm -ti -v gcloud-config-volume:/root/.config \
-v "$PWD":/usr/src/myapp -w /usr/src/myapp \
-e CLOUDSDK_CORE_PROJECT=${MY_PROJECT} \
gcp-dev bash -c '/usr/src/myapp/deploy.sh'
```


## More info

new-deploy.sh will run the following commands:
```
CLOUDSDK_CORE_PROJECT=$(mktemp -u devops-demo-XXXXXX| tr '[:upper:]' '[:lower:]')

gcloud projects create ${CLOUDSDK_CORE_PROJECT} --name="devops demo project" --labels=type=test
gcloud app create --region=australia-southeast1 --project ${CLOUDSDK_CORE_PROJECT}

cd /usr/src/myapp && gcloud app deploy --project ${CLOUDSDK_CORE_PROJECT} --quiet
```

You can run one-off commands too:

`docker run drewkhoury/gcp-dev:latest bash -c 'gcloud app deploy --quiet'`

Or just shell into the container:

`docker run drewkhoury/gcp-dev:latest bash`