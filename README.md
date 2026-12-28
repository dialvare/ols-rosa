# OpenShift Lightspeed on ROSA — AI-assisted troubleshooting demo

Try the hosted version: [Interactive Experience](https://www.redhat.com/en/interactive-demo/openshift-lightspeed-ai-assisted-troubleshooting-rosa?intcmp=RHCTG0250000458742).

Demo assets for running [OpenShift Lightspeed](https://docs.redhat.com/en/documentation/openshift_lightspeed) on a [ROSA (Red Hat OpenShift Service on AWS)](https://docs.redhat.com/en/documentation/openshift_rosa) cluster. The demo walks two personas — a **Developer** and a **Platform Engineer** — through Ask Mode and Troubleshooting Mode conversations with Lightspeed, covering autoscaling, resource quotas, CPU throttling, spot instances, and log forwarding to a SIEM.

## Cluster setup

1. Deploy a ROSA 5.0.1 cluster.
2. Install and configure OpenShift Lightspeed.
3. Install the Red Hat OpenShift Logging Operator.
4. Install the Cluster Observability Operator (UIPlugin & PersesGlobalDatasource).

## Repo layout

| File | Purpose |
| ---- | ------- |
| [developer-q2.yaml](developer-q2.yaml) | Developer persona, scenario 2: `checkout-dev` project with ResourceQuota, LimitRange, `checkout-api` Deployment/Service, and a load generator in `load-gen` |
| [platform-q2.yaml](platform-q2.yaml) | Platform Engineer persona, scenario 2: log forwarding pipeline to an in-cluster SIEM receiver stand-in, with an intentionally missing RBAC binding |
| [throttling.png](throttling.png) | Expected Perses graph: CPU throttling under load |
| [logs.png](logs.png) | Expected Perses graph: log collection going from zero to flowing |

## Developer Persona

### Horizontal pod autoscaling (Ask Mode)

Ask Lightspeed:

> How do I configure horizontal pod autoscaling on my ROSA cluster so my applications scale up under traffic and back down when idle?

Lightspeed links to the ROSA documentation.

### Quota limits and CPU-throttling (Troubleshooting Mode)

Deploy the scenario:

```sh
oc apply -f developer-q2.yaml
```

Show the `checkout-api` Deployment in `checkout-dev` (4 pods scaling to 6). Then ask Lightspeed:

> My application on ROSA is hitting resource quota limits. What's wrong?

> Okay, set the CPU requests in my quota to 1.5 CPUs

Approve Execution in Lightspeed, then show the deployment scaling (6 pods running).

Scale up the load generator:

```sh
oc scale deployment checkout-load -n load-gen --replicas=3
```

Once load is running, ask:

> Now, my pods are getting CPU-throttled under load. Visualize CPU throttling during last 5 mins.

Lightspeed shows a Perses graph ([throttling.png](throttling.png)):

![CPU throttling under load](throttling.png)

Then ask:

> What's the maximum CPU limit I can set within my quota? Raise it to that value

Approve Execution, show the deployment rollout (6 pods running with updated limits), and visualize again over the last 15 minutes — throttling drops back to zero.

Cleanup:

```sh
oc delete project checkout-dev load-gen
```

## Platform Engineer Persona

### Spot instance machine pool (Ask Mode)

Ask Lightspeed:

> How do I add a spot instance machine pool to my ROSA cluster on AWS to reduce costs for batch and non-critical workloads?

Lightspeed links to the ROSA documentation.

### Log forwarding to SIEM (Troubleshooting Mode)

Deploy the scenario:

```sh
oc apply -f platform-q2.yaml
```

The manifest deploys a ClusterLogForwarder sending infrastructure and application logs to an in-cluster SIEM receiver stand-in — but the `log-collector` ServiceAccount is **intentionally missing** the ClusterRoleBinding that authorizes collecting one of its inputs. No logs reach the SIEM at all: the ClusterLogForwarder reports `Ready: False` / `ClusterRoleMissing`.

Ask Lightspeed (Ask Mode):

> How do I configure log forwarding on my ROSA cluster to send infrastructure and application logs to an external SIEM for compliance and security monitoring?

Show that no logs are reaching the SIEM. Then switch to Troubleshooting Mode and ask:

> My logs aren't reaching my SIEM. Check what's wrong and fix it

Approve Execution — Lightspeed creates the missing ClusterRoleBinding and the forwarder reaches `Ready` status. Then ask:

> Visualize log collection

Lightspeed shows a Perses graph ([logs.png](logs.png)) of log collection going from zero to flowing:

![Log collection going from zero to flowing](logs.png)

Cleanup:

```sh
oc delete clusterlogforwarder instance -n openshift-logging
oc delete deployment siem-receiver -n openshift-logging
oc delete svc siem-receiver -n openshift-logging
oc delete configmap siem-receiver-script -n openshift-logging
oc delete sa log-collector -n openshift-logging
oc get clusterrolebinding -o name | grep collect- | xargs oc delete
```
