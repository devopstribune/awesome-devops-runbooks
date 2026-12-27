<div align="center">

# 📚 Awesome DevOps Runbooks

**Production runbooks for Kubernetes, SRE and platform teams — incident-first, copy-paste ready.**

[![Stars](https://img.shields.io/github/stars/devopstribune/awesome-devops-runbooks?style=for-the-badge)](https://github.com/devopstribune/awesome-devops-runbooks/stargazers)
[![Forks](https://img.shields.io/github/forks/devopstribune/awesome-devops-runbooks?style=for-the-badge)](https://github.com/devopstribune/awesome-devops-runbooks/forks)
[![Issues](https://img.shields.io/github/issues/devopstribune/awesome-devops-runbooks?style=for-the-badge)](https://github.com/devopstribune/awesome-devops-runbooks/issues)
[![Last commit](https://img.shields.io/github/last-commit/devopstribune/awesome-devops-runbooks?style=for-the-badge)](https://github.com/devopstribune/awesome-devops-runbooks/commits/main)
[![DevOps Tribune](https://img.shields.io/badge/DevOps%20Tribune-read%20more-blue?style=for-the-badge)](https://www.devopstribune.com/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks)

[🚀 Quick Start](#-quick-start) · [🗂️ Runbooks](#-runbooks-by-symptom) · [🔥 Trending](#-trending-on-devops-tribune) · [💬 Discussions](https://github.com/devopstribune/awesome-devops-runbooks/discussions) · [⭐ Star this repo](https://github.com/devopstribune/awesome-devops-runbooks)

[![Watch: DevOps Tribune Is Live](https://img.youtube.com/vi/TkOe-j00IiY/maxresdefault.jpg)](https://youtu.be/TkOe-j00IiY)<br>▶️ **Watch:** [DevOps Tribune Is Live: 144 Kubernetes, SRE & Platform Engineering Runbooks](https://youtu.be/TkOe-j00IiY)

</div>

## 📑 Table of Contents

- [Quick Start](#-quick-start)
- [Runbooks by Symptom](#-runbooks-by-symptom)
- [Incident Checklist](#-incident-checklist)
- [Trending on DevOps Tribune](#-trending-on-devops-tribune)
- [Official Docs](#-official-docs)
- [Explore the Pack](#-explore-the-pack)

## 🚀 Quick Start

```bash
git clone https://github.com/devopstribune/awesome-devops-runbooks.git
cd awesome-devops-runbooks
```

In an incident right now? Start here:

```bash
kubectl get pods -A --field-selector=status.phase!=Running
kubectl get events -A --sort-by=.lastTimestamp | tail -30
```

## 🗂️ Runbooks by Symptom

| Symptom | First checks | Deep dive |
|---|---|---|
| CrashLoopBackOff | Previous logs, exit code, probes | [Troubleshooting guide](https://www.devopstribune.com/articles/kubernetes-crashloopbackoff-troubleshooting/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) |
| ImagePullBackOff | Image name, registry auth, rate limits | [Troubleshooting guide](https://www.devopstribune.com/articles/kubernetes-imagepullbackoff-troubleshooting/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) |
| Pod Pending | Scheduler, PVC, taints, resources | [kubectl cheat sheets](https://github.com/devopstribune/kubectl-cheat-sheets) |
| TLS expiry / renewal | Certificate READY, issuer, challenge | [cert-manager + DigiCert + Traefik](https://www.devopstribune.com/articles/cert-manager-digicert-traefik/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) |
| Slow / overloaded service | Golden signals, load test baseline | [k6 load testing](https://www.devopstribune.com/articles/kubernetes-load-testing-k6/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) |

<details>
<summary><b>🔍 CrashLoopBackOff — expand triage</b></summary>

```bash
kubectl logs <pod> -n <ns> --previous --tail=200
kubectl describe pod <pod> -n <ns>
kubectl top pods -n <ns> --sort-by=memory
```

Check the exit code first: `137` usually means OOMKilled, `1` means the app itself failed. Read previous logs before restarting anything.

</details>

<details>
<summary><b>🔐 TLS renewal — expand checks</b></summary>

```bash
kubectl get certificate,certificaterequest,order,challenge -A
kubectl describe certificate <name> -n <ns>
```

Worked examples live in [cert-manager-examples](https://github.com/devopstribune/cert-manager-examples).

</details>

## ✅ Incident Checklist

- [ ] Confirm the symptom and user impact
- [ ] Check recent deploys, config and certificate changes
- [ ] Mitigate first if users are affected (rollback counts)
- [ ] Verify with a metric or user-visible check
- [ ] Write the postmortem using [runbook-templates](https://github.com/devopstribune/runbook-templates)

## 🔥 Trending on DevOps Tribune

| Article | Why read it |
|---|---|
| [Automated TLS renewal with cert-manager, DigiCert and Traefik](https://www.devopstribune.com/articles/cert-manager-digicert-traefik/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) | Stop certificate outages before they page you |
| [CrashLoopBackOff troubleshooting](https://www.devopstribune.com/articles/kubernetes-crashloopbackoff-troubleshooting/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) | Symptom-first pod triage |
| [Postgres on Kubernetes with CloudNativePG](https://www.devopstribune.com/articles/postgres-on-kubernetes-cloudnativepg/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) | Production database patterns |
| [Golden Signals, RED and USE](https://www.devopstribune.com/articles/golden-signals-red-use-method/?utm_source=github&utm_medium=referral&utm_campaign=awesome-devops-runbooks) | Dashboards that answer questions |

## 📖 Official Docs

- [Kubernetes troubleshooting](https://kubernetes.io/docs/tasks/debug/debug-application/) — official debugging guide
- [kubectl cheat sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/) — every command, one page
- [Google SRE Workbook](https://sre.google/workbook/table-of-contents/) — alerting and incident practice
- [cert-manager documentation](https://cert-manager.io/docs/) — issuers and certificates

## 🧭 Explore the Pack

| Repository | Use it for |
|---|---|
| [runbook-templates](https://github.com/devopstribune/runbook-templates) | Incident, handover and postmortem templates |
| [kubectl-cheat-sheets](https://github.com/devopstribune/kubectl-cheat-sheets) | Commands by symptom |
| [cert-manager-examples](https://github.com/devopstribune/cert-manager-examples) | Issuers, certificates, renewal checks |
| [dt-cli-docs](https://github.com/devopstribune/dt-cli-docs) | DevOps Tribune CLI documentation |
| [dt](https://github.com/devopstribune/dt) | The CLI itself |

---

⭐ **Found this useful? [Star the repo](https://github.com/devopstribune/awesome-devops-runbooks)** so other on-call engineers find it. 💬 Questions and runbook requests belong in [Discussions](https://github.com/devopstribune/awesome-devops-runbooks/discussions); bugs in [Issues](https://github.com/devopstribune/awesome-devops-runbooks/issues). One runbook per PR, tested commands, no marketing.
