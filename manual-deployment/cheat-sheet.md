For this, you don't need a working Java Spring Boot and Maven setup as you will be using the output of the already built application (jar) for creating the Docker image.

# 1. Create a Docker image from your application's jar file

Run the following command within the manual-deployment folder.
   ```bash 
   docker build -f ./assets/Dockerfile ../application/ -t if-demo:1.0.0
   ```

(Hint for anyone that is using **Minikube**, otherwise please ignore this paragraph!  
Your "normal" Docker context and your Minikube Docker context might be different. To use this image later on in your deployment, you need to build it in your Minikube Docker context, otherwise you can get a _ImagePullBackOff_ error. To switch to it, you can use this command:

   ```bash 
   eval $(minikube docker-env)
   ```

To switch back to your normal context later, use this:
   ```bash 
   eval $(minikube docker-env -u)
   ```
)

**Expected Output:**

   ```
    [+] Building 1.8s (8/8) FINISHED                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                                                           0.0s
 => => transferring dockerfile: 184B                                                                                                                                                                                           0.0s 
 => [internal] load metadata for docker.io/library/eclipse-temurin:21-jdk                                                                                                                                                      0.9s 
 => [internal] load .dockerignore                                                                                                                                                                                              0.0s
 => => transferring context: 2B                                                                                                                                                                                                0.0s 
 => [1/3] FROM docker.io/library/eclipse-temurin:21-jdk@sha256:1bd9ac00d3acc92a137cf9aca442a42e6f777736524b87cc376342ef5402e2d4                                                                                                0.0s 
 => [internal] load build context                                                                                                                                                                                              0.5s 
 => => transferring context: 20.99MB                                                                                                                                                                                           0.5s 
 => CACHED [2/3] WORKDIR /if-demo                                                                                                                                                                                              0.0s 
 => [3/3] COPY target/*.jar if-demo-1.0.1.jar                                                                                                                                                                                  0.2s
 => exporting to image                                                                                                                                                                                                         0.1s
 => => exporting layers                                                                                                                                                                                                        0.1s 
 => => writing image sha256:486043fb0f5b931705a15a8515aa2301f37b12e45bfa307fbe9b99da71fb19bf                                                                                                                                   0.0s 
 => => naming to docker.io/library/if-demo:1.0.0                                                                                                                                                                               0.0s 

View build details: docker-desktop://dashboard/build/desktop-linux/desktop-linux/8uqfwl50colponjwk32vymtnj

What's next:
    View a summary of image vulnerabilities and recommendations → docker scout quickview

   ```

![Result](./assets/images/app-image.png)

# 2. Create a Helm chart for your application

Let Helm create a new chart named if-demo for you using this CLI command:

   ```bash
   helm create if-demo
   ```

**Expected Output:**

   ```
    Creating if-demo
   ```

A complete Helm chart in its own folder (_if-demo/_) is created in the directory where you run the command (we will assume that you ran it in the manual-deployment folder). This includes:

* Chart.yaml
* values.yaml
* .helmignore
* A _templates/_ folder with templates for resources: Deployment, Service, Ingress, ...

Check out the created files!

## Customize your Helm chart

You now need to configure the image, image tag and port that should be used. Adjust the corresponding fields in the _values.yaml_ file so that the chart uses the image you created in Step 1! Good to know: The Java application listens on port 8080. We also want to be able to use this port later via localhost to access the application.

# 3. Deploy using Helm 

## Create namespace 
   ```bash
   kubectl create ns manual-deployment
   ```

**Expected Output:**

   ```
    namespace/manual-deployment created
   ```

## Deploy your application via your Helm chart

Adjust the path to the Helm chart if you did not create it in the _manual-deployment_ folder or if you are running the command from another location!

   ```bash
    helm install if-demo ../manual-deployment/if-demo -n manual-deployment
   ```

**Expected Output:**

   ```
    NAME: if-demo
    LAST DEPLOYED: Sun Aug 10 11:48:39 2025
    NAMESPACE: manual-deployment
    STATUS: deployed
    REVISION: 1
    NOTES:
    1. Get the application URL by running these commands:
    export POD_NAME=$(kubectl get pods --namespace default -l "app.kubernetes.io/name=if-demo,app.kubernetes.io/instance=if-demo" -o jsonpath="{.items[0].metadata.name}")
    export CONTAINER_PORT=$(kubectl get pod --namespace default $POD_NAME -o jsonpath="{.spec.containers[0].ports[0].containerPort}")
    echo "Visit http://127.0.0.1:8080 to use your application"
    kubectl --namespace default port-forward $POD_NAME 8080:$CONTAINER_PORT
   ```

# 4. Access your application

The application is only available within the Kubernetes cluster. To access it, you have several options:

**Option 1: Port-forwarding**  

You can port-forward a pod locally so a call to the chosen port on localhost is routed to the service and thus the pod in the cluster.

   ```
   kubectl port-forward svc/<SERVICE_NAME> <LOCAL_PORT>:<TARGET_PORT> -n <NAMESPACE>
   ```

   ```bash
    kubectl port-forward svc/if-demo 8080:8080 -n manual-deployment
   ```

**Option 2: Enable Ingress**  

(Advanced and not described in detail here)

## Open the app

Open http://localhost:8080 in your browser.

**Expected Output:**

You should now see the Hello greeting of the Java application.

![Result](./assets/images/running-app.png)

# 5. Clean up

Let Helm delete the created resources again:

   ```bash
   helm uninstall if-demo -n manual-deployment
   ```

**Expected Output:**

   ```
    release "if-demo" uninstalled
   ```
