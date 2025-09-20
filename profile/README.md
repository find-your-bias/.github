# Find-Your-Bias Org

A full-stack, containerized, Kubernetes-deployed demo that streams live votes, persists them, and adds an AI-powered analysis and conversational “devil’s advocate” experience.

This monorepo (plus companion service folders) demonstrates production-leaning practices: microservices, Ingress, HPAs, NetworkPolicies, security scans in CI, and infra automation.


## Table of Contents
- Project Overview
- Architecture
- Repository Layout
- Services and Endpoints
- Local Development
- Configuration and Environment
- Kubernetes Deployment
- AI Analyzer and Chat
- CI/CD and Security
- Monitoring (Optional)
- Troubleshooting
- Documentation
- End-to-End Flows (All Requests → Responses)


## Project Overview
Users vote “Agree/Disagree” on tweets. Votes stream live to a dashboard. An AI service analyzes recent votes to infer audience bias and then chats with the user by intentionally arguing the opposing viewpoint (devil’s advocate) to encourage critical thinking.

<img width="1670" height="1011" alt="image" src="https://github.com/user-attachments/assets/c23719f4-6c2f-44c9-badb-d360a6c27843" />

<img width="1672" height="1013" alt="image" src="https://github.com/user-attachments/assets/0930a199-99e6-4296-9225-baf14ca177db" />

<img width="1647" height="1011" alt="image" src="https://github.com/user-attachments/assets/07fc67e8-5e5a-4117-964b-4ed58a67af69" />

<img width="1653" height="1013" alt="image" src="https://github.com/user-attachments/assets/b0facb3d-2fe1-4127-bb7c-a5e9dfb27899" />

<img width="1649" height="1013" alt="image" src="https://github.com/user-attachments/assets/53e5238a-0626-4307-b9ca-116c3ba6eeb8" />


## Architecture
- vote-service (Flask): Accepts votes, pushes to Redis.
- Redis (StatefulSet): Queue for votes.
- worker-service (.NET): Consumes from Redis, writes to PostgreSQL.
- PostgreSQL (StatefulSet): Stores votes.
- result-service (Node.js/Express + AngularJS): Displays live votes, proxies AI requests, hosts the chat UI.
- ai-analyzer (Flask + LangChain + AWS Bedrock): Initial bias analysis + conversational chat.
- Ingress: Exposes vote and result UIs.
- NetworkPolicies: Lock down inter-service traffic.
- HPAs: Autoscaling for stateless workloads.

```mermaid
graph TD
    subgraph "User"
        A[Vote UI] --> B(vote-service)
        C[Result UI] --> D(result-service)
    end

    B -.->|push| E[Redis]
    F[worker-service] -.->|pull| E
    F -.->|write| G[(PostgreSQL)]
    D -.->|read| G
    D -.->|proxy| H[ai-analyzer]
    H -.->|LLM| I[AWS Bedrock]
```


## Repository Layout
```
ai-analyzer-microservice/
  ai-analyzer/
    app.py
    Dockerfile
    requirements.txt
  k8s-specifications/
    ai-analyzer-deployment.yaml
    ai-analyzer-hpa.yaml
    ai-analyzer-network-policy.yaml
    ai-analyzer-service.yaml
infra/
  k8s-specifications/
    db-*.yaml
    redis-*.yaml
    ingress-result.yaml
    ingress-vote.yaml
  setup/
    ... bootstrap and examples
result-microservice/
  k8s-specifications/
    result-*.yaml
  result/
    Dockerfile
    server.js
    views/ (AngularJS app + chat UI + styles)
    tests/
vote-microservice/
  k8s-specifications/
    vote-*.yaml
  vote/
    app.py
    Dockerfile
worker-microservice/
  k8s-specifications/
    worker-*.yaml
  worker/
    Dockerfile
    Program.cs
```


## Services and Endpoints
- vote-service
  - Tech: Python/Flask
  - Role: Presents voting UI, enqueues votes to Redis
- worker-service
  - Tech: .NET worker
  - Role: Dequeues from Redis, writes to Postgres
