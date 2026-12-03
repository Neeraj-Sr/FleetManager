# Fleet Console: Technical Specification

| Item | Value |
|---|---|
| Document status | Draft 1 |
| Date | 2026-12-03 |
| Product | Fleet Console, a single-page web app for Azure Kubernetes Fleet Manager |
| Fleet Manager GA API version | `2026-11-01` |
| Fleet Manager preview API version | `2026-11-02-preview` |
| Source of facts | Microsoft Learn, Azure Kubernetes Fleet Manager documentation, read on 2026-12-03 |

---

## 1. Purpose

This document specifies Fleet Console. Fleet Console is a single-page web app (SPA). It gives platform teams one place to operate Azure Kubernetes Fleet Manager.

Fleet Console covers all Fleet Manager capabilities. It includes the capabilities that are generally available (GA). It also includes the capabilities in preview. The app marks each preview capability clearly.

## 2. Scope

### 2.1 In scope

Fleet Console supports these capability areas:

1. Fleet lifecycle: create, change, and delete fleets.
2. Member cluster management: join, label, taint, and remove clusters.
3. Kubernetes version and node image updates across clusters.
4. Placement of Kubernetes resources from the hub cluster to member clusters.
5. GitOps delivery with Flux (preview).
6. Managed Fleet Namespaces for multi-team use.
7. Identity binding profiles (preview).
8. Multi-cluster networking: cross-cluster networking, DNS load balancing (preview), and layer 4 load balancing (preview).
9. Access control with Azure role-based access control (Azure RBAC).
10. Monitoring, alerts, and event-driven automation.

### 2.2 Out of scope

Fleet Console does not create AKS clusters. Fleet Manager does not support this yet. Microsoft lists cluster creation on its roadmap.

Fleet Console does not change the hub cluster's Azure configuration. Azure deny assignments block these changes.

Fleet Console does not manage open-source KubeFleet installations. It works only with Azure Kubernetes Fleet Manager.

## 3. Terms

| Term | Meaning |
|---|---|
| Fleet | One Fleet Manager Azure resource. It groups Kubernetes clusters. |
| Member cluster | A Kubernetes cluster that joined a fleet. |
| Hub cluster | A Microsoft-managed AKS cluster. It stores resources for placement. It does not run user workloads. |
| Hubless fleet | A fleet without a hub cluster. It supports only Kubernetes and node image updates. |
| ARM | Azure Resource Manager. It is the Azure control API at `management.azure.com`. |
| Data plane | The Kubernetes API of the hub cluster. |
| Update run | One execution of Kubernetes or node image updates across member clusters. |
| Update strategy | A reusable order of stages and groups for update runs. |
| Gate | A pause point in an update run. It is an approval or a scheduled start. |
| Auto-upgrade profile | A rule that creates update runs when AKS publishes new versions. |
| Placement | A hub cluster object that selects resources and target member clusters. |
| Override | A hub cluster object that changes a placed resource for selected clusters. |
| Envelope | A wrapper object. It carries a resource that must not take effect on the hub cluster. |
| Staged rollout | A placement rollout that moves through ordered stages of clusters. |
| BFF | Backend for frontend. It is a small server API that serves only Fleet Console. |
| Preview | A Microsoft feature without a service-level agreement. Microsoft does not recommend it for production. |

## 4. Users and roles

| User | Main tasks |
|---|---|
| Platform administrator | Creates fleets. Joins clusters. Defines update strategies. Approves gates. Manages networking. |
| Application team member | Places workloads. Uses Managed Fleet Namespaces. Reads placement status. |
| Security administrator | Assigns roles. Reviews identity bindings. Reviews access to namespaces. |
| Reader | Views fleets, members, update runs, and placement status. Makes no changes. |

Fleet Console does not have its own permission model. It uses the user's Azure RBAC roles. The app hides or disables actions that the user's roles do not allow.

## 5. System context

### 5.1 Components

Fleet Console has four components:

1. **SPA.** The browser app. It shows all screens and calls ARM directly.
2. **BFF.** A server API. It calls the hub cluster's Kubernetes API for the SPA.
3. **Event relay.** A server function. It receives Azure Event Grid events and sends them to the SPA.
4. **Static host.** It serves the SPA files.

### 5.2 Why the app needs a BFF

The SPA cannot call the hub cluster's Kubernetes API directly. There are three reasons:

1. The Kubernetes API server does not send the cross-origin headers that browsers require.
2. A private hub cluster has no public endpoint. Only clients in the connected virtual network can reach it.
3. Long-lived watch streams need a stable server connection.

The SPA calls ARM directly. ARM accepts browser calls with a bearer token.

### 5.3 Diagram

```
 Browser (SPA) ──(Entra ID token)──► ARM: management.azure.com
      │                                   ├─ Microsoft.ContainerService/fleets/*
      │                                   ├─ Microsoft.ResourceGraph (queries)
      │                                   └─ Microsoft.Authorization (role assignments)
      │
      ├──(Entra ID token)──► BFF ──(on-behalf-of token)──► Hub cluster Kubernetes API
      │                       │                              (public or private)
      │                       └──► Azure Container Apps in a virtual network
      │
      └──(server-sent events)──◄ Event relay ◄── Azure Event Grid system topic
```

