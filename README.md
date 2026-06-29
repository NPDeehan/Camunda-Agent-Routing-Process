# Camunda Agent Routing Process

A Camunda 8 BPMN process that acts as a Slack-based routing agent. Users mention the bot in Slack, and it discovers other AI agents deployed on the same cluster (identified by a naming convention in their version tag), then routes the user to the right one and handles all Slack communication on their behalf.

![Process Model](img/processModel.png)

---

## How it works

1. A user **@mentions** the bot in a Slack channel.
2. The bot immediately adds a 👀 reaction to acknowledge the message, then gets a Camunda API token.
3. An **AI agent** (powered by Claude via AWS Bedrock) takes over. It has three tools available:
   - **Find Available Bots** — queries the Camunda REST API for deployed processes whose version tag contains `AGENT`.
   - **Send Message to User** — posts a message in the Slack thread (blocking — waits up to 10 minutes for a reply before timing out).
   - **Call Bot** — triggers the chosen agent process as a child process instance, passing along the Slack thread context so the child can also communicate with the user.
4. Once the routing agent has finished, a ✅ reaction is added to the original message.

### Agent discovery convention

Any process deployed to the cluster is treated as a discoverable agent if its **version tag contains the string `AGENT`** (case-sensitive). The routing agent queries the Camunda v2 process-definitions API, filters for latest-version processes, and presents the matching ones to the user.

### Slack thread as the communication channel

All back-and-forth between the user and the routing agent (and any agents it calls) happens inside a single Slack thread. The routing agent uses the thread's timestamp (`thread_ts`) as a correlation key to route incoming Slack messages back to the right process instance.

Child agents that need to communicate with the user do so by publishing a `MESSAGE_FOR_USER` BPMN message, which is caught by a non-interrupting boundary event on the Call Activity in the routing agent. The child's message is then posted to Slack, and the reply is forwarded back to the child.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Camunda 8 SaaS cluster (8.9+) | Tested on `8.9.0` |
| AWS account with Bedrock access | Claude Sonnet 4.6 model enabled in your region |
| Slack workspace with admin access | To create and configure a Slack app |
| Camunda Web Modeler or Modeler desktop | To deploy the BPMN file |

---

## Setup

### 1. Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and click **Create New App → From scratch**.
2. Give it a name (e.g. *Camunda Routing Bot*) and choose your workspace.

**OAuth & Permissions — Bot Token Scopes:**

| Scope | Purpose |
|---|---|
| `app_mentions:read` | Receive mentions |
| `chat:write` | Post messages |
| `reactions:write` | Add emoji reactions |
| `channels:history` | Read thread replies |
| `groups:history` | Read thread replies in private channels |

3. Install the app to your workspace and copy the **Bot User OAuth Token** (starts with `xoxb-`). This becomes `SLACK_WELCOME_OATH_TOKEN`.
4. Under **Basic Information → App Credentials**, copy the **Signing Secret**. This becomes `SLACK_WELCOME_SIGINING_SECRET`.

**Event Subscriptions:**

You will need to provide the Slack webhook URL from your Camunda connector. This URL is available in Camunda Operate after you deploy the process — it looks like:

```
https://<region>.connectors.camunda.io/<cluster-id>/inbound/b03b7b8c-3bd8-4d3b-bd8b-937b12bd3354
```

> The context ID `b03b7b8c-3bd8-4d3b-bd8b-937b12bd3354` is hardcoded in the BPMN. If you need to change it, open the process in Camunda Modeler, click the start event, and update the `inbound.context` property on both the start event and the intermediate catch event inside the sub-process. Both must share the same context value.

Under **Event Subscriptions**:
- Enable Events and enter the webhook URL above.
- Subscribe to **Bot Events**: `app_mention`, `message.channels`, `message.groups`.

> Slack will send a `url_verification` challenge when you first save. The connector handles this automatically via the `verificationExpression` in the process.

---

### 2. Enable AWS Bedrock

1. In the AWS Console, go to **Amazon Bedrock → Model access** in your chosen region.
2. Request access to **Anthropic Claude Sonnet** (model ID `us.anthropic.claude-sonnet-4-6`).
3. Create an **IAM user or role** with the `AmazonBedrockFullAccess` policy (or a least-privilege policy allowing `bedrock:InvokeModel`).
4. Note the **Access Key ID** (`AWS_ACCESS_KEY`) and **Secret Access Key** (`AWS_SECRET_KEY`).

---

### 3. Create a Camunda API Client

The routing agent calls the Camunda v2 REST API at runtime to discover other deployed processes. You need an M2M client for this.

1. In the Camunda Console, go to your cluster → **API → Create new client**.
2. Give it a name and ensure it has the **Zeebe** scope (read access to process definitions is sufficient).
3. Copy the **Client ID** (`ROUTE_AGENT_CLIENT`) and **Client Secret** (`ROUTE_AGENT_SECRET`).
4. Note your **cluster ID** (`ROUTE_AGENT_CLUSTER`) and **region** (`ROUTE_AGENT_REGION`) — for example:
   - Region: `bru-2`
   - Cluster ID: `abc12345-xxxx-xxxx-xxxx-xxxxxxxxxxxx`

