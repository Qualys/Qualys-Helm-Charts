# Qualys Helm charts

A collection of Qualys charts for deploying Qualys product in Kubernetes and Openshift clusters.

## General Sensor coverage in Kubernetes

Deploy the Qualys Container Security General Sensor (`qcs-sensor`) as a DaemonSet
on a multi-node cluster. The DaemonSet runs one sensor pod on each eligible node.
Each pod scans running containers and cached images on its own node. A Deployment
with one replica covers only the node where that replica runs.

See the [Qualys multi-node deployment guide](https://docs.qualys.com/en/cs/latest/mergedProjects/cs_sensor_deployment_help/deploying_sensor_in_k8s/k8s_multinode_cluster.htm).
