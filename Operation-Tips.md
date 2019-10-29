[Get pods shell](#Get-pods-shell)<br>
[Expose Pod Information to Containers Through Environment Variables](#Expose-Pod-Information-to-Containers-Through-Environment-Variables)<br>
[Edit config for running services](#Edit-config-for-running-services)<br>
[Export running config to yaml file](#Export-running-config-to-yaml-file)<br>
[Scale service nodes](#Scale-service-nodes)<br>
[Delete pods stuck in Terminating](#Delete-pods-stuck-in-Terminating)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>
[](#)<br>



## Get pods shell

```
kubectl exec -it <container_name> -- /bin/sh
```
### Opening a shell when a Pod has more than one Container
```
kubectl exec -it my-pod --container main-app -- /bin/bash
```
## Expose Pod Information to Containers Through Environment Variables
### sample yaml 1 - Use Pod fields as values for environment variables
```
apiVersion: v1
kind: Pod
metadata:
  name: dapi-envars-fieldref
spec:
  containers:
    - name: test-container
      image: k8s.gcr.io/busybox
      command: [ "sh", "-c"]
      args:
      - while true; do
          echo -en '\n';
          printenv MY_NODE_NAME MY_POD_NAME MY_POD_NAMESPACE;
          printenv MY_POD_IP MY_POD_SERVICE_ACCOUNT;
          sleep 10;
        done;
      env:
        - name: MY_NODE_NAME
          valueFrom:
            fieldRef:
              fieldPath: spec.nodeName
        - name: MY_POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: MY_POD_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        - name: MY_POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
        - name: MY_POD_SERVICE_ACCOUNT
          valueFrom:
            fieldRef:
              fieldPath: spec.serviceAccountName
  restartPolicy: Never
```

### sample yaml 2 -- Use Container fields as values for environment variables


```
apiVersion: v1
kind: Pod
metadata:
  name: dapi-envars-resourcefieldref
spec:
  containers:
    - name: test-container
      image: k8s.gcr.io/busybox:1.24
      command: [ "sh", "-c"]
      args:
      - while true; do
          echo -en '\n';
          printenv MY_CPU_REQUEST MY_CPU_LIMIT;
          printenv MY_MEM_REQUEST MY_MEM_LIMIT;
          sleep 10;
        done;
      resources:
        requests:
          memory: "32Mi"
          cpu: "125m"
        limits:
          memory: "64Mi"
          cpu: "250m"
      env:
        - name: MY_CPU_REQUEST
          valueFrom:
            resourceFieldRef:
              containerName: test-container
              resource: requests.cpu
        - name: MY_CPU_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: test-container
              resource: limits.cpu
        - name: MY_MEM_REQUEST
          valueFrom:
            resourceFieldRef:
              containerName: test-container
              resource: requests.memory
        - name: MY_MEM_LIMIT
          valueFrom:
            resourceFieldRef:
              containerName: test-container
              resource: limits.memory
  restartPolicy: Never
```

## Edit config for running services
```
$ kubectl -n kube-system edit service kubernetes-dashboard
```

## Export running config to yaml file
```
kubectl get serviceaccounts default -o yaml > ./sa.yaml
```
## Scale service nodes
``` kubectl scale deployment/selenium-node-chrome --replicas=100```

##

## Delete pods stuck in Terminating
### single pod
```
 kubectl delete pods/$x --grace-period=0 --force
```
### multiple pods in similar name
[Force Delete StatefulSet Pods](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/)
```
dirs=`kubectl get pods -n <namespace> -o name`;
for x in $dirs; do
  if [[ $x =~ "node-chrome" ]]; then
     kubectl delete pods/$x --grace-period=0 --force
  fi
done
```