## 6. Technology choices

| Area | Choice | Reason |
|---|---|---|
| SPA language | TypeScript 5 | Static types reduce errors in large API models. |
| SPA framework | React 18 | It has a large set of tested component libraries. |
| Build tool | Vite | It builds fast and outputs static files. |
| UI components | Fluent UI React v9 | It matches the Azure portal look. It supports accessibility. |
| Server state | TanStack Query | It caches API data and refreshes it on a schedule. |
| Routing | React Router | It supports deep links to each resource. |
| Authentication | MSAL.js (browser) | It gets Entra ID tokens with the authorization code flow and PKCE. |
| YAML editing | Monaco Editor | It supports YAML schemas and validation. |
| BFF language | TypeScript on Node.js 22 | The SPA and the BFF share type definitions. |
| BFF Kubernetes client | `@kubernetes/client-node` | It supports watch streams. |
| BFF host | Azure Container Apps | It supports virtual network integration for private hubs. |
| Event relay host | Azure Functions | It receives Event Grid events with low cost. |
| SPA host | Azure Static Web Apps | It serves static files and links to the BFF. |

## 7. Authentication and authorization

### 7.1 Sign-in

1. Register one Entra ID app for the SPA. Set the platform type to "Single-page application."
2. Register one Entra ID app for the BFF. Expose one scope, `Fleet.Access`.
3. Use MSAL.js to sign in the user.
4. Request the scope `https://management.azure.com/user_impersonation` for ARM calls.
5. Request the BFF scope `api://<bff-app-id>/Fleet.Access` for hub cluster calls.

### 7.2 Hub cluster tokens

1. Validate the user's token in the BFF.
2. Use the on-behalf-of flow to get a token for the AKS Entra ID server application.
3. Use the AKS server application ID `6dae42f8-4368-4678-94ff-3960e28e3630` as the audience.
4. Send the new token to the hub cluster's Kubernetes API.
5. Do not store user tokens on disk.

The BFF must not use identity impersonation. From March 1, 2027, the hub cluster denies all impersonation requests. The on-behalf-of flow keeps each request under the user's own identity.

### 7.3 Hub cluster endpoint

1. Call the ARM action `fleets/listCredentials` to get the hub cluster kubeconfig.
2. Read the server address and the certificate authority from the kubeconfig.
3. Ignore the credentials in the kubeconfig. Use the on-behalf-of token instead.
4. Cache the server address for each fleet for 15 minutes.

### 7.4 Roles that Fleet Console uses

The app reads the user's role assignments. It enables actions to match these built-in roles.

| Role | Scope | What it allows |
|---|---|---|
| Azure Kubernetes Fleet Manager Contributor | ARM | Read and write fleets, members, update strategies, update runs, and other fleet resources. |
| Azure Kubernetes Fleet Manager Hub Cluster User Role | ARM | Read the hub cluster and download its kubeconfig. |
| Azure Kubernetes Fleet Manager RBAC Cluster Admin | Hub cluster | Read and write all Kubernetes resources on the hub cluster. |
| Azure Kubernetes Fleet Manager RBAC Admin | Hub cluster | Read and write most resources in a namespace, including roles and role bindings. |
| Azure Kubernetes Fleet Manager RBAC Writer | Hub cluster | Read and write most resources in a namespace. It cannot read roles or role bindings. |
| Azure Kubernetes Fleet Manager RBAC Reader | Hub cluster | Read most resources in a namespace. It cannot read secrets, roles, or role bindings. |
| Azure Kubernetes Fleet Manager RBAC Reader for Member Clusters | Member clusters | Read most objects in a managed namespace. |
| Azure Kubernetes Fleet Manager RBAC Writer for Member Clusters | Member clusters | Read and write most resources in a managed namespace. |
| Azure Kubernetes Fleet Manager RBAC Admin for Member Clusters | Member clusters | Read and write resources in a managed namespace. |
| Azure Kubernetes Fleet Manager RBAC Cluster Admin for Member Clusters | Member clusters | Read and write all Kubernetes resources on the member cluster. |

The portal also needs the Contributor role on the fleet's resource group to add members. The member cluster roles do not support Arc-enabled member clusters.

## 8. Hub cluster access rules

The hub cluster applies strict access rules from March 1, 2027. The BFF must follow these rules now. This prevents failures after that date.

| Rule from Microsoft | What the BFF does |
|---|---|
| The hub denies all impersonation requests. | Send no `Impersonate-*` headers. |
| The hub allows only read actions in namespaces that start with `fleet-` or `kube-`. | Send no write requests to these namespaces. |
| The hub denies reads of pods, secrets, service accounts, roles, and role bindings in `fleet-` and `kube-` namespaces. | Hide these namespaces from resource browsers. |
| The hub denies cross-namespace list and watch for pods, secrets, service accounts, roles, and role bindings. | List and watch these types one namespace at a time. |
| The hub denies writes to cluster roles and cluster role bindings. | Wrap cluster roles and cluster role bindings in a `ClusterResourceEnvelope`. |
| The hub denies reads and writes to `nodes/proxy`. | Make no `nodes/proxy` calls. |
| The hub denies writes to validation objects whose names start with `fleet-builtin-`. | Block these names in the YAML editor. |