- result-service
  - Tech: Node.js/Express + AngularJS + Socket.io
  - UI Port: 4000 (container)
  - Proxies:
    - GET `/api/analyze` → ai-analyzer `GET /`
    - POST `/api/chat` → ai-analyzer `POST /chat`
  - Health: `GET /health` → 200
- ai-analyzer
  - Tech: Python/Flask + LangChain + Bedrock
  - Endpoints:
    - `GET /` → initial analysis (recent votes window)
    - `POST /chat` → conversational follow-ups (devil’s advocate)


## Local Development
Run each service locally or via Docker. Examples:
- vote (Flask):
  - Python 3.10+; `pip install -r requirements.txt`; `flask run -p 5000`
- result (Node.js):
  - `npm install`; `node server.js` (port 4000)
- worker (.NET):
  - `dotnet run` or Dockerfile
- ai-analyzer (Flask + LangChain):
  - `pip install -r requirements.txt`; `flask run -p 5001`

Note: Full system requires Redis and Postgres running and reachable with the same hostnames as in K8s (`redis`, `db`) or adjust configs accordingly. The setup is optimized for Kubernetes.


## Configuration and Environment
- AI (Bedrock) requires credentials:
  - `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`
  - Or use IAM roles on the runtime (recommended in cloud)
- Database/Redis:
  - In K8s, services are reachable at `db` and `redis` (ClusterIP). Code in this demo uses those defaults.
- Do not commit secrets. Use GitHub Actions secrets / Kubernetes Secrets.


## Kubernetes Deployment
Prereqs: Cluster with Ingress controller, `kubectl` configured. Optional: Helm for monitoring.

1) Core stateful infra (Postgres, Redis):
```
kubectl apply -f infra/k8s-specifications/db-pv.yaml
kubectl apply -f infra/k8s-specifications/db-pvc.yaml
kubectl apply -f infra/k8s-specifications/db-statefulset.yaml
kubectl apply -f infra/k8s-specifications/db-service.yaml

kubectl apply -f infra/k8s-specifications/redis-pv.yaml
kubectl apply -f infra/k8s-specifications/redis-pvc.yaml
kubectl apply -f infra/k8s-specifications/redis-statefulset.yaml
kubectl apply -f infra/k8s-specifications/redis-service.yaml

kubectl apply -f infra/k8s-specifications/db-network-policy.yaml
kubectl apply -f infra/k8s-specifications/redis-network-policy.yaml
```

2) Microservices:
```
kubectl apply -f vote-microservice/k8s-specifications/
kubectl apply -f worker-microservice/k8s-specifications/
kubectl apply -f result-microservice/k8s-specifications/
kubectl apply -f ai-analyzer-microservice/k8s-specifications/
```

3) Ingress:
```
kubectl apply -f infra/k8s-specifications/ingress-vote.yaml
kubectl apply -f infra/k8s-specifications/ingress-result.yaml
```

After deployment:
- Access apps via your Ingress hostnames/paths (see YAMLs). Add host mappings to your OS hosts file if needed.
- result-service proxies AI calls to `http://ai-analyzer:5001` inside the cluster.


## AI Analyzer and Chat
- Initial analysis (`GET /`): returns concise answers for
  1) Overall Bias, 2) Echo Chamber Strength, 3) Key Themes.
- Chat (`POST /chat`) payload:
```json
{
  "question": "your follow-up",
  "history": [
    {"role": "assistant", "content": "<initial analysis>"},
    {"role": "user", "content": "your message so far"}
  ]
}
```
- Notes:
  - The first assistant message in `history` should be the initial analysis.
  - The chat acts as a respectful devil’s advocate, presenting reasoned counter-arguments.


## CI/CD and Security
- GitHub Actions per microservice:
  - Build, lint/tests
  - Security: Trivy SCA, SAST, and OWASP ZAP DAST (continue-on-error)
  - Images tagged with Git SHA; CD updates manifests with the same tag
- Terraform workflows in `infra` for apply/destroy
  - Destroy handles required variables (e.g., dynamic runner token)
- Kubernetes hardening:
  - NetworkPolicies restrict lateral movement
  - HPAs on stateless services
  - Resource requests/limits across Deployments/StatefulSets
  - Ingress controls external access


