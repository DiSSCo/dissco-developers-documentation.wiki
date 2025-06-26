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