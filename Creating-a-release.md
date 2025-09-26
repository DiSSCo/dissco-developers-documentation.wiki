For creating a release, we have the following steps.

# 1. Add new deployment files
Add any new deployment files to the correct environment folder (test, acceptance or production).
New deployment files could be new deployments but also new queues or routes.

# 2. Check if any configurations need to be updated
If we have made significant changes to the application there is a possibility that configuration params have changed.
These need to be updated manually.
Any breaking changes should have been added to the release document on this wiki.
However, check with the team members if they made any configuration changes to an application.

# 3. Add database changes
If we have made database changes, we need to add these to the flyway configuration.
In the this [folder](https://github.com/DiSSCo/dissco-core-deployment/tree/main/acceptance/flyway) you can find the files needed to make the change.
As these are based on a ArgoCD prehook they will be enforced before any deployment is being made.

# 4. Run Release script
In the database repository is a release script.
This script will go over all application and update the tag to the latest version.
It will also compose release notes based on the titles of the PR's.
Once all tags are updated and the release notes have been created we can commit the changes.

# 5. Check ArgoCD
We can now check ArgoCD to see if the release has been successful.
All objects should be synced and the sync should be successful.
You can also check if the pods on the cluster have been refreshed and are all up and running.

# 6. Smoke test DiSSCover
Run a short smoke test over DiSSCo to check everything is up and in the air.
