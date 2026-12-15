# Cleanup

Tear down everything the workshop installed. Run this when you're done.

[010](010-create-an-agent.md), [030](030-oauth-models-mcp-agents.md), [040](040-policy-enforcement.md), and [050](050-evaluations.md) each have their own Cleanup section, which removes that lab's objects and returns the cluster to the post-baseline state. This lab tears down the baseline itself: the kagent and Substrate Helm releases from [002](002-install.md), the database, the pool Secrets, the trust bundles, and the namespaces.

[001](001-where-it-works.md) and [020](020-access-control.md) create nothing.

> **Run 050's, 010's, 040's, and 030's cleanups first** if you ran those labs. Deleting the CRD release first leaves those objects behind without a controller.

## Recommended Order

1. [050 Cleanup](050-evaluations.md#cleanup), if you ran that lab. Its agents can run on 010's Harness, so run it before 010's.
2. [010 Cleanup](010-create-an-agent.md#cleanup), if you ran that lab.
3. [040 Cleanup](040-policy-enforcement.md#cleanup), if you ran that lab. It uses 030's Keycloak, so run it before 030's.
4. [030 Cleanup](030-oauth-models-mcp-agents.md#cleanup), if you ran that lab.
5. This lab. Uninstall Helm in reverse install order, then delete the namespaces and the cluster-scoped trust bundles, then the local files.

## 1. Remove the Objects from 050

The agents go first, then the models and the MCP server they use, then the broken workload:

```bash
kubectl delete agent eval-helper cluster-helper -n kagent --ignore-not-found
kubectl delete remotemcpserver kagent-evals -n kagent --ignore-not-found
kubectl delete modelconfig gpt-62-sol gpt-41-mini eval-judge -n kagent --ignore-not-found
kubectl delete pod evals-lab-model-check -n kagent --ignore-not-found
kubectl delete namespace evals-lab --ignore-not-found
```

The eval set, the configurations, and the runs live in kagent's PostgreSQL and ClickHouse. They go with the `kagent` namespace in step 6.

## 2. Remove the Agent from 010

```bash
kubectl delete agent assistant -n kagent --ignore-not-found
kubectl delete harness kagent -n kagent --ignore-not-found
kubectl delete agenttemplate assistant -n kagent --ignore-not-found
```

If you added the Cloud Storage IAM bindings in 010, remove them with that lab's cleanup before you drop the local shell variables.

## 3. Remove the Objects from 040

The agent, its model, and the egress grant go first. Then the RBAC policies, user grants before the admin grant:

```bash
kubectl delete agent policy-assistant -n kagent --ignore-not-found
kubectl delete agenttemplate policy-assistant -n kagent --ignore-not-found
kubectl delete harness kagent-policy -n kagent --ignore-not-found
kubectl delete modelconfig policy-gateway-model -n kagent --ignore-not-found
kubectl delete egresspolicy policy-demo-target -n kagent --ignore-not-found
kubectl delete enterprisekagentrbacpolicy policy-lab-viewers policy-lab-writers -n kagent --ignore-not-found
kubectl delete enterprisekagentrbacpolicy policy-lab-admins -n kagent --ignore-not-found
```

Delete the gateway objects while their controller still runs, then the controller, its CRDs, and the lab namespaces:

```bash
kubectl delete enterpriseagentgatewaypolicy policy-llm-guard -n agentgateway-system --ignore-not-found
kubectl delete httproute policy-llm-openai -n agentgateway-system --ignore-not-found
kubectl delete enterpriseagentgatewaybackend policy-llm-openai -n agentgateway-system --ignore-not-found
kubectl delete gateway policy-llm -n agentgateway-system --ignore-not-found
kubectl delete enterpriseagentgatewayparameters policy-llm -n agentgateway-system --ignore-not-found

helm uninstall enterprise-agentgateway -n agentgateway-system --wait 2>/dev/null || true
helm uninstall enterprise-agentgateway-crds -n agentgateway-system --wait 2>/dev/null || true
kubectl delete namespace agentgateway-system policy-demo --ignore-not-found
```

The Keycloak users and groups from 040 go with the `keycloak` namespace in step 4. The Gateway API CRDs stay. Remove them only if you installed them in 040 and nothing else in the cluster uses them:

```bash
kubectl delete -f https://github.com/kubernetes-sigs/gateway-api/releases/download/${GATEWAY_API_VERSION:-v1.6.1}/standard-install.yaml
```

## 4. Remove the Objects from 030

The agents, models, and MCP servers go first, while their controller still runs:

```bash
kubectl delete agent jwt-assistant passthrough-assistant -n kagent --ignore-not-found
kubectl delete agenttemplate jwt-assistant passthrough-assistant -n kagent --ignore-not-found
kubectl delete harness kagent-oauth -n kagent --ignore-not-found
kubectl delete modelconfig openai-actor-jwt openai-user-token -n kagent --ignore-not-found
kubectl delete remotemcpserver everything-actor-jwt everything-user-token -n kagent --ignore-not-found
```

Keycloak and agentgateway live in their own namespaces:

```bash
kubectl delete namespace keycloak agentgateway --ignore-not-found
```

The egress trust patch, the `lab-upstream-ca` ConfigMap, and the OIDC Secret go with the Substrate and kagent namespaces in steps 5 and 6. If you added the Keycloak line to `/etc/hosts` in 030, remove it:

```bash
sudo sed -i.bak '/keycloak.keycloak.svc.cluster.local/d' /etc/hosts
```

## 5. Uninstall the Helm Releases

Uninstall kagent before Substrate, and each chart before its CRDs.

```bash
helm uninstall kagent -n kagent --wait 2>/dev/null || true
helm uninstall substrate -n ate-system --wait 2>/dev/null || true
helm uninstall substrate-podcert -n podcertificate-controller-system --wait 2>/dev/null || true
helm uninstall kagent-crds -n kagent --wait 2>/dev/null || true
helm uninstall substrate-crds -n ate-system --wait 2>/dev/null || true
```

Uninstalling a CRD release deletes its CRDs, and every remaining object of those kinds with them.

## 6. Delete the Namespaces

Helm uninstall does not delete the namespaces. These live in them and go with them:

- the PostgreSQL deployment, its volume, and the four connection-string Secrets from [002 step 8](002-install.md#8-deploy-postgresql)
- the license and provider Secrets from step 9, and the optional OIDC Secret
- the pool Secrets (`service-dns-ca-pool`, `postgres-ca-pool`, `pod-identity-ca-pool`, `actor-id-jwt-pool`, `actor-id-ca-pool`, `egress-mitm-ca-pool`), `actor-id-ca-certs`, and `ate-api-authentication`

```bash
kubectl delete namespace kagent ate-system podcertificate-controller-system --ignore-not-found --wait=false
kubectl wait --for=delete namespace/kagent namespace/ate-system namespace/podcertificate-controller-system --timeout=300s
```

## 7. Delete the Trust Bundles

The pod-certificate controller publishes its CA roots as cluster-scoped `ClusterTrustBundle` objects. They outlive the namespaces. Leave them behind and a reinstall's new pools are distrusted by pods that still read the old bundles, so delete them:

```bash
kubectl get clustertrustbundles -o name | grep 'ate\.dev' | while read -r bundle; do kubectl delete "$bundle"; done
```

Only the bundles whose names contain `ate.dev` belong to Substrate (`egress-mitm.ate.dev`, `podidentity.podcert.ate.dev`, `postgres.podcert.ate.dev`, `servicedns.podcert.ate.dev`). Leave the others; Kubernetes manages them.

## 8. Remove Local Files

These are the files [002](002-install.md) writes into the working directory:

```bash
rm -f kubectl-ate actor-id-ca.crt postgres.yaml kagent-setup.sql substrate-setup.sql substrate-values.yaml kagent-values.yaml
```

And the files [030](030-oauth-models-mcp-agents.md) writes. `lab-ca.key` and `agentgateway.key` are private keys:

```bash
rm -f kagent-oauth-values.yaml substrate-oauth-values.yaml kagent-realm.json.tmpl \
  lab-ca.key lab-ca.crt lab-ca.srl agentgateway.key agentgateway.csr agentgateway.crt agentgateway.ext
```

No other file holds a key: the license, provider, and OIDC values went straight into Secrets. Clear them from the shell:

```bash
unset KAGENT_LICENSE_KEY AGENTGATEWAY_LICENSE_KEY OPENAI_API_KEY ANTHROPIC_API_KEY OIDC_CLIENT_SECRET
unset DEMO_USER DEMO_PASSWORD KEYCLOAK_ADMIN_PASSWORD TOKEN
unset POLICY_PASSWORD AGW_VERSION GATEWAY_API_VERSION T_ADMIN T_WRITER T_READER T_NOROLE T_ALICE
unset AGENT HARNESS
```

## What's Gone

| Component | Removed by |
|---|---|
| 050's agents, ModelConfigs, RemoteMCPServer, and `evals-lab` namespace | Step 1 |
| `Agent` / `Harness` / `AgentTemplate` from 010 | Step 2 |
| 040's agent, ModelConfig, EgressPolicy, RBAC policies, Enterprise agentgateway releases and gateway objects, `agentgateway-system` and `policy-demo` namespaces | Step 3 |
| 030's agents, ModelConfigs, RemoteMCPServers, Keycloak, agentgateway, and `/etc/hosts` line | Step 4 |
| `kagent`, `substrate`, `substrate-podcert`, `kagent-crds`, `substrate-crds` releases, and their CRDs | Step 5 |
| PostgreSQL and its data, 050's eval sets, configurations and runs, all Secrets, pools, authentication ConfigMap, 030's egress trust patch | Step 6 |
| Substrate's `ClusterTrustBundle` objects | Step 7 |
| `kubectl-ate`, the downloaded manifest and setup scripts, the values files, 030's CA and certificate files | Step 8 |

## Next

To rebuild the baseline, start again at [001](001-where-it-works.md).
