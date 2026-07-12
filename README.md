# OmniLabel Examples

Official example projects for the OmniLabel AI Data Infrastructure Platform.

Learn how to integrate OmniLabel into your applications using Python, JavaScript, Node.js, React, Next.js, FastAPI, and REST APIs.

---

## Available Examples

- Python SDK
- JavaScript SDK
- Node.js
- TypeScript
- React
- Next.js
- Express.js
- FastAPI
- REST API (cURL)
- Webhooks

---

# Python

```python
from omnilabel import OmniLabel

client = OmniLabel(
    api_key="YOUR_API_KEY"
)

projects = client.projects.list()

print(projects)
```

---

# JavaScript

```javascript
import { OmniLabel } from "@omnilabel/sdk";

const client = new OmniLabel({
  apiKey: "YOUR_API_KEY"
});

const projects = await client.projects.list();

console.log(projects);
```

---

# Node.js

```javascript
const { OmniLabel } = require("@omnilabel/sdk");

const client = new OmniLabel({
    apiKey: process.env.OMNILABEL_API_KEY
});

const datasets = await client.datasets.list();
```

---

# React

```javascript
import { OmniLabel } from "@omnilabel/sdk";

const client = new OmniLabel({
    apiKey: process.env.REACT_APP_API_KEY
});
```

---

# Next.js

```javascript
import { OmniLabel } from "@omnilabel/sdk";

const client = new OmniLabel({
    apiKey: process.env.OMNILABEL_API_KEY
});
```

---

# REST API

```bash
curl https://api.omnilabel.tech/v1/projects \
-H "Authorization: Bearer YOUR_API_KEY"
```

---

# Create Dataset

```javascript
await client.datasets.create({
    name: "Medical Images"
});
```

---

# Submit Annotation Task

```javascript
await client.tasks.create({
    pipeline: "medical-annotation",
    dataset_id: "dataset_id"
});
```

---

# Check Status

```javascript
await client.tasks.status(task.id);
```

---

# Download Results

```javascript
await client.tasks.download(task.id);
```

---

# Supported Pipelines

- Medical Annotation
- LiDAR 3D Annotation
- Geospatial Annotation
- Robotics Teleoperation
- Motion Capture Annotation
- Scene Reconstruction 3D
- Sensor Fusion
- LLM Evaluation & AI Safety
- Audio & Speech Annotation
- OmniLabel Platform APIs

---

## Coming Soon

- Docker Examples
- Kubernetes Deployment
- LangChain Integration
- CrewAI Integration
- OpenAI Integration
- Claude Integration
- MCP Server Integration
- Vercel AI SDK
- n8n Automation
- Zapier Automation

---

## License

Apache 2.0