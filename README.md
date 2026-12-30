# Sentinel AI Investigation Playbook

An Azure Logic App that investigates each Microsoft Sentinel incident with KQL and Azure OpenAI, then writes the result as incident comments. It is serverless: no AKS, Docker, virtual machine or MCP server is needed.

The playbook only reads data and adds comments. It never disables a user, isolates a device, blocks an IP address or closes an incident.

## What you get on each incident

| Comment | Content |
|---|---|
| 1. Incident definition | What the incident is saying, the analytics rule and its KQL explained, possible harmless causes, and the questions the hunt must answer |
| 2. Root cause analysis | Verdict, confidence, summary, root cause, actions, findings with proof, timeline, indicators, gaps, and AI cost in INR |
| 3. KQL evidence log | Every query, its status and its row count |

## Architecture

```mermaid
flowchart TD
    A[Sentinel incident] --> B[Automation rule starts the Logic App]
    B --> C1[Read alerts]
    B --> C2[Read analytics rule and KQL]
    B --> C3[List workspace tables]
    C1 --> D[AI: define the incident]
    C2 --> D
    C3 --> D
    D --> E[Comment 1: incident definition]
    E --> F[Read real table schemas and one sample row]
    F --> G[AI: write up to 4 KQL queries]
    G --> H{Schema read and query safe?}
    H -- No --> N{More to check?}
    H -- Yes --> I[Run KQL on Log Analytics]
    I --> J{Query worked?}
    J -- No --> K[AI: repair the query and run once more]
    J -- Yes --> L[Save evidence]
    K --> L
    L --> N
    N -- Yes, up to 7 rounds --> F
    N -- No --> O[AI: write the root cause analysis]
    O --> P[Proof check by the playbook, not by AI]
    P --> Q[Comment 2: RCA and AI cost]
    Q --> R[Comment 3: KQL evidence log]
```

### Components

| Component | Purpose |
|---|---|
| Logic App (Consumption) | Runs the workflow |
| System-assigned managed identity | Signs in to Sentinel and Log Analytics without a stored password |
| Microsoft Sentinel connection | Incident trigger and comments |
| Azure Monitor Logs connection | Runs KQL |
| Azure OpenAI deployment | Defines the incident, writes and repairs KQL, writes the report |

### How it limits wrong answers

- **Schema first:** a query is held until the real columns of its tables have been read from the workspace.
- **Query safety check:** a query must have a `TimeGenerated` filter (schema lookups are exempt). Operators such as `externaldata`, `search`, `union *` and cross-workspace calls are blocked.
- **Proof check:** each finding, timeline entry, indicator and root cause must quote a value that exists in the cited result. If it does not, the playbook removes it.
- **Safe default:** if no finding passes, the verdict becomes **Inconclusive**.

The proof check confirms that a value is real. It does not confirm that the AI's conclusion is right, and it does not cover the summary, scope or recommended actions. An analyst must review the report before acting.

## Permissions

### To run the playbook

| Who | Permission | Scope | Set by |
|---|---|---|---|
| Logic App managed identity | **Microsoft Sentinel Responder** | Sentinel workspace | The template, if `assignWorkspaceRole` is `true` |
| Sentinel service account (**Azure Security Insights**) | **Microsoft Sentinel Automation Contributor** | Resource group that holds the Logic App | You, in step 2 |
| Azure OpenAI | API key | Azure OpenAI resource | You, during deployment |

Microsoft Sentinel Responder covers reading incidents, analytics rules and logs, and adding comments. No Microsoft Graph, Defender or Entra ID permission is needed.

### To deploy and use it

| Task | Permission |
|---|---|
| Deploy the template | Contributor on the target resource group |
| Let the template assign the workspace role | Owner or User Access Administrator on the workspace |
| Grant Automation Contributor in step 2 | Owner on the Logic App resource group |
| Create the automation rule | Microsoft Sentinel Contributor |
| Edit the playbook later | Logic App Contributor |
| Run it manually on an incident | Microsoft Sentinel Responder and Microsoft Sentinel Playbook Operator |

## Before you start

1. A Log Analytics workspace with Microsoft Sentinel enabled.
2. An Azure OpenAI or Foundry resource with a chat model deployed. It must support structured outputs (JSON schema) and the `/openai/v1/chat/completions` endpoint. The playbook was built with GPT-4.1. Check the model's retirement date before you choose it.
3. The endpoint, deployment name and API key of that resource.
4. Network access from the Logic App to the Azure OpenAI endpoint. If its firewall is on, allow the outbound IP addresses of Logic Apps in your region.

## Deploy

### Step 1: deploy the template

**Azure portal**

1. Search for **Deploy a custom template**.
2. Select **Build your own template in the editor**, then **Load file**, and choose `azuredeploy.json`.
3. Select **Save**, fill in the parameters, then select **Review + create**.

