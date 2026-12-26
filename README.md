---
title: CloudOps Simulator
emoji: ☁️
colorFrom: blue
colorTo: green
sdk: docker
app_file: app.py
pinned: false
---

# CloudOps Environment v4

An **OpenEnv-compliant** simulation environment built for evaluating AI agents on multi-step DevOps tasks — provisioning storage, deploying compute, and applying IAM policies inside a sandboxed environment.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-containerized-2496ED?style=flat-square&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-2ea043?style=flat-square)

---

## Mentor Access Links

- [Interactive API Docs (Swagger UI)](https://rmadhadik-cloudops-eval-v4.hf.space/docs)
- [Current Environment State (JSON)](https://rmadhadik-cloudops-eval-v4.hf.space/state)

## Action Space

| Action | Description |
| :--- | :--- |
| `create_bucket` | Provision S3-style storage |
| `provision_ec2` | Deploy a virtual server instance |
| `add_policy` | Apply IAM security configurations |

## Running with Docker

```bash
docker build -t cloudops-sim .
docker run -p 7860:7860 cloudops-sim
```

## License

Licensed under the [MIT License](LICENSE).
