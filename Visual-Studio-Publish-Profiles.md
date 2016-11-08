## Visual Studio Publish Profiles

The following information describes how to create deployment profiles inside of Visual Studio so that you can publish the application and services to your local IIS to host and run locally. The reason for this is so that as a developer you know that when the application is deployed to a server it will operate as intended. Furthermore, so the relationship between the application and services as such that they communication properly. The profile names and deployment location can be whatever you desire.

### Application Deployments
1. Right click on the UI project
1. Select Publish…
1. With Profile selected on the left, select Custom under Select a publish target
1. Enter a name for the Profile and click Ok. Example: Application
1. With Connection selected on the left, select File System in the Publish Method drop down list
1. Set the Target Location for where the compiled files will be deployed and click next. Example: C:\Projects\Deployments\Application
1.	With Settings selected on the left, select Debug in the Configuration drop down list
1.	Expand the File Publish Options section and check the following boxes and click next:
    1. Delete all existing files prior to publish
    1. Precompile during publishing
1. With Preview selected on the left, you are now ready to publish the web application. Click Publish

### Services Deployments
1. Right click on the Services project
1. Select Publish…
1. With Profile selected on the left, select Custom under Select a publish target
1. Enter a name for the Profile and click Ok. Example: Services
1. With Connection selected on the left, select File System in the Publish Method drop down list
1. Set the Target Location for where the compiled files will be deployed and click next. Example: C:\Projects\Deployments\Services
1. With Settings selected on the left, select Debug in the Configuration drop down list
1. Expand the File Publish Options section and check the following boxes and click next:
    1. Delete all existing files prior to publish
    1. Precompile during publishing
1. With Preview selected on the left, you are now ready to publish the web application. Click Publish