Cloud Foundry needs an endpoint for users to connect to, so it will need DNS configuration for the cluster.

There are 3 subdomains, plus wildcards, needed for a CAP cluster. A second level or subdomain is needed, for example `cap-cluster.example.com`, or `cf-dev.io`. Some subdomains will be created underneath this.

* `cap-cluster.example.com`: First record for the cluster
* `*.cap-cluster.example.com`: Wildcard entry pointing to the IP address of the `router` pod's load balancer.
* `ssh.cap-cluster.example.com`: Record pointing to the IP address of the `diego-access` pod's load balancer.
* `tcp.cap-cluster.example.com`: Record pointing to the IP address of the `tcp-router` pod's load balancer.
* `uaa.cap-cluster.example.com`: Record pointing to the IP address of the `uaa` pod's load balancer.
  * `*.uaa.cap-cluster.example.com`: A wildcard entry pointing to the same load balancer.  
    **TODO** Can this be a `CNAME` of the UAA record?

The CF CLI connects to an endpoint of the cluster, in this case it would be `api.cap-cluster.example.com`.

The wildcard entry also allows applications to be created without needing DNS configuration. For example, an app could be created called `django`, and its endpoint would be `django.cap-cluster.example.com`.

# Azure

To set up a cluster whose name would be `cap-cluster.example.com`:

```
RS_GROUP=cap-cluster-domain
ZONE_NAME=example.com
CLUSTER_NAME=cap-cluster

# These IPs should be discovered from the Azure load balancer information:
UAA_IP=1.2.3.4
CAP_IP=1.2.3.5
SSH_IP=1.2.3.6
TCP_IP=1.2.3.7

# Set up UAA
az network dns record-set a add-record --resource-group ${RS_GROUP} --zone-name ${ZONE_NAME} --record-set-name uaa.${CLUSTER_NAME} --ipv4-address ${UAA_IP}
az network dns record-set a add-record --resource-group ${RS_GROUP} --zone-name ${ZONE_NAME} --record-set-name '*.uaa.${CLUSTER_NAME}' --ipv4-address ${UAA_IP}

az network dns record-set a add-record --resource-group ${RS_GROUP} --zone-name ${ZONE_NAME} --record-set-name '*.${CLUSTER_NAME}' --ipv4-address ${SCF_IP}
az network dns record-set a add-record --resource-group ${RS_GROUP} --zone-name ${ZONE_NAME} --record-set-name tcp.${CLUSTER_NAME} --ipv4-address ${TCP_IP}
az network dns record-set a add-record --resource-group ${RS_GROUP} --zone-name ${ZONE_NAME} --record-set-name ssh.${CLUSTER_NAME} --ipv4-address ${SSH_IP}
```