The hub cluster does not run placed resources. Some resources can have side effects on the hub. The app wraps these resources in an envelope. Section 12.9 describes envelopes.

## 9. API versions and preview control

### 9.1 API versions

1. Use `2026-11-01` for all GA ARM operations.
2. Use `2026-11-02-preview` only for preview ARM operations.
3. Keep each API version in one configuration file.
4. Do not hard-code API versions in screens.

Microsoft retires each preview API version about one year after release. After retirement, the version stops working. Update the preview version every six months at least.

### 9.2 Preview feature switches

1. Give each preview capability one feature switch.
2. Set all preview switches to "off" by default.
3. Let a platform administrator turn a switch on for each fleet.
4. Store switch values in the browser's local storage. Also store them in a fleet tag named `fleetconsole-previews`.
5. Show a "Preview" badge on every preview screen and action.
6. Show this text on first use: "Microsoft does not give a service-level agreement for preview features. Do not use them for production."

### 9.3 Preview capabilities

| Capability | Source of preview status |
|---|---|
| Maximum allowed failures in update strategies | Update orchestration concepts page |
| GitOps with Flux, Helm, and OCI artifacts | GitOps concepts and how-to pages |
| Identity binding profiles | Identity binding concepts page |
| DNS-based load balancing | DNS load balancing concepts page |
| Layer 4 load balancing | Layer 4 load balancing concepts page |
| Annotation-based placement | Marked as an alpha KubeFleet feature |
| AKS on bare metal as an Arc-enabled member | Arc integration page |

The member cluster types page marks DNS load balancing as GA for AKS. The DNS load balancing page marks it as preview. Treat DNS load balancing as preview until Microsoft resolves this difference.

## 10. Fleet Manager limits

The app enforces these limits in forms. It shows a clear message when a user reaches a limit.

| Limit | Value |
|---|---|
| Member clusters for each fleet, with or without a hub | 1,000 |
| Member clusters in one cross-cluster network | 255 |
| Cross-cluster networks for each member cluster | 1 |
| Subjects in one identity binding profile | 100 |
| Maximum wait after a maintenance window opens | 60 minutes |
| Traffic Manager backend weight | 0 to 1,000 |
| Tenant for member clusters | The same Entra ID tenant as the fleet |

## 11. Capability support by member cluster type

The app checks the member cluster type before it shows an action. It disables actions that a type does not support.

| Capability | AKS member | Arc-enabled member |
|---|---|---|
| Kubernetes and node image updates | Supported | Not supported |
| Cross-cluster networking | Supported | Not supported |
| Workload placement | Supported | Supported |
| DNS load balancing | Supported | Not supported |
| Managed Fleet Namespaces | Supported | Not supported |
| Managed namespace RBAC | Supported | Not supported |
| Non-public Azure regions | Supported | Not supported |
| Identity binding profiles | Supported | Not supported |

Update runs support only part of some AKS types:

- **AKS Automatic.** The cluster's own auto-upgrade can update it out of order. The app shows a warning.
- **AKS with node auto-provisioning.** Fleet Manager updates only the Kubernetes control plane. The app shows a warning.
- **AKS on bare metal, Edge Essentials, and Azure Local.** Update runs do not support these. The app excludes them from update strategies.

---

## 12. Functional requirements

Each requirement has an identifier. Tests and work items refer to these identifiers.

### 12.1 Fleet lifecycle

ARM resource: `Microsoft.ContainerService/fleets`.

| ID | Requirement |
|---|---|
| FL-01 | The app lists all fleets in the subscriptions that the user can read. |
| FL-02 | The app shows each fleet's region, hub type, hub state, and member count. |
| FL-03 | The user can create a hubless fleet. |
| FL-04 | The user can create a fleet with a public hub cluster. |
| FL-05 | The user can create a fleet with a private hub cluster. The form asks for the subnet of the hub nodes. |
| FL-06 | The user can choose the virtual machine size of the hub node. |
| FL-07 | The user can set a system-assigned or a user-assigned managed identity on the fleet. |
| FL-08 | The user can upgrade a hubless fleet to a fleet with a hub cluster. |
| FL-09 | The app does not offer a change from a hub fleet to a hubless fleet. Fleet Manager does not support this change. |
| FL-10 | The app does not offer a change between public and private hubs. Fleet Manager fixes this choice at creation. |
| FL-11 | The user can delete a fleet. The app asks the user to type the fleet name first. |
| FL-12 | The app shows the hub cluster cost note: "You pay for the hub cluster. A hubless fleet has no cost." |
| FL-13 | The app shows the hub cluster's Kubernetes version as read-only. Microsoft updates the hub cluster. |
| FL-14 | The app shows the hub cluster's `Failed` or `Running` state. It explains that Fleet Manager repairs the hub automatically. |
| FL-15 | The app shows a capability table for the selected fleet type. The table matches the Microsoft "Choosing a fleet type" page. |

### 12.2 Member clusters

ARM resource: `Microsoft.ContainerService/fleets/members`. Hub resource: `MemberCluster` (`cluster.kubernetes-fleet.io/v1`).

