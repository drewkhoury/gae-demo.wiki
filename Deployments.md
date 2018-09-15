# Deploy

*Note: Because deployments only require the google sdk, you can use `google/cloud-sdk:alpine` (55mb) instead of building `gcp-dev` ... however if you already have `gcp-dev` that will work just fine too.*


You can create a new project, "google-app-engine" app, and do deployments in a single container:
```
MY_PROJECT=$(mktemp -u devops-demo-XXXXXX| tr '[:upper:]' '[:lower:]')
echo $MY_PROJECT

docker run --rm -ti --volumes-from gcloud-config \
-v "$PWD":/usr/src/myapp -w /usr/src/myapp \
-e CLOUDSDK_CORE_PROJECT=${MY_PROJECT} \
gcp-dev bash -c '/usr/src/myapp/deploy.sh'
```


## More info

deploy.sh will run the following commands:
```
gcloud projects create ${CLOUDSDK_CORE_PROJECT} --name="devops demo project" --labels=type=test
gcloud app create --region=australia-southeast1 --project ${CLOUDSDK_CORE_PROJECT}
gcloud app deploy --quiet
```

You can run one-off commands too:
`gcp-dev bash -c 'gcloud app deploy --quiet'`

Or just shell into the container:
`gcp-dev bash`