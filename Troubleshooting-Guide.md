This section discusses common issues than might occur while running a node.

### 1. Misconfiguration of a CA's Node

* **Problem**: After a change in the configuration of allowed CAs, the node suddenly stops generating new blocks or generates them at a very low rate (even though the node is online) and fails to synchronize with the rest of the network.
* **Cause**: The associated configuration in the peers is different, therefore the node gets stuck in an infinite loop trying to successfully synchronize with its peers. Note that in this case a fork is not possible.
* **Solution**: Fix the configuration of allowed CAs to match that of its peers.