**Azure CLI (Bash)**

```bash
read -rs -p "Azure OpenAI key: " OPENAI_KEY

az deployment group create \
  --resource-group <logic-app-resource-group> \
  --template-file azuredeploy.json \
  --parameters \
    workspaceName=<sentinel-workspace-name> \
    workspaceResourceGroup=<sentinel-workspace-resource-group> \
    openAiEndpoint=https://<resource>.openai.azure.com \
    openAiDeploymentName=<deployment-name> \
    openAiApiKey="$OPENAI_KEY"

unset OPENAI_KEY
```

### Step 2: allow Sentinel to run the playbook

In Microsoft Sentinel, go to **Settings > Settings > Playbook permissions > Configure permissions**. Select the resource group that holds the Logic App and apply.

### Step 3: test on one incident

Open an incident, select **Run playbook**, and choose this playbook. Wait for the three comments. A new role assignment can take several minutes to work.

### Step 4: create the automation rule

1. In Microsoft Sentinel, go to **Automation > Create > Automation rule**.
2. Set the trigger to **When incident is created**.
3. Start with High and Medium severity to control cost.
4. Add the action **Run playbook** and select this playbook.

## Parameters

| Parameter | Required | Default | Description |
|---|---|---|---|
| `workspaceName` | Yes | | Sentinel workspace name |
| `openAiEndpoint` | Yes | | Resource endpoint only, without `/openai/...` |
| `openAiApiKey` | Yes | | API key, stored as a secure parameter |
| `openAiDeploymentName` | No | `gpt-4.1` | Your deployment name, not always the same as the model name |
| `workspaceResourceGroup` | No | Deployment resource group | Set it if the workspace is in another resource group |
| `workspaceSubscriptionId` | No | Current subscription | Set it if the workspace is in another subscription |
| `assignWorkspaceRole` | No | `true` | `false` if you assign the role by hand |
| `playbookName` | No | `Sentinel-AI-Investigation` | Logic App name |
| `location` | No | Resource group region | Azure region |
| `priceInputUsd` | No | `2.00` | USD per 1 million input tokens |
| `priceCachedUsd` | No | `0.50` | USD per 1 million cached input tokens |
| `priceOutputUsd` | No | `8.00` | USD per 1 million output tokens |
| `usdToInr` | No | `93.70` | Exchange rate |

The default prices are GPT-4.1 Global Standard list prices, and the exchange rate is from 30 December 2026. They do not update by themselves. If you change the model or deployment type, change the prices too.

## Security and privacy

- Incident details, query results and one sample row per table are sent to your Azure OpenAI resource. Check that its region and deployment type meet your data residency rules. Global deployments can process data outside your region.
- The same data appears in the Logic App run history. Limit who can open it.
- The API key is a secure parameter, and the inputs of the AI steps are hidden in the run history. Rotate the key regularly. After rotating, redeploy with the new key.
- Log content can contain text written by an attacker. The prompts tell the AI to treat it as evidence, not as instructions, and the playbook has no response permissions.

## Limits

- Up to 7 hunt rounds with 4 queries each, and up to 100 rows per query. Long results are shortened before they reach the AI.
- The Azure Monitor Logs connection cannot query tables on the Basic or Auxiliary plan.
- Incidents without an analytics rule query, such as some created by Microsoft Defender, are defined from the alert details only.
- Sentinel may simplify the colours and layout of comments.
- The template is for the Azure public cloud.
- The cost table is an estimate for AI tokens only. It is before tax and does not include Logic App or Log Analytics charges.

## Troubleshooting

| Problem | What to check |
|---|---|
| Deployment fails on the role assignment | You need Owner or User Access Administrator on the workspace. Or set `assignWorkspaceRole` to `false` and ask an administrator to assign Microsoft Sentinel Responder to the `managedIdentityObjectId` shown in the outputs |
| The playbook is greyed out in the automation rule | Complete step 2 |
| No comments appear | Open the Logic App run history. For a 403 error, check the managed identity role and wait a few minutes |
| AI step returns 401 | API key is wrong, or key access is disabled on the resource |
| AI step returns 404 | Check the endpoint and the deployment name |
| AI step returns 429 | Raise the tokens-per-minute limit of the deployment |
| "Rule KQL not available" | The incident has no analytics rule query, or the identity cannot read the rule |
| Many queries show `FAILED` | Open the run history and read the error in `Run_KQL` |

## Remove it

Delete the automation rule, then the Logic App and its two connections (`azuresentinel-<playbookName>` and `azuremonitorlogs-<playbookName>`). Finally, remove the role assignment from the workspace.

## Files

| File | Purpose |
|---|---|
| `azuredeploy.json` | ARM template: Logic App, two connections and the workspace role assignment |
| `README.md` | This guide |