| ID | Requirement |
|---|---|
| MB-01 | The app lists all members with type, region, subscription, Kubernetes version, and state. |
| MB-02 | The list supports 1,000 members. It uses paging and a search box. |
| MB-03 | The user can join an AKS cluster from any subscription in the same tenant. |
| MB-04 | The user can join an Arc-enabled cluster. The app shows the Arc prerequisites before the join. |
| MB-05 | The Arc prerequisites are: 210 MB of free memory, 2% of one CPU core, and room for 3 pods. |
| MB-06 | The app tells the user to create the `fleet-system` namespace on Arc clusters. |
| MB-07 | The app tells the user that Arc members need Azure Arc Gateway for private fleets. |
| MB-08 | The app blocks Arc joins in non-public Azure regions. |
| MB-09 | The user can add, change, and remove member labels. The app uses ARM for this change. |
| MB-10 | The app does not change labels directly on the hub `MemberCluster` object. Fleet Manager does not allow it. |
| MB-11 | The user can add and remove member taints. Each taint has a key, a value, and an effect. |
| MB-12 | The user can assign a member to one update group. |
| MB-13 | The user can run "reconcile" on a member. Use it after a change to the cluster identity. |
| MB-14 | The user can remove a member from the fleet. |
| MB-15 | The app warns when an Arc cluster no longer exists but its member resource remains. |
| MB-16 | The app shows the member's scheduling properties from the hub. Examples are node count, total CPU, and cost for each CPU core. |
| MB-17 | The app shows the two built-in Azure Policy definitions for fleet enrollment. The user can open each one in the Azure portal. |

### 12.3 Update strategies

ARM resource: `Microsoft.ContainerService/fleets/updateStrategies`.

| ID | Requirement |
|---|---|
| US-01 | The user can create, change, copy, and delete update strategies. |
| US-02 | A strategy contains ordered stages. Each stage contains one or more groups. |
| US-03 | The user selects clusters for a stage or group by member labels. The app calls this a "member selector." |
| US-04 | The user can also select clusters by update group name. |
| US-05 | When a stage has a member selector and no groups, the app treats all matching clusters as one group. |
| US-06 | The user can set the maximum number of clusters that update at the same time in each stage. |
| US-07 | The user can set a wait time after each stage. |
| US-08 | The user can add an approval gate before or after each stage or group. |
| US-09 | The user can add a scheduled start gate before a stage or group. The gate has a day and a time. |
| US-10 | **Preview.** The user can set maximum allowed failures for a stage or group. The value is a number or a percentage. |
| US-11 | The app explains that a value of "0" stops the run at the first failure. |
| US-12 | The app explains that a run can show "Completed" even when some members failed. |
| US-13 | The app shows a preview of the stage order with the matching clusters for each group. |
| US-14 | The app warns that a strategy change does not affect existing update runs. |

### 12.4 Update runs

ARM resource: `Microsoft.ContainerService/fleets/updateRuns`.

| ID | Requirement |
|---|---|
| UR-01 | The user can create an update run for the Kubernetes version and node image together. |
| UR-02 | The user can create an update run for the node image only. |
| UR-03 | The user can create an update run for the Kubernetes control plane only. |
| UR-04 | The user can choose "Latest" or "Consistent" for the node image selection. |
| UR-05 | The app explains that "Consistent" gives the same image only inside one update run. |
| UR-06 | The user can use a saved strategy or define stages inside the run. |
| UR-07 | The user can start, stop, and delete an update run. |
| UR-08 | The user can skip a member, a group, or a stage in a running update run. |
| UR-09 | The app warns that a skipped cluster is out of step with other clusters. |
| UR-10 | The app shows the run as a timeline of stages, groups, and members. |
| UR-11 | The app shows the state of each member. States include pending, running, completed, failed, and skipped. |
| UR-12 | The app shows the node image versions that the run selected. |
| UR-13 | The app shows why a run is pending. Reasons include a closed maintenance window and a version that is not in the region yet. |
| UR-14 | The app links to the AKS release tracker for version availability by region. |
| UR-15 | The app shows each member's maintenance window. It notes that Fleet Manager checks windows every 60 minutes. |
| UR-16 | **Preview.** The app shows the failure count against the maximum allowed failures. |
| UR-17 | The app warns when a member has AKS cluster auto-upgrade turned on. Either system can update the cluster first. |

### 12.5 Gates

ARM resource: `Microsoft.ContainerService/fleets/gates`.

| ID | Requirement |
|---|---|
| GT-01 | The app shows all pending gates across all fleets in one inbox. |
| GT-02 | The user can approve a pending approval gate. |
| GT-03 | The app does not offer an approval before the gate is pending. Fleet Manager does not support early approval. |
| GT-04 | The app explains that approvals do not expire. |
| GT-05 | The app explains how to skip an approval: skip the group or stage that contains it. |
| GT-06 | The app shows scheduled start gates with their start time and current state. |
| GT-07 | The app explains that a scheduled start gate and a maintenance window must both allow the update. |
| GT-08 | The app shows an after-stage wait and an after-stage approval together. Both must complete. |

### 12.6 Auto-upgrade profiles

ARM resource: `Microsoft.ContainerService/fleets/autoUpgradeProfiles`.

