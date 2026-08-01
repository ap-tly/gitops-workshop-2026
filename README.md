# 05 - GitOps

Prerequisites:
- A GitHub account and a repository of your own you can push into
- The if-demo:1.0.0 image that we created in the last exercise needs to be available locally still

Your tasks:
- Deploy ArgoCD
- Explore ArgoCD
- Deploy your Helm chart automatically via ArgoCD by linking your own repository
- Identify and map features that were introduced theoretically
- Change something in the Java application and build a new .jar file (or directly use the already provided new .jar file under _/application/target/_), build a new Docker image with a new tag, change your Helm chart accordingly and push the change. Watch ArgoCD sync the change in your cluster!

(You can take a look at the commands in [cheat-sheet-advanced-java-and-mvn](gitops/cheat-sheet-advanced-java-and-mvn.md) or [cheat-sheet](gitops/cheat-sheet.md) to build a new Docker image)

##  Usage Notice

This repository contains proprietary workshop materials developed for the Informatica Feminale DevOps Workshop 2026.

These materials are intended solely for educational use by registered participants of the workshop.
Any reuse, redistribution, modification or commercial use outside the scope of the workshop is strictly prohibited.

Please check the [license information](LICENSE.md) for more details.
