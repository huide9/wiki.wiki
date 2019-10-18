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

## Add ImagePullSecrets to a service account