| ID | Requirement |
|---|---|
| AU-01 | The user can create, change, and delete auto-upgrade profiles. |
| AU-02 | The user can choose one channel: Rapid, Stable, TargetKubernetesVersion, NodeImage, or SecurityPatch. |
| AU-03 | For TargetKubernetesVersion, the user enters a version in the form "major.minor." |
| AU-04 | For TargetKubernetesVersion, the user can allow Long-Term Support versions. |
| AU-05 | The app warns when the LTS profile's strategy includes clusters without LTS. Those runs fail. |
| AU-06 | The user can select an update strategy for the profile. |
| AU-07 | The user can create an update run from a profile on demand. |
| AU-08 | When the run already exists, the app opens the existing run. It does not show an error. |
| AU-09 | The app shows the profile status and the last failure reason. |
| AU-10 | The app explains that a new profile can wait days or weeks for its first run. |
| AU-11 | The app does not offer the "Unmanaged" channel. Fleet Manager does not support it. |

### 12.7 Resource placement

Hub API group: `placement.kubernetes-fleet.io/v1`.

| ID | Requirement |
|---|---|
| PL-01 | The user can create, change, and delete a `ClusterResourcePlacement`. |
| PL-02 | The user can create, change, and delete a `ResourcePlacement` for resources in one namespace. |
| PL-03 | The user selects resources by kind, name, or label. |
| PL-04 | The user chooses a placement type: `PickAll`, `PickN`, or `PickFixed`. |
| PL-05 | For `PickN`, the user sets the number of clusters. |
| PL-06 | For `PickFixed`, the user selects clusters by name. |
| PL-07 | The user can add required and preferred cluster affinity rules. |
| PL-08 | The user can add topology spread rules. |
| PL-09 | The user can sort clusters by a property. Properties include node count, CPU, memory, and cost. |
| PL-10 | The user can add tolerations that match member taints. |
| PL-11 | The app shows the clusters that the current rules select, before the user saves. |
| PL-12 | The app shows placement status for each cluster. It shows scheduled, rolled out, overridden, applied, available, and drift states. |
| PL-13 | The app explains each failed condition in plain words. It links to the Microsoft status guide. |

### 12.8 Placement behavior

| ID | Requirement |
|---|---|
| PB-01 | The user can set the rolling update rules: maximum unavailable, maximum surge, and wait time. |
| PB-02 | The user can set the apply rule `whenToApply`. |
| PB-03 | The user can set the compare rule `comparisonOption`: `PartialComparison` or `FullComparison`. |
| PB-04 | The app shows drift for each resource and each cluster. |
| PB-05 | The user can set the takeover rule `whenToTakeOver` for resources that already exist on members. |
| PB-06 | The app lists resource snapshots for each placement. |
| PB-07 | The user can roll back a placement to an earlier snapshot. |
| PB-08 | The user can evict a placement from one cluster. The app creates a `ClusterResourcePlacementEviction`. |
| PB-09 | The user can create a `ClusterResourcePlacementDisruptionBudget`. |
| PB-10 | The app shows a guided flow to move a workload from one cluster to another. |

### 12.9 Overrides and envelopes

| ID | Requirement |
|---|---|
| OV-01 | The user can create a `ClusterResourceOverride` for cluster-scoped resources. |
| OV-02 | The user can create a `ResourceOverride` for namespace resources. |
| OV-03 | Each override rule selects clusters and contains JSON patch operations. |
| OV-04 | The app shows the result of an override on a sample resource before the user saves. |
| OV-05 | The user can create a `ClusterResourceEnvelope` for cluster-scoped resources. |
| OV-06 | The user can create a `ResourceEnvelope` for namespace resources. |
| OV-07 | The YAML editor suggests an envelope for cluster roles, cluster role bindings, and webhook configurations. |
| OV-08 | The app checks that the user has the permissions that each override needs. It shows missing permissions before save. |

### 12.10 Staged rollouts for placements

| ID | Requirement |
|---|---|
| SR-01 | The user can create a `ClusterStagedUpdateStrategy` and a `StagedUpdateStrategy`. |
| SR-02 | The user can create a `ClusterStagedUpdateRun` and a `StagedUpdateRun`. |
| SR-03 | The user can set a placement's rollout type to `External`. This lets staged runs control the rollout. |
| SR-04 | The app lists pending `ClusterApprovalRequest` and `ApprovalRequest` objects in the gate inbox. |
| SR-05 | The user can approve an approval request. |
| SR-06 | The app shows the staged run as a timeline, like an update run. |
| SR-07 | The app clearly separates placement rollouts from Kubernetes version updates. The two features use different objects. |

### 12.11 Annotation-based placement (preview)

| ID | Requirement |
|---|---|
| AP-01 | **Preview.** The user can add the `kubefleet.dev/cluster-selectors` annotation to a hub resource. |
| AP-02 | The app gives a form for the annotation. The form has label matchers and a count. |
| AP-03 | The form supports the short names `region` and `alias`. |
| AP-04 | The app shows the placement policy that Fleet Manager creates from the annotation. |
| AP-05 | The app warns that this feature is alpha in KubeFleet. The user must check that the fleet supports it. |

### 12.12 GitOps (preview)

