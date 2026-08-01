# Prerequisites

Make sure you have the following installed:

* IntelliJ IDEA (Community or Ultimate)
* Java JDK 21
* Apache Maven (optional, IntelliJ has built-in support)

# 1. Create a demo application 

You can either use IntelliJ or use the terminal directly.

## Option 1: Using IntelliJ

### Open the Project in IntelliJ

Launch IntelliJ IDEA.
Go to _File > Open_ and select the root folder of your Spring Boot project (where the pom.xml is located, in this case the folder _application/_).

### Configure JDK 21

Go to _File > Project Structure > Project_.
Set Project SDK to JDK 21.
If JDK 21 is not listed, click _Add SDK > JDK_ and select the path to your JDK 21 installation.
Set Project language level to 21.

### Verify Maven configuration

IntelliJ usually detects Maven automatically via pom.xml. To do so you have to open the application folder directly (see step above).
You can check under _File > Settings > Build, Execution, Deployment > Build Tools > Maven_:
Use Bundled Maven or specify your own Maven installation.
Ensure the JDK for Maven is set to Java 21.

### Build and run the application

For the actual application we want to build, you can either use the [spring initializr](https://start.spring.io/) or the [application provided in this repository](../application).

Click _Build > Build Project_.

Right-click the main class [DemoApplication.java](../application/src/main/java/com/informatica_feminale/demo/DemoApplication.java) and choose Run 'Application'.

## Option 2: Terminal commands

### Build and run the application

In the terminal (inside project root aka the _application/_ folder): 

   ```bash
   mvn clean install
   ```

   ```bash
   mvn spring-boot:run
   ```

## Access the running application

Open http://localhost:8080.

You should see a _Hello World_ greeting.

# 2. Create a Docker image from your application 

There are several ways to create a Docker image. We are using the jib maven plugin (see also [pom.xml](../application/pom.xml))

Run the following command within the application folder.
   ```bash
   mvn jib:dockerBuild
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
    ...
    [INFO] Built image to Docker daemon as if-demo:1.0.0
    [INFO] Executing tasks:
    [INFO] [==============================] 100,0% complete
    [INFO]
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time:  9.050 s
    [INFO] Finished at: 2025-08-10T11:29:35+02:00
    [INFO] ------------------------------------------------------------------------
   ```

![Result](./assets/images/app-image.png)

# 3. Create a Helm chart for your application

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

# 4. Deploy using Helm 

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

# 5. Access your application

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

# 6. Clean up

Let Helm delete the created resources again:

   ```bash
   helm uninstall if-demo -n manual-deployment
   ```

**Expected Output:**

   ```
    release "if-demo" uninstalled
   ```