These are used to construct the API URL:
```
https://<ROUTE_AGENT_REGION>.zeebe.camunda.io/<ROUTE_AGENT_CLUSTER>/v2/process-definitions/search
```

---

### 4. Configure Camunda Secrets

In the Camunda Console, go to your cluster → **Connectors → Secrets** and add the following:

| Secret name | Value |
|---|---|
| `SLACK_WELCOME_OATH_TOKEN` | Slack bot OAuth token (`xoxb-...`) |
| `SLACK_WELCOME_SIGINING_SECRET` | Slack app signing secret |
| `AWS_REGION` | AWS region (e.g. `us-east-1`) |
| `AWS_ACCESS_KEY` | AWS IAM access key |
| `AWS_SECRET_KEY` | AWS IAM secret key |
| `ROUTE_AGENT_REGION` | Camunda cluster region (e.g. `bru-2`) |
| `ROUTE_AGENT_CLUSTER` | Camunda cluster ID |
| `ROUTE_AGENT_CLIENT` | Camunda API client ID |
| `ROUTE_AGENT_SECRET` | Camunda API client secret |

---

### 5. Deploy the process

1. Open `Agent Routing Process.bpmn` in Camunda Web Modeler or the desktop Modeler.
2. Connect to your Camunda 8 SaaS cluster.
3. Click **Deploy**.

Once deployed, the inbound Slack connector will be active. Go to **Camunda Operate → Connectors** to find the webhook URL, then complete the Slack Event Subscriptions step above if you haven't already.

---

### 6. Invite the bot to a Slack channel

In Slack, go to the channel where users will interact with the routing bot and run:

```
/invite @<your-bot-name>
```

---

## Making your own agents routable

For the routing agent to discover and offer your process to users, your process must:

1. Have the string **`AGENT`** somewhere in its **version tag** (set this in Camunda Modeler under the process properties panel → **Version tag**).
2. Accept a `slackRequest` input variable (an object with `senderId`, `channelId`, `threadTs`, `text`) and a `question` input variable (the user's initial request).
3. Be deployed to the **same Camunda cluster** as the routing agent.

### Communicating with the user from a child agent

Child agents can post messages to the user's Slack thread by publishing a BPMN message named `MESSAGE_FOR_USER` with `slackRequest.threadTs` as the correlation key:

```
Message name:       MESSAGE_FOR_USER
Correlation key:    =slackRequest.threadTs
Variables:          { "TextToBeSent": "<your message here>" }
```

The routing agent's boundary event will catch this, post the text to Slack, wait for the user's reply (up to 10 minutes), and publish a `SendResponse` message back with the user's reply in `responseToQuestion.followUpText`.

---

## Process architecture reference

```
[Slack @mention]
      │
      ▼
[Add 👀 reaction]
      │
      ▼
[Get OAuth token from Camunda auth]
      │
      ▼
┌─────────────────────────────────────────────────────┐
│  Ad-hoc sub-process: Camunda Routing Bot (AI Agent) │
│                                                     │
│  Tools available to the AI:                         │
│  ┌─────────────────────────────────────────────┐    │
│  │ Find Available Bots                         │    │
│  │  → calls Camunda REST API                   │    │
│  │  → returns list of processes tagged AGENT   │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │ Send Message to User                        │    │
│  │  → posts to Slack thread                    │    │
│  │  → waits up to 10 min for reply             │    │
│  │  → returns reply text to AI                 │    │
│  └─────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────┐    │
│  │ Call Bot                                    │    │
│  │  → triggers target process as child         │    │
│  │  → passes slackRequest + user question      │    │
│  │  → child can message user via MESSAGE_FOR_USER│  │
│  └─────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────┘
      │
      ▼
[Add ✅ reaction (compensation)]
```

---

## Troubleshooting

**Slack webhook is not receiving events**
- Check that your Slack app is subscribed to the correct event types (`app_mention`, `message.channels`).
- Verify the webhook URL in Slack Event Subscriptions matches the URL shown in Camunda Operate for the process's inbound connector.
- Make sure the `SLACK_WELCOME_SIGINING_SECRET` secret is correct — signature verification failures are silent.

**No agents appear in the list**
- Confirm that the processes you expect to be listed have the string `AGENT` in their version tag (check in Camunda Operate → Process definitions).
- Verify the `ROUTE_AGENT_REGION`, `ROUTE_AGENT_CLUSTER`, `ROUTE_AGENT_CLIENT`, and `ROUTE_AGENT_SECRET` secrets are correct and that the API client has the Zeebe scope.

**AI agent does not respond**
- Check that the Bedrock model (`us.anthropic.claude-sonnet-4-6`) is enabled in your AWS region.
- Verify the `AWS_REGION`, `AWS_ACCESS_KEY`, and `AWS_SECRET_KEY` secrets are correct.
- Look at the job in Camunda Operate — if the `aiagent-job-worker` job is in a failed state, the error message will show the Bedrock API error.

**Process times out waiting for user reply**
- The wait timer is set to 10 minutes (`PT10M`). If no reply arrives, the agent receives a system message `"Waited for 5 mins, but there's no response."` and continues.
- Make sure the Slack bot is properly invited to the channel so it can receive thread replies.