| ID | Requirement |
|---|---|
| GO-01 | **Preview.** The app shows whether the `microsoft.flux` extension is active for the fleet. |
| GO-02 | The user can create a `GitRepository` source on the hub cluster. |
| GO-03 | The user can create an `OCIRepository` source on the hub cluster. |
| GO-04 | The user can create a Flux `Kustomization` on the hub cluster. |
| GO-05 | The user can deploy a Helm chart through Flux. |
| GO-06 | The user can connect a Flux source to a placement. The app shows the full path from source to clusters. |
| GO-07 | The app explains that the hub stores resource definitions only. Member clusters run the workloads. |

### 12.13 Managed Fleet Namespaces

ARM resource: `Microsoft.ContainerService/fleets/managedNamespaces`.

| ID | Requirement |
|---|---|
| MN-01 | The app requires a hub fleet for this feature. |
| MN-02 | The user can create, change, and delete a managed namespace. |
| MN-03 | The user can set CPU and memory requests and limits. |
| MN-04 | The app explains that quotas apply to each cluster separately. |
| MN-05 | The user can choose ingress and egress network policies: Allow all, Allow same namespace, or Deny all. |
| MN-06 | The user can add labels and annotations. |
| MN-07 | The user can choose an adoption policy: Never, IfIdentical, or Always. |
| MN-08 | The user can choose a delete policy: Keep or Delete. |
| MN-09 | The app shows a strong warning for the Delete policy. That policy removes all resources in the namespace from members. |
| MN-10 | The user can select the member clusters for the namespace. |
| MN-11 | The user can assign member cluster roles at the namespace scope. |
| MN-12 | The app warns that a namespace-scope role also grants access to unmanaged namespaces with the same name. |
| MN-13 | The app warns that deleting a managed namespace deletes its role assignments. A new namespace does not get them back. |
| MN-14 | The user can download credentials for a managed namespace. |

### 12.14 Identity binding profiles (preview)

| ID | Requirement |
|---|---|
| IB-01 | **Preview.** The user can create an identity binding profile. |
| IB-02 | The user selects one user-assigned managed identity. |
| IB-03 | The user can add allowed subjects as namespace and service account label selectors. |
| IB-04 | The form stops at 100 subjects. |
| IB-05 | The user selects member clusters by labels. |
| IB-06 | The user can apply the profile. The user can list the members that have the binding. |
| IB-07 | The app checks each member for workload identity and the OIDC issuer. It shows members that fail the check. |
| IB-08 | The app excludes members with API server virtual network integration. Fleet Manager does not support them. |
| IB-09 | The app explains that the profile name and identity are fixed after creation. |
| IB-10 | The app shows the recovery steps when a managed identity is deleted and created again. |
| IB-11 | The app suggests the same labels for identity bindings and placements. |

### 12.15 Cross-cluster networking

| ID | Requirement |
|---|---|
| CN-01 | The user can create, apply, and delete a cross-cluster network profile. |
| CN-02 | The user selects members with member labels. |
| CN-03 | The app lists the members of each cross-cluster network. |
| CN-04 | The app blocks more than 255 members in one network. |
| CN-05 | The app blocks a member from joining a second network. |
| CN-06 | The app checks that each member uses Advanced Container Networking Services with Cilium. |
| CN-07 | The app checks the Kubernetes version: 1.32 or later for pod subnets, 1.36 or later for overlay. |
| CN-08 | The app blocks a mix of pod subnet and overlay clusters in one network. |
| CN-09 | The app checks that members share one virtual network or peered virtual networks. |
| CN-10 | The user can mark a namespace as global. The app sets `clustermesh.cilium.io/global: "true"`. |
| CN-11 | The user can mark a service as global. The app sets `service.cilium.io/global: "true"`. |
| CN-12 | The app shows global services and the clusters that serve them. |

### 12.16 DNS load balancing (preview)

Hub API group: `networking.fleet.azure.com/v1beta1`.

| ID | Requirement |
|---|---|
| DN-01 | **Preview.** The user can create a `TrafficManagerProfile` on the hub cluster. |
| DN-02 | The user can set the health check protocol, path, port, interval, timeout, and tolerated failures. |
| DN-03 | The app checks that the profile name is unique as a DNS prefix. |
| DN-04 | The user can create a `TrafficManagerBackend` that refers to an exported service. |
| DN-05 | The user can set a backend weight from 0 to 1,000. A weight of 0 stops traffic. |
| DN-06 | The user can create a `ServiceExport` on a member cluster. |
| DN-07 | The user can set a weight for each exported service with an annotation. |
| DN-08 | The app shows the public DNS name and the health of each endpoint. |

### 12.17 Layer 4 load balancing (preview)

| ID | Requirement |
|---|---|
| L4-01 | **Preview.** The user can create a `ServiceExport` on members or place it from the hub. |
| L4-02 | The app shows the `ServiceImport` objects that Fleet Manager creates. |
| L4-03 | The user can create a `MultiClusterService`. |
| L4-04 | The app checks that target members use Azure CNI networking. |
| L4-05 | The app shows the endpoints in each cluster that receive traffic. |

### 12.18 Access control