## Monitoring (Optional)
- kube-prometheus-stack via Helm recommended.
- Prometheus/Grafana exposed via NodePort using custom values to avoid blocking port-forward.
- Check NodePorts with `kubectl get svc -n monitoring` and browse via node IP.


## Troubleshooting
- AI 403/AccessDenied: Ensure Bedrock permissions/region; check ai-analyzer logs.
- Prompt validation errors: `initial_analysis` is injected via `PromptTemplate.partial(...)`. See `ai-analyzer/app.py`.
- Ingress not reachable: Verify controller and DNS/hosts mapping.
- No votes appearing: Ensure worker is running; Redis/DB pods healthy.
- Chat 500s: Confirm result-service sends JSON and review ai-analyzer logs.


## Documentation
See `KUBERNETES_DOCUMENTATION.md` for a detailed explanation of all Kubernetes manifests and best practices.


## End-to-End Flows (All Requests → Responses)

### 1) Vote Submission → DB Persistence → Live Result Update
```mermaid
sequenceDiagram
  participant U as User Browser
  participant ING as Ingress Controller
  participant V as vote-service (Flask)
  participant RQ as Redis (StatefulSet)
  participant W as worker (.NET)
  participant DB as PostgreSQL (StatefulSet)
  participant RS as result-service (Express)
  participant UI as Result UI (AngularJS)

  Note over UI,RS: On page load, UI connects via Socket.io to result-service
  UI->>RS: Socket.io handshake (path /socket.io/)
  RS-->>UI: "message" Welcome + subscribes for scores

  U->>ING: GET https://vote/ (Vote UI)
  ING->>V: Route to vote-service
  V-->>U: HTML/CSS/JS

  U->>ING: POST https://vote/vote { tweetId, choice }
  ING->>V: POST /vote
  V->>RQ: LPUSH votes

  W->>RQ: BRPOP votes
  RQ-->>W: vote payload
  W->>DB: INSERT vote row

  loop every 1s
    RS->>DB: SELECT recent votes (last 10 min)
    DB-->>RS: rows
    RS-->>UI: socket.io event "scores" with JSON votes
  end

  UI->>UI: Render updated table and totals
```

### 2) AI Initial Analysis (Result UI → Proxy → AI → DB → LLM → Back)
```mermaid
sequenceDiagram
  participant UI as Result UI (AngularJS)
  participant RS as result-service (Express)
  participant AA as ai-analyzer (Flask + LangChain)
  participant DB as PostgreSQL
  participant LLM as AWS Bedrock (Claude 3 Sonnet)

  UI->>RS: GET /api/analyze
  RS->>AA: GET http://ai-analyzer:5001/
  AA->>DB: SELECT tweet,vote (recent 10 min)
  DB-->>AA: rows
  AA->>LLM: PromptTemplate(formatted_votes) via ChatBedrock
  LLM-->>AA: analysis text
  AA-->>RS: { analysis }
  RS-->>UI: { analysis }
  UI->>UI: Show analysis and seed history with assistant message
```

### 3) Conversational Chat (Devil’s Advocate)
```mermaid
sequenceDiagram
  participant UI as Result UI (AngularJS)
  participant RS as result-service (Express)
  participant AA as ai-analyzer (Flask + LangChain)
  participant LLM as AWS Bedrock (Claude 3 Sonnet)

  UI->>RS: POST /api/chat { question, history }
  RS->>AA: POST /chat
  AA->>AA: Extract initial_analysis = history[0].content (assistant)
  AA->>AA: Seed ConversationBufferMemory with history[1:]
  AA->>LLM: Prompt (devil's advocate) with partial(initial_analysis) + history + input
  LLM-->>AA: assistant response
  AA-->>RS: { response }
  RS-->>UI: { response }
  UI->>UI: Append assistant message to chat window and auto-scroll
```

### 4) Health and Ops (selected)
- result-service: `GET /health` → `200 OK`
- Ingress: routes external HTTP(S) to vote/result services
- NetworkPolicies: restrict who can talk to DB/Redis/ai-analyzer
- HPAs: autoscale stateless services based on CPU
