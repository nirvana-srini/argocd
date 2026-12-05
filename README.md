# Create your cluster and nodes 
   ```sh
   eksctl create cluster --name cluster-name  \
   --region region-name \
   --node-type instance-type \
   --nodes-min 2 \
   --nodes-max 2 \ 
   --zones <AZ-1>,<AZ-2>
   ```

eksctl create cluster --name test \
      --region us-east-1 \
   --node-type t2.medium \

 aws eks update-kubeconfig --region <region> --name <cluster name>

 aws eks update-kubeconfig --region us-east-1 --name test


kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