| ID | Requirement |
|---|---|
| AC-01 | The app lists role assignments at the fleet scope and the managed namespace scope. |
| AC-02 | The user can assign a Fleet Manager built-in role to a user, group, or service principal. |
| AC-03 | The app shows what each role allows in plain words. |
| AC-04 | The app warns that the Writer role can read secrets. This can give the access of any service account. |
| AC-05 | The app explains that fleet-scope roles also apply to members that join later. |

### 12.19 Monitoring and events

| ID | Requirement |
|---|---|
| MO-01 | The app queries Azure Resource Graph for update run data. It uses the `aksresources` table. |
| MO-02 | The app shows update runs from all fleets that the user can read. |
| MO-03 | The app provides saved queries by fleet, run state, stage, and cluster. |
| MO-04 | The user can create an Azure Monitor alert rule from a saved query. |
| MO-05 | The event relay subscribes to these Event Grid events: `FleetGateCreated`, `FleetGateUpdated`, and `FleetGateDeleted`. |
| MO-06 | The SPA shows a notification when a gate becomes pending. |
| MO-07 | The user can set up an email notification for pending gates. |
| MO-08 | The user can set up an automated approval from an event. Examples are a ticket system or a health check. |
| MO-09 | The app shows the steps to view Fleet agent logs. |
| MO-10 | The app shows the Azure activity log for each fleet. |

### 12.20 Infrastructure as code export

| ID | Requirement |
|---|---|
| IC-01 | The user can export any ARM resource as an ARM template. |
| IC-02 | The user can export any ARM resource as Bicep. |
| IC-03 | The user can export any ARM resource as Terraform with the AzAPI provider. |
| IC-04 | The user can export any hub resource as YAML. |
| IC-05 | The user can copy the Azure CLI command for each action. |

---

## 13. Screens

| Screen | Main content | Requirements |
|---|---|---|
| Fleet list | Fleets, hub type, member count, alerts | FL-01 to FL-02 |
| Fleet overview | Capabilities, hub state, pending gates, active runs | FL-12 to FL-15 |
| Members | Member table, labels, taints, properties | MB-01 to MB-17 |
| Updates | Strategies, runs, auto-upgrade profiles | US, UR, AU |
| Gate inbox | Pending gates and approval requests | GT, SR-04, SR-05 |
| Placements | Placement list, editor, status, snapshots | PL, PB, OV, AP |
| Staged rollouts | Strategies and runs for placements | SR-01 to SR-07 |
| GitOps | Sources, Kustomizations, links to placements | GO-01 to GO-07 |
| Namespaces | Managed namespaces, quotas, policies, roles | MN-01 to MN-14 |
| Identity | Identity binding profiles | IB-01 to IB-11 |
| Networking | Cross-cluster networks, DNS, layer 4 | CN, DN, L4 |
| Access | Role assignments | AC-01 to AC-05 |
| Monitoring | Queries, alerts, events, logs | MO-01 to MO-10 |
| Settings | Preview switches, API versions, theme | Section 9 |

Every screen has a URL. A user can share the URL with another user.

## 14. Data handling

### 14.1 ARM calls

1. Send all ARM calls from the SPA with the user's token.
2. Retry on HTTP 429 and HTTP 5xx. Use the `Retry-After` header when present.
3. Use exponential backoff with a maximum of 4 retries.
4. Follow ARM long-running operations with the `Azure-AsyncOperation` header.
5. Show the operation progress in a notification panel.

### 14.2 Hub cluster calls

1. Send all hub calls through the BFF.
2. Use watch streams for placement status. Send updates to the SPA with server-sent events.
3. Close watch streams when no browser uses them for 60 seconds.
4. Limit each user to 20 open watch streams.
5. Use one namespace for each list or watch of protected resource types.

### 14.3 Caching

1. Cache ARM list results for 30 seconds.
2. Refresh active update runs every 15 seconds.
3. Do not cache secrets.
4. Clear all caches when the user signs out.

## 15. Non-functional requirements

### 15.1 Security

| ID | Requirement |
|---|---|
| SE-01 | The SPA stores tokens in memory or session storage. It does not use local storage for tokens. |
| SE-02 | The SPA sets a strict Content Security Policy. |
| SE-03 | The BFF accepts only tokens for its own audience. |
| SE-04 | The BFF logs the user ID, action, fleet, and result for each write. |
| SE-05 | The BFF does not log tokens or secret values. |
| SE-06 | The app does not show secret values by default. The user must select "Show" for each value. |
| SE-07 | The BFF for a private hub runs in a virtual network that can reach the hub. |
| SE-08 | All traffic uses TLS 1.2 or later. |

### 15.2 Performance

| ID | Requirement |
|---|---|
| PF-01 | The first screen loads in 3 seconds or less on a 10 Mbps connection. |
| PF-02 | The member list shows the first 100 members in 2 seconds or less. |
| PF-03 | The app shows a new placement status within 5 seconds of the change on the hub. |
| PF-04 | The SPA bundle is 500 KB or less after compression, without the YAML editor. |
| PF-05 | The app loads the YAML editor only when the user opens it. |

### 15.3 Reliability

