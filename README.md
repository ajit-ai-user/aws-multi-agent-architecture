# Multi-agent architecture on AWS (LangGraph + Java/.NET)

A reference design for a multi-agent service on AWS. Agents are built with LangGraph and hosted on Amazon Bedrock AgentCore. Java or .NET apps can call the agents, give them tools, or run their own agents.

Full visual diagram: [docs/architecture.html](docs/architecture.html) (live: https://ajit-ai-user.github.io/aws-multi-agent-architecture/docs/architecture.html)

## Diagram

```mermaid
flowchart TB
  U([Web or mobile UI]) --> EDGE
  JA([Java or .NET app]) --> EDGE

  subgraph AWS["AWS Region"]
    EDGE[CloudFront + WAF] --> APIGW[API Gateway]
    COG[Cognito] -.JWT.-> APIGW
    APIGW --> RT

    subgraph AC["Amazon Bedrock AgentCore"]
      subgraph RT["AgentCore Runtime - LangGraph graph"]
        SUP{{Supervisor agent}}
        SUP --> R[Research agent]
        SUP --> D[Data agent]
        SUP --> A[Action agent]
        SUP --> C[Code agent]
      end
      GWY[AgentCore Gateway - MCP tools]
      MEM[AgentCore Memory]
      IDN[AgentCore Identity]
      CI[Code Interpreter]
      BR[Browser tool]
      OBS[AgentCore Observability]
    end

    subgraph JV["Java and .NET on EKS or ECS Fargate"]
      JAG[Java agent - LangGraph4j or Spring AI]
      NAG[.NET agent - Semantic Kernel]
      BIZ[Business APIs]
    end

    subgraph DATA["Models and data"]
      BED[Bedrock models - Claude, Nova, Llama]
      GR[Bedrock Guardrails]
      KB[Knowledge Bases - S3 Vectors or OpenSearch]
      DDB[(DynamoDB - LangGraph checkpoints)]
      PG[(Aurora PostgreSQL - pgvector)]
    end

    R --> KB
    D --> PG
    A --> GWY
    C --> CI
    GWY --> BIZ
    SUP <-.A2A.-> JAG
    SUP <-.A2A.-> NAG
    RT --> BED
    BED --> GR
    RT --> DDB
    RT --> MEM
    GWY --> IDN
    RT --> OBS

    SF[Step Functions]
    EB[EventBridge + SQS]
    S3[(S3)]
    SM[Secrets Manager + KMS]
    CW[CloudWatch + X-Ray]
    ECR[ECR + CodePipeline]
  end
```

## One request, step by step

1. User calls API Gateway with a Cognito JWT.
2. API Gateway invokes the LangGraph graph on AgentCore Runtime.
3. The Supervisor agent plans and routes to specialist agents.
4. Agents call Bedrock models, Knowledge Bases and MCP tools via AgentCore Gateway.
5. AgentCore Gateway calls your Java or .NET business APIs.
6. Graph state is saved to DynamoDB after each step. AgentCore Memory keeps chat and user facts.
7. The Supervisor merges results and streams the answer back.

## How Java or .NET fits

LangGraph is a Python and JavaScript library.

| Way | How | Use when |
|---|---|---|
| Java/.NET as tools | AgentCore Gateway exposes your APIs as MCP tools | Business logic stays in Java/.NET (best default) |
| Java agents | LangGraph4j or Spring AI on EKS, talk by A2A | Team wants agents in Java |
| .NET agents | Semantic Kernel on ECS/EKS, talk by A2A | Team is .NET first |
| Java/.NET as caller | App calls AgentCore Runtime via AWS SDK | App only needs answers |

## Parts and jobs

| Part | Job |
|---|---|
| CloudFront + WAF | Edge entry, bot and attack filtering |
| API Gateway | Public API, throttling, streaming |
| Cognito | User sign-in, JWT |
| AgentCore Runtime | Serverless host for LangGraph agents, one session per user |
| Supervisor agent | Splits the task, routes, joins results |
| Specialist agents | Research (RAG), data (SQL), action (APIs), code |
| AgentCore Gateway | Turns REST APIs and Lambda into MCP tools |
| AgentCore Memory | Short and long term memory |
| AgentCore Identity | OAuth for agents to reach outside tools |
| Code Interpreter / Browser | Sandboxed code and web tasks |
| AgentCore Observability | Traces for each agent step |
| Bedrock models + Guardrails | Models plus safety filters |
| Knowledge Bases | Document search (RAG) |
| DynamoDB | LangGraph checkpoints, so runs can resume |
| Aurora PostgreSQL | App data, pgvector |
| Step Functions, EventBridge, SQS | Long and async agent jobs |
| S3 | Files and outputs |
| Secrets Manager + KMS | Keys and encryption |
| CloudWatch + X-Ray | Logs, cost and traces |
| ECR + CodePipeline | Images and CI/CD |

## Security and cost notes

- Give each agent least-privilege IAM, mostly through AgentCore Gateway tools.
- Put Guardrails on every model call.
- Add a human approval step in the graph before actions that change data.
- Set Bedrock spend alarms. Multi-agent runs make many model calls.