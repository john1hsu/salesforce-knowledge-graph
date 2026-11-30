---
id: kt:kubernetes
type: ExternalConcept
title: Kubernetes
aliases: [K8s, container orchestration platform]
domain: platform-architecture
summary: >-
  A portable, extensible, open-source platform, open-sourced by Google in 2014, for managing containerized workloads
  and services through declarative configuration and automation; in the Salesforce ecosystem it is the customer-run
  substrate for MuleSoft Runtime Fabric and the compute layer behind parts of Data Cloud.
release: "Winter '27"
status: concept
broader: [kt:cloud-computing]
related: [kt:hyperforce, kt:mule-runtime-engine, kt:anypoint-monitoring]
relations:
  - {predicate: consumedBy, object: kt:runtime-fabric}
  - {predicate: consumedBy, object: kt:data-cloud}
  - {predicate: contrastsWith, object: kt:platform-as-a-service}
  - {predicate: hasPart, object: kt:application-containers}
sources:
  - id: s1
    title: "Overview (Kubernetes Documentation)"
    publisher: The Kubernetes Authors (CNCF)
    url: https://kubernetes.io/docs/concepts/overview/?pubDate=20261012
    type: standards-body
    accessed: 2026-11-30
  - id: s2
    title: "Kubernetes Components (Kubernetes Documentation)"
    publisher: The Kubernetes Authors (CNCF)
    url: https://kubernetes.io/docs/concepts/overview/components/
    type: standards-body
    accessed: 2026-11-30
  - id: s3
    title: "Requirements and Limitations for Runtime Fabric"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-fabric/latest/limitations-self
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Data Cloud Migrates From Amazon EC2 to Kubernetes in 6 Months"
    publisher: Salesforce Engineering
    url: https://engineering.salesforce.com/data-clouds-lightning-fast-migration-from-amazon-ec2-to-kubernetes-in-6-months/
    type: official-blog
    accessed: 2026-11-30
  - id: s5
    title: "Application Container Security Guide (NIST SP 800-190)"
    publisher: National Institute of Standards and Technology
    url: https://csrc.nist.gov/pubs/sp/800/190/final
    type: standards-body
    accessed: 2026-11-30
created: 2026-11-30
---

# Kubernetes

Kubernetes (often shortened to **K8s**, for the eight letters between the "K" and the "s") is an open-source platform for running and managing containerized workloads and services, built around declarative configuration and automation.[^s1] Google open-sourced it in 2014, drawing on more than fifteen years of running production workloads internally, and the name comes from the Greek word for helmsman or pilot.[^s1] The workloads it runs are application containers, which NIST describes as operating-system virtualization combined with application packaging, giving a portable, reusable and automatable way to ship software.[^s5]

For Salesforce practitioners Kubernetes is not something configured inside an org. It matters at two edges of the ecosystem: MuleSoft **Runtime Fabric**, where the customer supplies and runs the cluster, and Salesforce's own cloud infrastructure, where engineering teams have moved services such as Data Cloud's query engine onto it.[^s3][^s4]

## How it works

A Kubernetes **cluster** consists of a **control plane** and one or more **worker nodes**; application containers are grouped into **Pods** that run on those nodes.[^s2] The control plane holds the cluster's desired state and acts on it:[^s2]

- **kube-apiserver** exposes the Kubernetes HTTP API, the front door for every cluster operation.[^s2]
- **etcd** is a consistent, highly available key-value store holding all the API server's data.[^s2]
- **kube-scheduler** assigns each newly created, unscheduled Pod to a suitable node.[^s2]
- **kube-controller-manager** runs the controllers that implement API behaviour; an optional cloud-controller-manager links the cluster to a cloud provider.[^s2]