| ID | Requirement |
|---|---|
| RL-01 | The BFF runs at least 2 replicas. |
| RL-02 | The SPA keeps working for ARM screens when the BFF is down. |
| RL-03 | The SPA shows a clear message when the hub cluster is unreachable. |
| RL-04 | Fleet Manager is a regional resource. The app shows the fleet region on every screen. |

### 15.4 Accessibility

| ID | Requirement |
|---|---|
| AX-01 | The app meets WCAG 2.1 level AA. |
| AX-02 | All actions work with a keyboard only. |
| AX-03 | Status does not depend on color only. Each status has an icon and text. |
| AX-04 | The app supports light theme, dark theme, and high contrast. |

### 15.5 Language

1. Write all user text in plain English.
2. Keep all user text in resource files. This allows translation later.
3. Show dates in the user's local time zone. Show the UTC time on hover.

## 16. Errors

1. Show the ARM or Kubernetes error code and message.
2. Add a plain-language explanation for known errors.
3. Add a link to the Microsoft troubleshooting guide.
4. Keep the user's form input after an error.

| Error | Plain-language text |
|---|---|
| `FeatureNotAvailableInCloud` | "Arc member clusters are not available in this Azure cloud." |
| HTTP 403 from the hub | "Your role does not allow this action on the hub cluster." |
| Deny assignment error | "Microsoft manages the hub cluster. You cannot change its Azure settings." |
| Preview API not found | "This preview API version is retired. Update the preview API version in Settings." |

## 17. Testing

1. Write unit tests for all form rules and limits in sections 10 and 11.
2. Write contract tests for each ARM resource type in section 12.
3. Write contract tests for each hub resource kind in section 12.
4. Run end-to-end tests with Playwright against a test fleet.
5. Use one hubless fleet, one public hub fleet, and one private hub fleet for tests.
6. Include one Arc-enabled member in the test fleets.
7. Run tests for each preview feature only when its switch is on.
8. Test the hub access rules in section 8 against a hub cluster.
9. Run an automated accessibility check on each screen.

## 18. Delivery plan

| Phase | Content |
|---|---|
| 1 | Sign-in, fleet lifecycle, members, access control |
| 2 | Update strategies, update runs, gates, auto-upgrade profiles, monitoring |
| 3 | BFF, resource placement, overrides, envelopes, staged rollouts |
| 4 | Managed Fleet Namespaces, cross-cluster networking |
| 5 | Preview features: GitOps, identity bindings, DNS and layer 4 load balancing, annotation placement |
| 6 | Infrastructure as code export, accessibility review, performance review |

## 19. Risks

| Risk | Effect | Action |
|---|---|---|
| Microsoft retires a preview API version. | Preview screens stop working. | Keep API versions in one file. Update them every six months. |
| Microsoft changes a preview feature. | Preview screens show wrong data. | Keep preview code in separate modules. Use contract tests. |
| The hub access rules change on March 1, 2027. | Some hub calls fail. | Follow section 8 from the first release. |
| Microsoft docs disagree on DNS load balancing status. | Users can trust the feature too much. | Mark it as preview until Microsoft clarifies. |
| A fleet has 1,000 members. | Screens become slow. | Use paging, server-side filters, and virtual lists. |

## 20. Sources

All sources are Microsoft Learn pages under `https://learn.microsoft.com/en-us/azure/kubernetes-fleet/`. The pages were read on 2026-12-03.

- `overview`
- `concepts-fleet`, `concepts-choosing-fleet`, `concepts-lifecycle`, `concepts-member-cluster-types`
- `concepts-rbac`, `concepts-preview-api-lifecycle`, `concepts-fleet-arc-integration`, `concepts-member-cluster-labels`
- `concepts-update-orchestration`, `update-orchestration`, `update-automation`, `update-create-update-strategy`
- `update-strategies-gates-approvals`, `update-strategies-gates-scheduled-start`
- `howto-configure-events-for-gates`, `howto-send-email-pending-gate`, `howto-monitor-update-runs`
- `concepts-resource-placement`, `concepts-rollout-strategy`, `concepts-placement-annotation-based`
- `concepts-placement-snapshots`, `concepts-placement-takeover`, `concepts-placement-drift`, `concepts-placement-eviction-disruption`
- `howto-staged-update-run`, `intelligent-resource-placement`, `quickstart-envelope-reserved-resources`
- `use-taints-tolerations`, `howto-use-overrides-customize-resources-placement`, `access-fleet-hub-cluster-kubernetes-api`
- `concepts-gitops-fleet-scale`, `howto-gitops-fleet-flux`, `howto-gitops-fleet-flux-helm`, `howto-gitops-fleet-flux-open-container-artifacts`
- `concepts-fleet-managed-namespace`, `howto-managed-namespaces`, `howto-managed-namespaces-access`
- `concepts-fleet-identity-binding`, `howto-identity-binding-profiles`
- `concepts-multi-cluster-networking-overview`, `concepts-cross-cluster-networking`, `howto-configure-use-cross-cluster-networking`
- `concepts-dns-load-balancing`, `howto-dns-load-balancing`, `concepts-l4-load-balancing`, `l4-load-balancing`
- `howto-use-policy-to-add-clusters-to-fleet`, `faq`
- ARM template reference: `https://learn.microsoft.com/en-us/azure/templates/microsoft.containerservice/fleets`
