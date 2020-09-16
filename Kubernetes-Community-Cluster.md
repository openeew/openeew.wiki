# Kubernetes Community Cluster

This page will capture thoughts on how we allow users to move from a single locally-run Docker container onto a deployed system against which the community can test their sensors or receive alerts in a sandboxed environment.

This will also provide documentation on how interested users can replicate the reference cluster for their own community use.

## Current approach

The [detection project](https://github.com/openeew/openeew-detection) includes a single Docker instance that captures the MQTT and database servers, along with a new dashboard. That's great for experimentation and development on a single machine. But it's not internet-accessible. In order to make the endpoints public, you'd need to deploy the Docker image onto a [public Kubernetes host](https://github.com/openeew/openeew-detection/blob/master/KUBERNETES.md).

Both of these approaches are great, but at some point it's important to have a public endpoint that the community can access to test a more production-like manner that replicates a fully deployed system.

## Proposed approach

We will create a deployment with multiple Docker containers (splitting the development monolith into separate services) deployed onto a multi-node cluster. This will be hosted by Grillo or IBM on the IBM Cloud using Red Hat OpenShift.

Along with that deployment, we will provide the steps for replicating it for uses at communities or universities for local usage.

- [ ] Create multi-node version of the Docker monolith to run locally on Kubernetes
- [ ] Stand up community Kubernetes cluster on OpenShift or IKS and provide documentation on how to access
- [ ] Provide documentation on how to replicate the system for private instance deployment