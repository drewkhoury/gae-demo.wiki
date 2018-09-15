# Local Environment

Spin up your own Google Cloud locally!

You should be able to use `docker-compose up local`, however after inspecting the compose file, you may want to make modifications, or run `docker` commands yourself.

Here's an example:

```
docker run \
-it --rm \
-p 8000:8000 \
-p 8080:8080 \
-v "$PWD":/usr/src/myapp \
-w /usr/src/myapp \
gcp-dev bash -c 'dev_appserver.py --host 0.0.0.0 --admin_host 0.0.0.0 --port=8080 app.yaml --enable_sendmail --enable_console'
```

Web Server = http://localhost:8080/

Admin Console = http://localhost:8000/
