Kubernetes upgrades can be done through Terraform.
The number can be added, for example cluster_version 1.29 -> 1. 30.

## EBS contrller + addon
### EBS role + policy
However, we have hit an issue with the EBS controllers.
For some reason, it destroys the EBS controller role and policy and recreate it later.
However, as at the moment the cluster updates the role/policy are missing, the update will fail.
To circumvent this issue, we can manually create the role and policy.
We can use the role/policy for another environment as blueprint.
So first trigger terraform with an apply and yes.
Then for test, it will remove the [dissco-k8s-test-ebs-csi-controller-sa-irsa](https://us-east-1.console.aws.amazon.com/iam/home?region=eu-west-2#/roles/details/dissco-k8s-test-ebs-csi-controller-sa-irsa) and [dissco-k8s-test-aws-ebs-csi-driver-irsa](https://us-east-1.console.aws.amazon.com/iam/home?region=eu-west-2#/policies/details/arn%3Aaws%3Aiam%3A%3A824841205322%3Apolicy%2Fdissco-k8s-test-aws-ebs-csi-driver-irsa).
We will then recreate the policy and role based on for example the once for Acceptance.
The policy can be taken over precisely the same, only change the name to the test name.
For the role we need to change the oidc-provider, can be taken over from another test role.
Once these are created, the upgrade of Kubernetes will succeed, but Terraform will fail as it tries to recreate the roles.
When Terraform as had a full run and Kubernetes has been upgraded, you can remove the manually created role and policy and trigger Terraform again.
Terraform will now create the EBS controller role and policy, and you are done.
### EBS addon
During the last update, the EBS add-on had an issue. What resolved the issue was to remove the EBS daemon sets (both ebs-csi-node and ebs-csi-node-windows). Then rerun terraform which will add the latest version of the EBS daemon sets again.

## Smoke Test
### Nodes
For smoke test make sure the nodes are all healthy and back up:
`kubectl get node`
### Pods
Then check all pods:
`kubectl get pod -A`
Check if all usual subjects are running. If there are failed data-export-jobs those are not an issue. But if rabbitMQ or elastic or any pod in the kube-system namespace has issues getting back up this is an issue. Just to make sure the metric server is working you can run `kubectl top pod -A` to see all usage of the applications.
### Karpenter
Check if Karpenter is happy. You will need to check both pods as only one is the leader.
Check for any error messages with 
`kubectl logs -n karpenter {pod-name} | grep 'ERROR'`
### EBS Controller
We do the same for the ebs controller, we need to check both.
`kubectl logs -n kube-system {pod-name}`
If the logs are quiet, everything is good, if you see some error messages or issues with the authentication it indicates and issue with the EBS addon.

Just for safety purposes you can check the DiSSCover website and orchestration website and check the logs of the applications. However, as all application are running this should be ok as we didn't make any application level changes. In addition to checking DiSSCover we can schedule a data-export and/or a translator job to check that functionality.

Congrats with the upgrade!