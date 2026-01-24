# bicycleorchestration

## Minikube
1. [Install minikube](https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download)
2. [Install `kubectl`](https://kubernetes.io/docs/tasks/tools/#kubectl)

## Tekton Pipelines
Needs to be installed on each instance of minikube, of course.

1. Configure minikube (give it some slack resource in case you don't delete pipelineruns right away):
	1. `minikube config set memory 15000`
	2. `minikube config set disk-size 50000`
2. `minikube start`
3. `minikube cluster-info` (just to check if you're up and running)

### Install Pipelines (& Dashboard):

1. Install Pipelines
```bash
kubectl apply --filename https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml
```
2. Watch `kubectl get pods --namespace tekton-pipelines --watch`
3. Install Dashboard
```bash
kubectl apply --filename https://infra.tekton.dev/tekton-releases/dashboard/latest/release-full.yaml
```
4. Watch `kubectl get pods --namespace tekton-pipelines --watch`
5. Access Dashboard: `kubectl proxy` and then visit the url from the output:
   [http://localhost:8001/api/v1/namespaces/tekton-pipelines/services/tekton-dashboard:http/proxy/](http://localhost:8001/api/v1/namespaces/tekton-pipelines/services/tekton-dashboard:http/proxy/) 

## Usage

Clone (or go to a local copy of) `bicycledata/bicycleorchestration` and create the resources: `apply` Tasks and Tipelines and `create` PipelineRun or TaskRun.
_PipelineRun or TaskRun cannot be replayed/rerun unless one uses `generateName` instead of `name` in the `metadata` section of the declaration. And if `generateName` is used, then you need to *create* a new run each time._
```bash
kubectl apply -f lidar-prepare-task.yaml
kubectl apply -f lidar-process-task.yaml
kubectl apply -f lidar-cleanup-task.yaml
kubectl apply -f lidar-pipeline.yaml
kubectl create -f lidar-pipeline-run.yaml # have to `create` it because it is a one-off process
```
Then go to the Dashboard and check among PipelineRuns. You should see it running.
