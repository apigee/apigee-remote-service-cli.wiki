### Prerequisites
- Apigee App granted access to API Product with `httpbin.org` remote service target
- Apigee Analytics Service Account json file
- gcloud on PATH with hybrid project authenticated
- kubectl on PATH
- docker on PATH and running

### Set environment
```
VERSION=1.3.0-rc.1
OS=macos # or 'linux'
ORG=myorg
ENV=test
RUNTIME=https://myruntime
SERVICE_ACCOUNT=/myserviceaccount.json
API_KEY=myapikey
ARSC=$(pwd)
```

### Download and provision
```
wget "https://github.com/apigee/apigee-remote-service-cli/releases/download/v${VERSION}/apigee-remote-service-cli_${VERSION}_macOS_64-bit.tar.gz"

tar xfz apigee-remote-service-cli_${VERSION}_${OS}_64-bit.tar.gz

${ARSC}/apigee-remote-service-cli provision --organization ${ORG} --environment ${ENV} --runtime ${RUNTIME} --token $(gcloud auth print-access-token) --analytics-sa ${SERVICE_ACCOUNT} --force-proxy-install > ${ARSC}/config.yaml

kubectl apply -f ${ARSC}/config.yaml  # note: may take a minute for Hybrid to read secret
```

### Create sample and run on docker
```
${ARSC}/apigee-remote-service-cli samples create --config ${ARSC}/config.yaml --template native --out ${ARSC}/samples --adapter-host envoy-adapter

docker network create apigee

docker run --rm -d -p 5000:5000 -p 5001:5001 --net apigee --name envoy-adapter -v ${ARSC}/config.yaml:/config.yaml:Z google/apigee-envoy-adapter:v1.3.0-rc.1 -l debug

docker run --rm -d -p 8080:8080 --net apigee --name httpbin-proxy -v ${ARSC}/samples/envoy-config.yaml:/config.yaml:Z getenvoy/envoy:stable -c config.yaml

curl localhost:8080/headers -Hhost:httpbin.org -Hx-api-key:${API_KEY}
```