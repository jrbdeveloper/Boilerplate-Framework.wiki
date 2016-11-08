The following describes the workflow that a developer would exercise in working with not only the application framework but also in ensuring that they have the latest code and are committing code changes when it makes most sense. It is assumed that as a developer you understand how to create working folder on your developer machine so that you can pull the code from TFS and open it in Visual Studio to make changes, build and deploy the code locally.
The code is structured just as the application architecture describes earlier in this document with the following outline.
* Core
* Data
* Domain
* Infrastructure
* Services
* Tests
* UI

Beyond that, TFS has the following repositories which have a merge dependency between them. The merge relationship is such that once code is committed to the Development branch, development should be merged into QA. Once the code has been committed for that merge the code for QA can then be merged into the Production branch and then committed.

* Development
* QA
* Production

If there are going to be multi developers working on this application then once one commits code to the development branch the other developer(s) should get the latest before developing any further. This will ensure that everyone on the team has the latest working code and there reduced surprises later.