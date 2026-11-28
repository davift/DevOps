# SCS_4004_11 DevOps Tools and Application

Student: Davi Torres

- Final Assignment:
  - Use a 4-step model for maturity assessment and discuss each phase and tools used.
  - Develop and list your own maturity level assessment criteria for your organizational assessment.
  - Include benefits and challenges.
  - Provide recommendations.
  - No more than 3 pages (1500 words max, 12px font, single-spaced). Due in Week 12 (25%).

## Final Paper: DevOps Maturity Assessment

The assessed system is the Student Profile System, which we deployed in the SCS 4004 labs, and the lab environment is treated as a small product organization. Across the lab modules, this organization took the app from a static HTML page to a PostgreSQL-backed service deployed with Ansible and Terraform, autoscaled on Kubernetes, and monitored with Prometheus and Grafana. Each DevOps phase is rated on the four-step CMMI model from Week 1.

I assessed each phase against five original criteria:

- Tooling
  - A fit-for-purpose tool is used for the phase.
- Repeatability
  - Steps are codified or documented, so anyone can rerun them with the same result.
- Automation
  - The phase runs unattended from one trigger (commit, merge, or single command).
- Gates
  - Automated checks and controls stop a defective change from moving on.
- Feedback
  - Measurements against a target drive automatic responses and improvement.

The four levels, what each means, and the criteria met:

- Initial
  - Knows what it is, but hasn't done any of it.
    - Criteria met: none.
- Managed
  - A level of project management has been achieved.
    - Criteria met: 1–2.
- Defined
  - More proactive than reactive.
    - Criteria met: 3–4.
- Optimizing
  - Stable and flexible, allowing agility and innovation.
    - Criteria met: 5.

Each phase is credited with the highest level it demonstrated and appeared to sustain, as if that were the process used by the organization's DevOps team.

### Phase-by-Phase Assessment

| Phase | Tools used in the labs | Level | Comments |
|---|---|---|---|
| **Plan** | Trello, Kanban (studied, not adopted) | 1 | Lab guides served as the backlog: no board, prioritization of stories, acceptance criteria, or retrospectives. |
| **Code** | Multipass, VS Code, GitHub | 2 | Mostly conventional commits were used. No branch protection or pull request enforcement. The Jenkinsfile was committed straight to `main`, and no review, lint, or CI check ran before merges. |
| **Build** | npm, Docker | 3 | `package.json` and a Dockerfile defined the build, with no advanced tests integrated into it. A dependency or image scanner would likely have flagged the end-of-life Node.js 20 runtime, and an AI code reviewer could have pointed out that images were never pushed to a registry. |
| **Test** | Mocha & Chai, health checks | 3 | In the lab, a unit test failed the pipeline on a deliberately invalid email. But there were no integration tests or load-test criteria, so defects could easily go undetected. |
| **Release** | GitHub, Jenkins + webhook | 3 | A webhook-triggered, gated pipeline logged each build number and commit. Due to the lab's simplicity, builds were not promoted through environments, and there were no approvals or rollback plan. |
| **Deploy** | Ansible and Ansible Vault, Terraform, Docker Compose, GCP | 4 | Declarative automation created the node's network and volume and deployed the full stack, and it even waited for a healthy database. But it was manually triggered (not event-driven), and Terraform state was kept local (even for GCP). |
| **Operate** | Kubernetes (Minikube, kubectl, metrics-server) | 4 | Replicas, CPU limits, and readiness probes are declared. Then, a deleted pod was replaced automatically, and an HPA scaled out under load. But manifests sit outside source control, and the Secret holds plaintext credentials. |
| **Monitor** | Helm, Prometheus, Grafana, Nagios, Kubernetes Dashboard | 2 | Metrics are scraped automatically, and Grafana plots pods and CPU against the HPA target, but no app-specific alerts or notifications were configured. |

**Overall: 2.75.** Although the labs show growing organizational maturity and continuous improvement, this fictitious organization currently sits between Level 2 (Managed) and Level 3 (Defined). Deploy and Operate demonstrated Level 4, but the organization as a whole is not there yet.

### Benefits

- **Speed and repeatability:** a full environment is one Terraform command away, and as easily destroyed. Ansible also guaranteed configuration repeatability at machine speed.
- **Fast feedback without hand-offs:** in Module 5 a pushed defect stopped the release automatically, and every build traced to its commit.
- **Consistency:** containers ran the app identically on the workstation, in Jenkins, on the node, and in Minikube.
- **Resilience:** with no human action, Kubernetes replaced a killed pod and scaled out under load, then back in, as Grafana showed.
- **Clear roles and safer secrets:** Terraform provisions (IaC), Ansible configures (CaC), and Ansible Vault took database credentials out of plain text.

### Challenges

- **Tool sprawl:** over twenty tools in eight modules, several overlapping (e.g., Nagios, Prometheus, Compose, Kubernetes).
- **Drift:** Docker was installed by hand a few times, and VM clocks needed manual correction, exactly what configuration management should prevent.
- **Secrets management:** each tool handled credentials differently (Ansible Vault, a plaintext Kubernetes Secret, a GCP key file), widening the attack surface. A central key vault would be the next step.
- **Culture:** planning, peer review, and retrospectives received the least attention.

### Recommendations

- **One pipeline, commit to cluster.** Add the Jenkinsfile to the PostgreSQL repository, build once, tag images with the commit SHA, push them to a registry, and deploy with a Helm chart. Apply branch protection, enforce peer review on pull requests in GitHub, and gate releases in Jenkins.
- **One secret store.** Use HashiCorp Vault for Ansible, Terraform, and Kubernetes, delete plaintext copies, and replace GCP key files with short-lived credentials.
- **Everything as code.** Commit the playbook, Terraform files, manifests (including the HPA), and Grafana dashboards. Keep Terraform state in a remote backend with state locking, such as an S3-compatible object storage bucket.
- **Close the loop.** Route Alertmanager alerts to the team, instrument the app with Prometheus metrics and OpenTelemetry traces, set SLOs, and track MTTD, MTTI, and DORA metrics to tune scaling and the process.
- **Make planning visible.** Run a Kanban board (Backlog, To Do, In Progress, Blocked, Done, Retrospective) with user stories whose acceptance criteria become Behavior-Driven Development (BDD) tests.

### Conclusion

The organization has the parts of a Level 3 practice, not yet the whole. Connecting them into one pipeline, with planning and alerting closing the loop, is the shortest path to Defined and the foundation for Optimizing.
