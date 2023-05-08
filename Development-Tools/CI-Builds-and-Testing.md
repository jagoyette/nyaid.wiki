## Continuous Integration Testing

### Builds
When code is pushed to the Azure DevOps repository, a Pipeline will begin the process of compiling the new code using virtual machines hosted by Azure. The Pipeline will compile the code, run unit tests and the build artifacts will be archived on Azure DevOps. The pipeline code for this process is stored in the root of the repository in a file called azure-pipelines.yaml.

### Notifications
By default, Azure DevOps will send a notification at the end of a build to the person who triggered the build (i.e., the developer who committed the changes). However, you can add a subscription to be notified when any build completes if you like. To subscribe to this notification, navigate to your User Settings (upper right corner of DevOps site) and select Notifications. From that screen, you should be able to add a new subscription.

### Pipeline Artifacts
Navigate to the Pipelines section on DevOps and choose the _nyaid-web-app_ Pipeline to view recent builds. A successful build should have published artifacts. Look in the summary section under the _Related Items_ category for a link where you can download a zip archive of the build artifacts. You can then unzip the archive and run the application directly using the executable from the archive.

### Test Plans
Test plans and test cases can be found under the _Test Plans_ section of DevOps.
