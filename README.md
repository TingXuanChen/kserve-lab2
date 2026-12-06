# kserve-lab2
Homework for kserve basic setting and testing
following below is how I create kserve and finish all of the deployment and testing.
## 1. Kserve Deployment
### 1-1. Download kind and create cluster
kind is more eazier to create a cluster without loading whole kubernete. which is a simple way to avoid some deploy problem. 

**Download kind:**
```bash
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs
.k8s.io/dl/v0.33.0/kind-linux-amd64
```

**create cluster**
```bash
kind create cluster
```
I use `kubectl get node` to check is it build up successful.
### 1-2. Download kserve 
I use RawDeployment version first. Because it is more stable way to build up a v1/v2 testing without internet IP setting problem.
(I didn't use the version which the ppt mention. Release-0.12 will failier on kind cause it api for cert manager was too old.)

**Kserve RawDeployment Download**
```bash
curl -s "https://raw.githubusercontent.com/kserve/kserve/rele
ase-0.14/hack/quick_install.sh" | bash -s -- -r
```
So, now kserve are install inside the cluster and seperate with different namespace.
(like: kserve, istio-system, cert-manager...)
### 1-3. Deploy sklearn-iris
**create new namespace for testing**
```bash
kubectl create namespace lab2
```
**Port Forwarding**
Make sure the computer 8080 can connect to the model
```bash
 Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```
**Deploy sklearn-iris**
Deploy sklearn-iris with V1 protocal
```bash
 cat << "EOF" > sklearn-iris.yaml
apiVersion: "serving.kserve.io/v1beta1"
kind: "InferenceService"
metadata:
  name: "sklearn-iris"
spec:
  predictor:
    model:
      modelFormat:
        name: sklearn
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
EOF
```
Try to apply:
```bash
 kubectl apply -n lab2 -f sklearn-iris.yaml
```
Then, check the model status. when the Ready turn into True. It mean it working successful. 
![kserve deployment success](screenshot/kserve_Deployment_success_screenshot.png)

## 2. v1/v2 testing
### 2.1 build a Port-Forward to connect to local computer
(No need to use Istio Ingress Gateway)
```bash
pkill -f "kubectl port-forward"
kubectl port-forward -n lab2 svc/sklearn-iris-predictor 8080:80 &
```
### 2.2 create v1 testing file and send the reference request
```bash
cat << "EOF" > iris-input.json
{
  "instances": [
    [6.8, 2.8, 4.8, 1.4],
    [6.0, 3.4, 4.5, 1.6]
  ]
}
EOF

curl -s -H "Content-Type: application/json" \
  http://localhost:8080/v1/models/sklearn-iris:predict \
  -d @./iris-input.json
echo
```
![v1 testing success](screenshot/sklearn_iris_v1_testing_screenshot.png)

### 2.3 delete old service and deploy v2 model
```bash
cat << "EOF" > sklearn-iris-v2.yaml
apiVersion: "serving.kserve.io/v1beta1"
kind: "InferenceService"
metadata:
  name: "sklearn-iris"
spec:
  predictor:
    model:
      modelFormat:
        name: sklearn
      runtime: kserve-sklearnserver
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
EOF

kubectl delete isvc sklearn-iris -n lab2
kubectl apply -n lab2 -f sklearn-iris-v2.yaml
kubectl get pods -n lab2 -w
```
### 2.4 create a new Port-Forward
Cause I just rebuilt the Inference Service, connection was shotdown by the pod changing. I have to build a new Port-Forward.
``` bash
pkill -f "kubectl port-forward"
kubectl port-forward -n lab2 svc/sklearn-iris-predictor 8080:80 &
```
### 2.5 create v2 testing file and send inference request
```bash
cat << "EOF" > iris-input-v2.json
{
  "inputs": [
    {
      "name": "input-0",
      "shape": [2, 4],
      "datatype": "FP32",
      "data": [
        [6.8, 2.8, 4.8, 1.4],
        [6.0, 3.4, 4.5, 1.6]
      ]
    }
  ]
}
EOF

curl -s -H "Content-Type: application/json" \
  http://localhost:8080/v2/models/sklearn-iris/infer \
  -d @./iris-input-v2.json
echo
```
![v2 testing success](screenshot/sklearn_iris_v2_testing_screenshot.png)
## 3. Canary Deployment
### 3.1 clean up the old InferenceService, install knative Serving and Istio
**delete namespace and port-forward**
```bash
pkill -f "kubectl port-forward"
kubectl delete isvc sklearn-iris -n lab2
```
**install knative and istio**
```bash
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.15.2/serving-crds.yaml
kubectl apply -f https://github.com/knative/serving/releases/download/knative-v1.15.2/serving-core.yaml

kubectl apply -f https://github.com/knative/net-istio/releases/download/knative-v1.15.1/net-istio.yaml

kubectl patch configmap/config-domain \
  --namespace knative-serving \
  --type merge \
  --patch '{"data":{"example.com":""}}'

kubectl wait --for=condition=Ready pods --all -n knative-serving --timeout=180s
```
### 3.2 make kserve turn into serverless mode
```bash
kubectl patch configmap inferenceservice-config -n kserve --type merge \
  -p '{"data":{"deploy":"{\"defaultDeploymentMode\":\"Serverless\"}"}}'

kubectl rollout restart deployment kserve-controller-manager -n kserve
kubectl rollout status deployment kserve-controller-manager -n kserve
```
### 3.3 apply canary
```bash
kubectl apply -n lab2 -f sklearn-iris-canary.yaml
kubectl wait --for=condition=Ready isvc/sklearn-iris -n lab2 --timeout=180s
kubectl get isvc sklearn-iris -n lab2
```
### 3.4 send the request
**The total of 20 requests were send:**
```bash
SERVICE_HOSTNAME=$(kubectl get isvc sklearn-iris -n lab2 -o jsonpath='{.status.url}' | cut -d "/" -f 3)

for i in {1..20}; do
  curl -s -H "Host: ${SERVICE_HOSTNAME}" \
    -H "Content-Type: application/json" \
    http://localhost:8080/v1/models/sklearn-iris:predict \
    -d @./iris-input.json
  echo
done | sort | uniq -c

echo "v1 (00001) Pod 請求數: $(kubectl logs -n lab2 -l serving.knative.dev/revision=sklearn-iris-predictor-00001 -c kserve-container | grep -c 'predict')"
echo "v2 (00002) Pod 請求數: $(kubectl logs -n lab2 -l serving.knative.dev/revision=sklearn-iris-predictor-00002 -c kserve-container | grep -c 'predict')"
```
Final result:
<img width="803" height="723" alt="kserve_canary_success" src="https://github.com/user-attachments/assets/7f760391-c992-4e31-bd41-aaa4c338a54f" />


## 4. Autoscalling
### 4.1 install metrics-server to catch cpu use rate
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
kubectl rollout status deployment metrics-server -n kube-system
```
### 4.2 Inference Service setting 
Now, I add minReplicas:1, maxReplicas:3, scaleMetric:cpu, scaleTarget:20
```bash
cat << "EOF" > sklearn-iris-autoscale.yaml
apiVersion: "serving.kserve.io/v1beta1"
kind: "InferenceService"
metadata:
  name: "sklearn-iris"
spec:
  predictor:
    minReplicas: 1
    maxReplicas: 3
    scaleMetric: cpu
    scaleTarget: 20
    model:
      modelFormat:
        name: sklearn
      runtime: kserve-sklearnserver
      protocolVersion: v2
      storageUri: "gs://kfserving-examples/models/sklearn/1.0/model"
      resources:
        requests:
          cpu: "100m"
          memory: "256Mi"
        limits:
          cpu: "500m"
          memory: "512Mi"
EOF

kubectl apply -n lab2 -f sklearn-iris-autoscale.yaml
kubectl get hpa,pods -n lab2
```
### 4.3 Reconnect port-forward
```bash
pkill -f "kubectl port-forward"
kubectl port-forward -n lab2 svc/sklearn-iris-predictor 8080:80 &
```
I use the commend to check it is work or not
```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Content-Type: application/json" \
  http://localhost:8080/v2/models/sklearn-iris/infer \
  -d @./iris-input-v2.json
```
### 4.4 Keep send Inference request 
```bash
for i in {1..8}; do
  (while true; do
    curl -s -o /dev/null -H "Content-Type: application/json" \
      http://localhost:8080/v2/models/sklearn-iris/infer \
      -d @./iris-input-v2.json
  done) &
done
```
### 4.5 Check Replicas status
```bash
kubectl get hpa,pods -n lab2 -w
```
Now, the Replicas turn into 3
<img width="672" height="307" alt="kserve_Autoscaling_result" src="https://github.com/user-attachments/assets/2441ca88-0f90-483a-99f3-c6294aacc00c" />


