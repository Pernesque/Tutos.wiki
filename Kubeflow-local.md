Consécutivement:
Docker : version any
- [ ] [Docker install](https://docs.docker.com/engine/install/ubuntu/)
- [ ] `sudo usermod -aG docker victor`
- [ ] `su - victor`
- [ ] vérifier que "victor" a bien été ajouté au groupe docker : `groups`

Kubernetes : minikube version 1.29.00 version 1.21.14
- [ ] [Minikube install](https://minikube.sigs.k8s.io/docs/start/)
- [ ] `sudo usermod -aG docker $USER && newgrp docker`
- [ ] `minikube start --driver=docker --kubernetes-version=v1.21.14`

En cas de pépin:
   1.  Recréez le cluster avec Kubernetes 1.21.14, en exécutant :
    `minikube delete`
    `minikube start --kubernetes-version=v1.21.14`   
   2.  Créez un deuxième cluster avec Kubernetes 1.21.14, en exécutant :    
    `minikube start -p minikube2 --kubernetes-version=v1.21.14   `
   3.  Utiliser le cluster existant à la version Kubernetes 1.26.1, en exécutant :    
    `minikube start --memory=8192 --cpus=4 --disk-size=40g --driver=docker --kubernetes-version=v1.26.1`

- [ ] verifier le fonctionnement de kubectl:
`minikube kubectl cluster-info`
en cas de pépin pour enlever minikube : 
- [ ] `minikube delete --all`
- [ ] `minikube start --memory=8192 --cpus=4 --disk-size=40g --driver=docker --kubernetes-version=v1.21.14`


Kubeflow :
- [ ] `PLATFORM=$(uname)`
- [ ] `export PLATFORM`
- [ ] `mkdir -p ~/Kubeflow/bin`
- [ ] `export KUBEFLOW_TAG=1.2.0`
- [ ] `KUBEFLOW_BASE="https://api.github.com/repos/kubeflow/kfctl/releases"`
- [ ] `KFCTL_URL=$(curl -s ${KUBEFLOW_BASE} | grep http | grep "${KUBEFLOW_TAG}" | grep -i "${PLATFORM}" | cut -d : -f 2,3 | tr -d '\" ' )`
- [ ] `wget "${KFCTL_URL}"`
- [ ] `KFCTL_FILE=${KFCTL_URL##*/}`
- [ ] `tar -xvf "${KFCTL_FILE}"`
- [ ] `mv ./kfctl ~/Kubeflow/bin`
- [ ] `rm "${KFCTL_FILE}"`
- [ ] `export PATH=$PATH:~/Kubeflow/bin`
- [ ] `kfctl version`

Create Kubeflow project :
- [ ] `MANIFEST_BRANCH=${MANIFEST_BRANCH:-v1.2-branch}`
- [ ] `export MANIFEST_BRANCH`
- [ ] `MANIFEST_VERSION=${MANIFEST_VERSION:-v1.2.0}`
- [ ] `export MANIFEST_VERSION`
- [ ] `KF_PROJECT_NAME=${KF_PROJECT_NAME:-hello-kf-${PLATFORM}}`
- [ ] `export KF_PROJECT_NAME`
- [ ] `mkdir "${KF_PROJECT_NAME}"`
si la commande ne fonctionne pas : `rm -r hello-kf-Linux` puis `mkdir "${KF_PROJECT_NAME}"`
- [ ] `pushd "${KF_PROJECT_NAME}"`
- [ ] `manifest_root=https://raw.githubusercontent.com/kubeflow/manifests`
- [ ] `FILE_NAME=kfctl_k8s_istio.${MANIFEST_VERSION}.yaml`
- [ ] `KFDEF=${manifest_root}/${MANIFEST_BRANCH}/kfdef/${FILE_NAME}`
- [ ] `kfctl apply -f $KFDEF -V`
- [ ] `echo $?` Doit renvoyer `0`
- [ ] `minikube kubectl -- get pods -A` `check les pods`

Accessing The Kubeflow UI
- [ ] `minikube kubectl -- port-forward svc/istio-ingressgateway -n istio-system 7777:80`
- [ ] dans le navigateur chercher l'adresse `http://localhost:7777/?ns=vpernet-ns-local`en remplacant `vpernet-ns-local` par le namespace choisi à l'étape suivante

Kubernetes Dashboard
- [ ] `minikube kubectl -- apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml`
- [ ] `minikube kubectl proxy`
- [ ] ouvrir dans le navigateur : `http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/`

Access to Kubernetes Dashboard:
- [ ] `minikube kubectl -- -n kubernetes-dashboard get secret`
- [ ] `minikube kubectl -- -n kubernetes-dashboard describe secrets kubernetes-dashboard-token-********`

[![image](uploads/eb4d003bae3171d1727565f0e2c88f79/image.png)](https://gitlab.heverett.com/peatwhee/developpement/-/wikis/uploads/eb4d003bae3171d1727565f0e2c88f79/image.png)