Every node runs a **kubelet** (which keeps that node's Pods and containers running), a **container runtime**, and optionally **kube-proxy**, which maintains the network rules that make Services work.[^s2]

The model is reconciliation rather than scripted steps: independent, composable control processes continuously drive the current state toward the declared desired state.[^s1] On that loop Kubernetes builds service discovery and load balancing, storage orchestration, automated rollouts and rollbacks, bin packing of containers onto nodes by their CPU and memory requests, self-healing of failed containers, secret and configuration management, batch execution, and horizontal scaling (including automatic scaling on CPU use).[^s1]

## What it is not

The project is explicit that Kubernetes is not a traditional, all-inclusive PaaS.[^s1] It does not build or deploy source code, does not ship middleware, databases or caches, and does not dictate logging, monitoring or alerting tools; those are left to the operator or to products layered on top.[^s1] That gap is exactly what vendor platforms fill, and it is why running Kubernetes yourself carries real operational responsibility.

## Kubernetes in the Salesforce ecosystem

**MuleSoft Runtime Fabric (3.0).** Runtime Fabric deploys Mule applications onto a Kubernetes cluster that the customer must provide already provisioned and operational, following the Kubernetes vendor's own practices for availability and administration.[^s3] Supported platforms include Amazon EKS and EKS Anywhere, Azure AKS, Google GKE, Oracle OKE, Alibaba ACK, Rancher RKE2, Red Hat OpenShift and VMware Tanzu.[^s3] Requirements and limits verified this run:[^s3]

- At least two worker nodes, each with at least 2 CPU cores, 15 GiB of RAM and 250 GiB of free disk.[^s3]
- Worker nodes must be x86-64 virtual machines; ARM nodes and AWS Fargate are not supported.[^s3]
- Any ingress controller that works in the cluster is supported, as is a dedicated ingress per application.[^s3]
- At most 16 replicas per application (8 with usage pricing and Horizontal Pod Autoscaling).[^s3]
- Log forwarding outside the cluster is the customer's job (for example with Fluent Bit); Runtime Fabric does not forward logs.[^s3]
- MuleSoft licensing is measured on CPU limits of app replicas or worker-node CPU, so cluster sizing is also a licensing decision.[^s3]

**Data Cloud compute.** Salesforce Engineering moved Data Cloud's Trino query workloads from Amazon EC2 instances to Kubernetes in about six months for canary environments and nine for all environments.[^s4] The team built its own Kubernetes Resource Controller, used the Horizontal Pod Autoscaler and Cluster Autoscaler to scale out in seconds, secured Pod-to-Pod traffic with an Istio service mesh, and reported compute-cost savings of 54%.[^s4]

## When it matters (and when not)

Kubernetes is relevant when an architect must choose where Mule applications run: Runtime Fabric suits teams that already operate Kubernetes and need workloads in their own cloud account or data centre, while the trade-off is owning cluster capacity, upgrades, ingress and log shipping.[^s3] For Salesforce core, Data Cloud or Agentforce customers it is invisible infrastructure: understanding it explains scaling behaviour, but nothing about it is configurable from an org.[^s4]

## Connections

Kubernetes sits under **cloud computing** as an orchestration layer for containers, which is why it contrasts with **platform-as-a-service**: the project disclaims being an all-inclusive PaaS.[^s1] Its building block is **application containers**.[^s5] It is consumed by **Runtime Fabric**, which runs the **Mule runtime engine** on customer clusters and reports metrics to **Anypoint Monitoring** through sidecar containers.[^s3] It is consumed by **Data Cloud**, whose Trino compute now runs on Kubernetes; the same engineering post describes **Hyperforce** as Salesforce's proprietary layer on top of AWS, the infrastructure context for that migration.[^s4]

## Sources

[^s1]: The Kubernetes Authors, "Overview" (Kubernetes Documentation). https://kubernetes.io/docs/concepts/overview/?pubDate=20261012 (accessed 2026-11-30)
[^s2]: The Kubernetes Authors, "Kubernetes Components" (Kubernetes Documentation). https://kubernetes.io/docs/concepts/overview/components/ (accessed 2026-11-30)
[^s3]: MuleSoft, "Requirements and Limitations for Runtime Fabric" (Runtime Fabric 3.0). https://docs.mulesoft.com/runtime-fabric/latest/limitations-self (accessed 2026-11-30)
[^s4]: Salesforce Engineering, "Data Cloud Migrates From Amazon EC2 to Kubernetes in 6 Months" (2024). https://engineering.salesforce.com/data-clouds-lightning-fast-migration-from-amazon-ec2-to-kubernetes-in-6-months/ (accessed 2026-11-30)
[^s5]: NIST, "Application Container Security Guide" (SP 800-190, 2017). https://csrc.nist.gov/pubs/sp/800/190/final (accessed 2026-11-30)
