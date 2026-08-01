# 1. Deploy [ArcoCD](https://argo-cd.readthedocs.io/en/stable/)

## Create new Namespaces

   ```bash
   kubectl create ns dev
   kubectl create ns argocd
   ```

**Expected Output:**

   ```
    namespace/dev created
    namespace/argocd created
   ```

## Deploy ArcoCD

   ```bash
   helm repo add argo https://argoproj.github.io/argo-helm
   helm repo update
   ```

**Expected Output:**

(Your list of updated repositories will look different)

   ```
    Hang tight while we grab the latest from your chart repositories...
    ...Successfully got an update from the "min" chart repository
    ...Successfully got an update from the "fluxcd-community" chart repository
    ...Successfully got an update from the "ingress-nginx" chart repository
    ...Successfully got an update from the "kyverno" chart repository
    ...Successfully got an update from the "sigstore" chart repository
    ...Successfully got an update from the "grafana" chart repository
    ...Successfully got an update from the "bitnami" chart repository
    ...Successfully got an update from the "gitlab" chart repository
    ...Successfully got an update from the "argo" chart repository
    Update Complete. ⎈Happy Helming!⎈
   ```

   ```bash
   helm install argocd argo/argo-cd --namespace argocd
   ```

**Expected Output:**

   ```
    NAME: argocd
    LAST DEPLOYED: Sun Aug 10 15:17:17 2025
    NAMESPACE: argocd
    STATUS: deployed
    REVISION: 1
    TEST SUITE: None
    NOTES:
    In order to access the server UI you have the following options:

    1. kubectl port-forward service/argocd-server -n argocd 8080:443

      and then open the browser on http://localhost:8080 and accept the certificate

    2. enable ingress in the values file `server.ingress.enabled` and either
      - Add the annotation for ssl passthrough: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-1-ssl-passthrough
      - Set the `configs.params."server.insecure"` in the values file and terminate SSL at your ingress: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-2-multiple-ingress-objects-and-hosts

    After reaching the UI the first time you can login with username: admin and the random password generated during the installation. You can find the password by running:

    kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

    (You should delete the initial secret afterwards as suggested by the Getting Started Guide: https://argo-cd.readthedocs.io/en/stable/getting_started/#4-login-using-the-cli)
   ```

# 2. Access ArgoCD

We use port 8081 because we want to access another application on port 8080 later. You can alternatively use any other port (that is not in use yet on your machine).

   ```bash
   kubectl port-forward service/argocd-server -n argocd 8081:443
   ```

Open https://localhost:8081/

Get the password for login:

   ```bash
    kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | base64 --decode
   ```

The command above has sometimes not worked for everyone, if this is the case for you, then try this one instead:

   ```bash
   kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath="{.data.password}" | %{ [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
   ```

Login with the username admin and the initial password.

You should see the following:

![Result](./assets/images/argocd-ui.png)

Check out the ArgoCD UI!

# 3. Push your Helm chart into your repository

To make ArgoCD deploy the Helm chart that we created in the last exercise automatically, it needs to be accessible in your repository. You can just use the main branch or create a new one.

Put the Helm chart (if-demo) under the path _deployment/manifests/_ in your own repository. You can also put it somewhere else if you want. You can use your own Helm Chart from the last exercise or you can copy the one that is provided under _deployment/manifests/if-demo_ in this repository into yours.

Don't forget to commit and push the changes to your own repository.

# 4. Let ArgoCD manage your app

## Create an argo project and app

<mark>**IMPORTANT**
Please use your own Git Repository URL including your Helm chart!! The following is only an example!
</mark>

You can either add your app ...

### ... via ArgoCD UI ...

To create a specific project go to _Settings > Projects > + New Project_

Enter at least the project name and click _Create_.

You should be able to see your created project in the list now.

![Result](./assets/images/argocd-ui-settings-projects.png)

**Important:**
If you setup GitOps with a private repository, please follow the [official documentation](https://argo-cd.readthedocs.io/en/stable/user-guide/private-repositories/) to configure the credentials for ArgoCD.

Within applications create a new application:

![Result](./assets/images/argocd-ui-create-app1.png)
![Result](./assets/images/argocd-ui-create-app2.png)

When creating the application within the UI, you can also just copy&paste the [demo-app.yaml](../deployment/demo-app.yaml) when you click on "EDIT AS YAML". Please edit the repository URL in the file.

### ... Or run the following commands to create the project and the app:

Again, please check the files first and edit the paths to match yours. Also change the path to the files in the commands if you are running them from somewhere else than the _gitops_ folder.

   ```bash
   kubectl apply -f ../deployment/demo-project.yaml
   kubectl apply -f ../deployment/demo-app.yaml
   ```

**Expected Output:**

New project is added under _Settings -> Projects_:
![Result](./assets/images/argocd-new-project.png)

App is added:
![Result](./assets/images/argocd-ui-manage-app1.png)

App is healthy and synced:
![Result](./assets/images/argocd-ui-manage-app2.png)

Check which resources are added by ArgoCD:
![Result](./assets/images/argocd-ui-app-details.png)

## Access your application

The application is only available within the Kubernetes cluster. To access it, run the following command:

   ```bash
    kubectl port-forward svc/if-demo 8080:8080 -n dev
   ```

Open http://localhost:8080

## Change your application and let ArgoCD sync it

### Steps:
* Build a new Docker image with a new jar version (the existing .jar file that is used here already has a change included compared to the one from the last exercise, thus the new version 1.0.1)
   ```bash
    docker build -f ./assets/Dockerfile ../application/ -t if-demo:1.0.1
   ```
* Update the environment specific values.yaml (adapt image to new tag 1.0.1) and push your change to your remote repository
* Wait for ArgoCD to recognize the change or manually click on ***Refresh*** so that ArgoCD directly compares the diff between the environment and the git repository
* Watch ArgoCD moving your application to its desired target state (sync)
