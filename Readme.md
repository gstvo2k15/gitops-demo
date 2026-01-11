ArgoCD installation
------------------

```bash
kubectl create ns argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

watch kubectl get pods -n argocd

kubectl edit svc argocd-server -n argocd

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

kubectl edit svc argocd-server -n argocd
```


Jenkins Execute shell
---------------------

```bash
git clone https://github.com/gstvo2k15/gitops-demo.git devopsconfig

cd devopsconfig/helm

ls -lrt

echo $BUILD_NUMBER

sed -i "s/{tagversion}/$BUILD_NUMBER/g" gittemplate.yaml

cp -f gittemplate.yaml ../gitops.yaml
```


```bash
cd ${WORKSPACE}/devopsconfig

git config user.email "gstvo2k15@gmail.com"

git config user.name "gstvo2k15"

git add .

git commit -m "Modified the template file and pushed to gitops-demo.git"

git push https://<token>@github.com/gstvo2k15/gitops-demo.git
```