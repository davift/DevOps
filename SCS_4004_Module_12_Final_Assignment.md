# SCS_4004_11 DevOps Tools and Application

Student: Davi Torres

- Final Assignment:
  - Use a 4-step model for maturity assessment and discuss each phase and tools used.
  - Develop and list your own maturity level assessment criteria for your organizational assessment.
  - Include benefits and challenges.
  - Provide recommendations.
  - No more than 3 pages (1500 words max, 12px font, single-spaced). Due in Week 12 (25%).

## Final Paper - DevOps Maturity Assessment

The assessed system is the "Student Profile System", which we deployed as part of SCS 4004's labs, treated as a small product organization. Across the lab modules, it took the app from a static HTML page to a PostgreSQL-backed service deployed with Ansible and Terraform, autoscaled on Kubernetes and monitored with Prometheus and Grafana. Each DevOps phase is rated on the four-step CMMI model from Week 1.

I took into consideration five original criteria:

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

Level, meaning, and criteria met.

- Initial
  - Knows that it is, but hasn't done any.
    - None
- Managed
  - There is a level of Project Management achieved.
    - 1-2
- Defined
   - More proactive than reactive.
     - 3-4
- Optimizing
   - Stable and flexible, allowing agility and innovation.
     - 5

Each phase gets the highest level it demonstrated and appeared to have sustained, as if it was the process used by the DevOps team of the organization.

### Phase-by-Phase Assessment

| Phase | Tools used in the labs | Level | Comments |
|---|---|---|---|
| **Plan** | Trello, Kanban (studied, not adopted) | 1 | Lab guides served as the backlog: no board, prioritization of stories, acceptance criteria, or retrospectives. |
| **Code** | Multipass, VSCode, GitHub | 2 | Mostly conventional commits were used. No branch protection or pull request enforcement. The Jenkinsfile ran with no review, lint or CI checks preceding merges. |
| **Build** | npm, Docker | 3 | `package.json` and a Dockerfile defined the build with no advanced integrated tests. If tools that evaluate code quality were used, they would flag that it was using an end-of-life version of Node. Or an AI reviewer tool could raise that the artifacts were never pushed to the registry. |
| **Test** | Mocha & Chai, health checks | 3 | In the lab, unit test failed the pipeline on a deliberately invalid email. But there were no integration tests or load-test criteria, so defects would easily go undetected. 
| **Release** | GitHub, Jenkins + webhook | 3 | A webhook-triggered, gated pipeline logged each build number and commit. Due to the simplicity of the lab, builds were not promoted through environments. Same for approvals or rollback plan. |
| **Deploy** | Ansible + Vault, Terraform, Docker Compose, GCP | 4 | Declarative automation created the node's network and volume, and all assets. It even waits for a healthy database. But it was manually triggered (not event-driven), and Terraform state was kept local (even for GCP). |
| **Operate** | Kubernetes (Minikube, kubectl, metrics-server) | 4 | Replicas, CPU limits and readiness probes are declared. Then, a deleted pod was replaced automatically, and an HPA scaled out under load. But manifests sit outside source control, and the Secret holds plaintext credentials. |
| **Monitor** | Helm, Prometheus, Grafana, Nagios, Kubernetes Dashboard | 2 | Metrics are scraped automatically and Grafana plots pods and CPU against the HPA target, but no alerts or thresholds were configured. |

**Overall: 2.7** While the labs reflect a growth in organizational maturity and continuous improvement, as it stands, the maturity of this fictitious organization would be between 2 and 3. Deploy and Operate demonstrated Level 4, but the overall maturity is not there yet. 

### Benefits

- **Speed and repeatability:** a full environment is one Terraform command away, and as easily destroyed. Ansible also guaranteed configuration repeatability at machine speed.
- **Fast feedback without hand-offs:** in Module 5 a pushed defect stopped the release automatically, and every build traced to its commit.
- **Consistency:** containers ran the app identically on the workstation, in Jenkins, on the node and in Minikube.
- **Resilience:** with no human action, Kubernetes replaced a killed pod and scaled out under load, then back in, as Grafana showed.
- **Clear roles and safer secrets:** Terraform provisions (IaC), Ansible configures (CaC), and Ansible Vault took database credentials out of plain text.

### Challenges

- **Tool sprawl:** over twenty tools in eight modules, several overlapping (Nagios, Prometheus, Compose, Kubernetes, and more).
- **Drift:** Docker was installed by hand a few times, and VM clocks needed manual correction, exactly what configuration management should prevent.
- **Secret attack surface:** A key vault would be the next step in securing and standardizing secrets management.
- **Culture:** planning, peer review, and retrospectives received the least attention.

### Recommendations

- **One pipeline, commit to cluster.** Add the Jenkinsfile to the PostgreSQL repository, build once, push to registry, tag images with the commit SHA, and deploy with a Helm chart. Apply branch protection, enforce peer review on PR on GitHub and gate releases on Jenkins.
- **One secret store.** Use HashiCorp Vault for Ansible, Terraform and Kubernetes, delete plaintext copies, and replace GCP key files with short-lived credentials.
- **Everything as code.** Commit the playbook, Terraform files, manifests (including the HPA) and Grafana dashboards. Keep Terraform state in a locked S3-compatible opbject storage bucket.
- **Close the loop.** Route Alertmanager alerts to the team, instrument the app with Prometheus metrics and OpenTelemetry traces, set SLOs, and track MTTD, MTTI and DORA metrics to tune scaling and the process.
- **Make planning visible.** Run a Kanban board (Backlog, To Do, In Progress, Blocked, Done, Retrospective) with user stories whose acceptance criteria become Behavior-Driven Development (BDD) tests.

### Conclusion

The organization has the parts of a Level 3 practice, not yet the whole. Connecting them into one pipeline, with planning and alerting closing the loop, is the shortest path to Defined and the foundation for Optimizing.

