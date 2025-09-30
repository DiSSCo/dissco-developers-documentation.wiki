# Updating the rabbitMQ resources
See: 
https://www.rabbitmq.com/kubernetes/operator/install-operator]
The resources for the operator can be copied into the repo from:
https://github.com/rabbitmq/cluster-operator/releases/latest/download/cluster-operator.yml
And for the topology operator:
https://github.com/rabbitmq/messaging-topology-operator/releases/latest/download/messaging-topology-operator-with-certmanager.yaml

# Queues not syncing
## Issue:
Queues not syncing over all nodes.
Indicated by the queue memebers just being one node.
Node will not go offline because it is vital for the cluster (being the single node with the queue on it).

## Fix:
It looks like at initiation the cluster thought it was just one node.
When these queues were added the other nodes might also not be online so it was the only node.
We have to grow the members for the queue to fix this.
This can be done by going into the pod and run the following command:
`rabbitmq-queues grow {node name, for example rabbit@rabbitmq-cluster-server-2.rabbitmq-cluster-nodes.rabbitmq} all`
This will sync all queues and add this node to the queue if it is not already there.
Do this for all nodes that are not in sync.
That should fix the issue.

# Memory alert issue
## Issue:
RabbitMQ pods not starting. Often there is something in the logs saying that the memory alert has been triggered.
Most of the time the cluster still functions but is not healthy anymore.
What we have seen happening in the case of multiple nodes failure that the rabbitMQ is alive but not processing messages (consumers/producers go silent).
It is often when we have a couple of million messages on the queues.
It looks like when the pod start, it spikes in memory and triggers the memory alert.
Probably it starts with syncing and then runs into a higher memory and collapses before the sync has been completed.

## Fix:
The fix is to give the pods a bit higher memory until the cluster is healthy again and the highest load has passed (or DLQ issue is fixed).
You can set a higher memory by adding resources and setting the vm_memory_high_watermark.absolute to match the new memory.
```
spec:
  replicas: 3
  resources:
    requests:
      memory: 4Gi
    limits:
      memory: 4Gi
```
With:
```
    additionalConfig: |
      vm_memory_high_watermark.absolute = 4Gi
```
This should help the new node to have some space to start and sync.
When all nodes look healthy and happy, you can decrease the memory again by setting it back to its original parameters.
