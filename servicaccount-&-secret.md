## Creating a Secret with a Docker Config
```
# kubectl create secret docker-registry <name> --docker-server=DOCKER_REGISTRY_SERVER \
--docker-username=DOCKER_USER --docker-password=DOCKER_PASSWORD --docker-email=DOCKER_EMAIL
```

## Referring to an imagePullSecrets on a Pod
```
cat <<EOF > pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: foo
  namespace: awesomeapps
spec:
  containers:
    - name: foo
      image: janedoe/awesomeapp:v1
  imagePullSecrets:
    - name: <name>
EOF

cat <<EOF >> ./kustomization.yaml
resources:
- pod.yaml
EOF
```

**This needs to be done for each pod that is using a private registry.** 

However, setting of this field can be automated by setting the imagePullSecrets in a serviceAccount resource. Check Add ImagePullSecrets to a Service Account for detailed instructions.

You can use this in conjunction with a per-node .docker/config.json. The credentials will be merged. This approach will work on Google Kubernetes Engine.



## Add ImagePullSecrets to a service account
