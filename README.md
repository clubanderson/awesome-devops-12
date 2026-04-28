# Awesome DevOps [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of awesome DevOps tools, platforms, and resources.

## Contents

- [CI/CD](#cicd)
- [Infrastructure as Code](#infrastructure-as-code)
- [Containers](#containers)
- [Container Orchestration](#container-orchestration)
- [Service Mesh](#service-mesh)
- [Monitoring & Observability](#monitoring--observability)
- [Logging](#logging)
- [Secrets Management](#secrets-management)
- [GitOps](#gitops)
- [Cloud Native](#cloud-native)
- [Security](#security)
- [Developer Platforms](#developer-platforms)
- [Configuration Management](#configuration-management)
- [Artifact Management](#artifact-management)
- [Chaos Engineering](#chaos-engineering)
- [Cost Management](#cost-management)
- [Networking](#networking)
- [Database DevOps](#database-devops)
- [ChatOps](#chatops)

---

## CI/CD

*Continuous Integration and Continuous Delivery/Deployment tools.*

- [GitHub Actions](https://github.com/features/actions) - CI/CD built into GitHub. YAML workflows triggered by events. Free for public repos.
- [GitLab CI/CD](https://docs.gitlab.com/ee/ci/) - Built into GitLab with Auto DevOps, DAST, SAST, and container scanning.
- [Jenkins](https://www.jenkins.io/) - The original open source automation server. Massive plugin ecosystem (1800+).
- [CircleCI](https://circleci.com/) - Cloud-native CI/CD with Docker layer caching and parallelism.
- [Drone](https://www.drone.io/) - Container-native CI. Every pipeline step runs in an isolated container.
- [Woodpecker CI](https://woodpecker-ci.org/) - Community fork of Drone. Simple YAML config, multi-platform.
- [Dagger](https://dagger.io/) - Programmable CI/CD engine. Write pipelines in Go, Python, or TypeScript. Runs anywhere.
- [Tekton](https://tekton.dev/) - Kubernetes-native CI/CD building blocks. Cloud-native pipelines as CRDs.
- [Buildkite](https://buildkite.com/) - Hybrid CI/CD: cloud dashboard with self-hosted agents. Scales to thousands of agents.
- [Concourse](https://concourse-ci.org/) - Pipeline-based CI with hermetic builds and resource-driven workflows.
- [Spacelift](https://spacelift.io/) - CI/CD for infrastructure. Supports Terraform, Pulumi, CloudFormation, Ansible, Kubernetes.
- [Harness](https://harness.io/) - AI-powered software delivery platform with CI, CD, feature flags, and cloud cost management.
- [Earthly](https://earthly.dev/) - Makefile + Dockerfile hybrid. Reproducible builds with layer caching.
- [Forgejo Actions](https://forgejo.org/) - Self-hosted Git forge with built-in CI compatible with GitHub Actions workflows.

## Infrastructure as Code

*Define and provision infrastructure through code.*

- [Terraform](https://www.terraform.io/) - The industry standard for IaC. HCL syntax. Massive provider ecosystem (3000+).
- [OpenTofu](https://opentofu.org/) - Open source fork of Terraform. Community-driven, fully compatible with Terraform configs.
- [Pulumi](https://www.pulumi.com/) - IaC using real programming languages (TypeScript, Python, Go, C#, Java). State management built in.
- [Ansible](https://www.ansible.com/) - Agentless configuration management and orchestration. YAML playbooks over SSH.
- [Crossplane](https://www.crossplane.io/) - Kubernetes-native IaC. Compose cloud APIs into custom platform APIs using CRDs.
- [CDK for Terraform](https://developer.hashicorp.com/terraform/cdktf) - Write Terraform configs in TypeScript, Python, Java, C#, or Go.
- [AWS CDK](https://aws.amazon.com/cdk/) - Define AWS infrastructure using familiar programming languages.
- [Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/) - Azure-native IaC with clean syntax. Compiles to ARM templates.
- [CloudFormation](https://aws.amazon.com/cloudformation/) - AWS-native IaC. JSON/YAML templates for all AWS resources.
- [Terragrunt](https://terragrunt.gruntwork.io/) - Thin wrapper for Terraform. DRY configs, remote state management, dependency orchestration.
- [Winglang](https://www.winglang.io/) - Cloud-oriented programming language that compiles to Terraform + runtime code.
- [SST](https://sst.dev/) - Framework for building full-stack serverless apps with IaC. Supports AWS and Cloudflare.

## Containers

*Build, run, and manage containers.*

- [Docker](https://www.docker.com/) - The container platform that started it all. Build, ship, and run anywhere.
- [Podman](https://podman.io/) - Daemonless container engine. Drop-in Docker replacement. Rootless by default.
- [Buildah](https://buildah.io/) - Build OCI container images without a daemon. Script Dockerfile alternatives.
- [Kaniko](https://github.com/GoogleContainerTools/kaniko) - Build container images in Kubernetes without Docker daemon or privileged access.
- [containerd](https://containerd.io/) - Industry-standard container runtime. Powers Docker and Kubernetes.
- [Skopeo](https://github.com/containers/skopeo) - Copy, inspect, and sign container images without requiring a daemon.
- [Dive](https://github.com/wagoodman/dive) - Explore Docker image layers. Find wasted space and optimize image size.
- [Distroless](https://github.com/GoogleContainerTools/distroless) - Minimal container images with only your app and its runtime dependencies.
- [ko](https://ko.build/) - Build and deploy Go applications to Kubernetes. No Dockerfile needed.
- [Slim](https://github.com/slimtoolkit/slim) - Automatically minify container images by up to 30x. Remove unnecessary files.

## Container Orchestration

*Deploy, scale, and manage containerized applications.*

- [Kubernetes](https://kubernetes.io/) - The industry standard for container orchestration. Declarative, self-healing, auto-scaling.
- [Nomad](https://www.nomadproject.io/) - Simple and flexible workload orchestrator. Supports containers, VMs, and standalone apps.
- [Docker Swarm](https://docs.docker.com/engine/swarm/) - Native Docker clustering. Simple orchestration built into Docker Engine.
- [K3s](https://k3s.io/) - Lightweight Kubernetes. Single binary under 100MB. Perfect for edge, IoT, and dev.
- [Talos Linux](https://www.talos.dev/) - Minimal, immutable Linux OS designed specifically for Kubernetes. API-managed, no SSH.
- [Amazon ECS](https://aws.amazon.com/ecs/) - Fully managed container orchestration on AWS. Deep integration with AWS services.
- [Google GKE](https://cloud.google.com/kubernetes-engine) - Managed Kubernetes on Google Cloud with Autopilot mode.
- [Azure AKS](https://azure.microsoft.com/en-us/products/kubernetes-service/) - Managed Kubernetes on Azure.
- [Rancher](https://www.rancher.com/) - Multi-cluster Kubernetes management platform. Unified UI for fleet management.
- [KubeStellar Console](https://github.com/kubestellar/console) - Open-source web UI for multi-cluster Kubernetes management. AI-assisted operations, real-time dashboards, and unified control plane across hybrid and edge clusters.

## Service Mesh

*Manage service-to-service communication.*

- [Istio](https://istio.io/) - Full-featured service mesh. Traffic management, security, and observability with Envoy sidecar proxies.
- [Linkerd](https://linkerd.io/) - Ultralight service mesh for Kubernetes. Rust-based micro-proxy. Simpler than Istio.
- [Cilium](https://cilium.io/) - eBPF-based networking, security, and observability. Sidecar-free service mesh.
- [Consul Connect](https://www.consul.io/docs/connect) - Service mesh built into HashiCorp Consul. mTLS and traffic management.
- [Traefik Mesh](https://traefik.io/traefik-mesh/) - Lightweight service mesh. Non-invasive, works with existing infrastructure.
- [Open Service Mesh](https://openservicemesh.io/) - Lightweight, extensible SMI-compatible service mesh.
- [Kuma](https://kuma.io/) - Universal service mesh by Kong. Works on Kubernetes and VMs.

## Monitoring & Observability

*Metrics, traces, and visibility into your systems.*

- [Prometheus](https://prometheus.io/) - The standard for metrics collection. Pull-based, time-series DB, powerful PromQL.
- [Grafana](https://grafana.com/) - Visualization platform. Dashboards for Prometheus, Loki, Tempo, and 100+ data sources.
- [Datadog](https://www.datadoghq.com/) - Full-stack observability SaaS. APM, logs, metrics, synthetics, security.
- [Elastic APM](https://www.elastic.co/apm) - Application performance monitoring integrated with the Elastic Stack.
- [New Relic](https://newrelic.com/) - Full-stack observability platform with AI-powered insights.
- [Jaeger](https://www.jaegertracing.io/) - Distributed tracing system. Monitor and troubleshoot microservices.
- [OpenTelemetry](https://opentelemetry.io/) - Vendor-neutral observability framework. Traces, metrics, and logs with one SDK.
- [Thanos](https://thanos.io/) - Highly available Prometheus setup with long-term storage and global query view.
- [VictoriaMetrics](https://victoriametrics.com/) - Fast, cost-effective time-series DB. Drop-in Prometheus replacement with better compression.
- [Mimir](https://grafana.com/oss/mimir/) - Horizontally scalable long-term storage for Prometheus by Grafana Labs.
- [Uptime Kuma](https://uptime.kuma.pet/) - Self-hosted monitoring tool. Beautiful UI with notifications for HTTP, TCP, DNS, and more.
- [Netdata](https://www.netdata.cloud/) - Real-time infrastructure monitoring. Zero config, per-second granularity.
- [Checkmk](https://checkmk.com/) - IT monitoring for servers, networks, and applications. Auto-discovery.

## Logging

*Collect, process, and analyze logs.*

- [Elastic Stack (ELK)](https://www.elastic.co/elastic-stack) - Elasticsearch + Logstash + Kibana. The classic log analytics stack.
- [Grafana Loki](https://grafana.com/oss/loki/) - Log aggregation by Grafana. Indexes labels, not content. Cost-effective at scale.
- [Fluentd](https://www.fluentd.org/) - Unified logging layer. CNCF graduated. 500+ plugins for inputs and outputs.
- [Fluent Bit](https://fluentbit.io/) - Lightweight log processor and forwarder. Designed for containers and embedded Linux.
- [Vector](https://vector.dev/) - High-performance observability data pipeline by Datadog. Logs, metrics, and traces.
- [Graylog](https://graylog.org/) - Open source log management platform with search, analysis, and alerting.
- [Promtail](https://grafana.com/docs/loki/latest/send-data/promtail/) - Agent for shipping logs to Loki. Discovers targets via Kubernetes pods.
- [Alloy](https://grafana.com/docs/alloy/) - OpenTelemetry collector distribution by Grafana. Replaces Promtail, Grafana Agent.

## Secrets Management

*Securely store and distribute secrets, tokens, and certificates.*

- [HashiCorp Vault](https://www.vaultproject.io/) - Industry standard secrets management. Dynamic secrets, encryption as a service, PKI.
- [SOPS](https://github.com/getsops/sops) - Encrypt files with AWS KMS, GCP KMS, Azure Key Vault, or PGP. Git-friendly.
- [Doppler](https://www.doppler.com/) - Universal secrets manager. Sync secrets across environments and platforms.
- [Infisical](https://infisical.com/) - Open source secrets management. SDKs for every language. Kubernetes operator.
- [External Secrets Operator](https://external-secrets.io/) - Kubernetes operator that syncs secrets from external APIs (Vault, AWS SM, etc.).
- [Sealed Secrets](https://sealed-secrets.netlify.app/) - Encrypt Kubernetes Secrets for safe storage in Git. Controller decrypts at deploy.
- [CyberArk Conjur](https://www.conjur.org/) - Open source secrets management for DevOps. RBAC and audit logging built in.
- [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/) - Managed secrets with automatic rotation for RDS, Redshift, DocumentDB.
- [1Password CLI](https://developer.1password.com/docs/cli/) - Access 1Password vaults from CI/CD pipelines and scripts.

## GitOps

*Git as the single source of truth for declarative infrastructure.*

- [ArgoCD](https://argoproj.github.io/cd/) - Declarative GitOps CD for Kubernetes. Auto-sync from Git repos. Beautiful UI.
- [Flux](https://fluxcd.io/) - GitOps toolkit for Kubernetes by CNCF. Progressive delivery with Flagger.
- [Kustomize](https://kustomize.io/) - Template-free Kubernetes configuration customization. Built into kubectl.
- [Argo Rollouts](https://argoproj.github.io/rollouts/) - Progressive delivery controller. Canary, blue-green, and experimentation.
- [Weave GitOps](https://www.weave.works/product/gitops/) - GitOps for Kubernetes with Flux. Enterprise dashboard and policy engine.
- [Codefresh](https://codefresh.io/) - GitOps platform with built-in Argo. CI/CD dashboards for Kubernetes.
- [Glasskube](https://glasskube.dev/) - Package manager for Kubernetes. GitOps-native, replaces Helm for common packages.

## Cloud Native

*Tools and frameworks for building cloud-native applications.*

- [Helm](https://helm.sh/) - The package manager for Kubernetes. Charts for templating and deploying applications.
- [Karpenter](https://karpenter.sh/) - Kubernetes node autoscaler. Provisions right-sized nodes in seconds, not minutes.
- [Dapr](https://dapr.io/) - Distributed application runtime. Service invocation, state, pub/sub as sidecar APIs.
- [Knative](https://knative.dev/) - Kubernetes-based platform for serverless workloads. Scale to zero.
- [KEDA](https://keda.sh/) - Kubernetes Event-Driven Autoscaling. Scale based on events (queue length, HTTP, cron, custom).
- [Envoy](https://www.envoyproxy.io/) - High-performance edge/service proxy. The data plane powering Istio, Consul, and others.
- [NATS](https://nats.io/) - Cloud-native messaging system. Pub/sub, request-reply, JetStream persistence.
- [Emissary-Ingress](https://www.getambassador.io/docs/emissary/) - Kubernetes-native API gateway built on Envoy.
- [Cert-Manager](https://cert-manager.io/) - Automated TLS certificate management for Kubernetes. Let's Encrypt integration.
- [Telepresence](https://www.telepresence.io/) - Develop locally against a remote Kubernetes cluster. Fast feedback loop.

## Security

*Secure your containers, clusters, and supply chain.*

- [Trivy](https://trivy.dev/) - All-in-one security scanner. Containers, filesystems, Git repos, Kubernetes, IaC, SBOM.
- [Falco](https://falco.org/) - Runtime security for Kubernetes. Detect anomalous activity using eBPF/kernel module.
- [Open Policy Agent (OPA)](https://www.openpolicyagent.org/) - General-purpose policy engine. Rego language. Admission control, API auth.
- [Kyverno](https://kyverno.io/) - Kubernetes-native policy engine. No new language -- policies as Kubernetes resources.
- [Snyk](https://snyk.io/) - Developer-first security. Scan code, containers, IaC, and open source dependencies.
- [Cosign](https://github.com/sigstore/cosign) - Container image signing and verification. Part of the Sigstore project.
- [Grype](https://github.com/anchore/grype) - Vulnerability scanner for container images and filesystems.
- [Kubescape](https://kubescape.io/) - Kubernetes security scanner. NSA, MITRE ATT&CK, and CIS benchmarks.
- [Checkov](https://www.checkov.io/) - Static analysis for IaC. Terraform, CloudFormation, Kubernetes, Helm, Dockerfile.
- [Tetragon](https://tetragon.io/) - eBPF-based security observability and runtime enforcement by Cilium.
- [Prowler](https://prowler.com/) - Security assessment tool for AWS, Azure, GCP, and Kubernetes.
- [Neuvector](https://open-docs.neuvector.com/) - Full lifecycle container security. Runtime protection, network segmentation.

## Developer Platforms

*Internal developer platforms and portals.*

- [Backstage](https://backstage.io/) - Open platform for building developer portals. Service catalog, docs, and plugins. By Spotify.
- [Port](https://www.getport.io/) - Internal developer portal. Service catalog, self-service actions, scorecards.
- [Humanitec](https://humanitec.com/) - Platform orchestrator. Score specification for workload-centric deployments.
- [Kratix](https://kratix.io/) - Framework for building platforms on Kubernetes. Promise-based API.
- [Gimlet](https://gimlet.io/) - GitOps-based developer platform. Deploy from Git to Kubernetes with conventions.
- [Qovery](https://www.qovery.com/) - Deploy on your AWS/GCP/Azure account with a Heroku-like experience.
- [Coherence](https://www.withcoherence.com/) - Full-stack development environments. Preview environments and CI/CD.
- [Garden](https://garden.io/) - DevOps automation for Kubernetes. Develop, test, and deploy from one config.

## Configuration Management

*Manage and automate system configurations.*

- [Chef](https://www.chef.io/) - Automate infrastructure configuration with Ruby DSL recipes.
- [Puppet](https://www.puppet.com/) - Declarative configuration management. Model-driven approach with its own DSL.
- [SaltStack](https://saltproject.io/) - Event-driven automation. Remote execution with thousands of modules.
- [CFEngine](https://cfengine.com/) - Lightweight, autonomous configuration management. Scales to 100k+ nodes.

## Artifact Management

*Store, manage, and distribute build artifacts and packages.*

- [Artifactory](https://jfrog.com/artifactory/) - Universal artifact repository. Supports Docker, npm, Maven, PyPI, Helm, and more.
- [Nexus Repository](https://www.sonatype.com/products/sonatype-nexus-repository) - Artifact management for Java, npm, Docker, Python, and more.
- [Harbor](https://goharbor.io/) - Open source container registry. Vulnerability scanning, RBAC, replication.
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) - Container images hosted alongside your code on GitHub.
- [Zot](https://zotregistry.dev/) - OCI-native container registry. Minimal, production-ready, single binary.

## Chaos Engineering

*Test system resilience by intentionally introducing failures.*

- [Chaos Monkey](https://netflix.github.io/chaosmonkey/) - Randomly terminates instances in production. The original chaos tool by Netflix.
- [Litmus](https://litmuschaos.io/) - Kubernetes-native chaos engineering. ChaosHub with pre-built experiments.
- [Chaos Mesh](https://chaos-mesh.org/) - Chaos engineering platform for Kubernetes. Pod, network, IO, and time chaos.
- [Gremlin](https://www.gremlin.com/) - Enterprise chaos engineering SaaS. Safe failure injection with halt capabilities.
- [Steadybit](https://steadybit.com/) - Chaos engineering and resilience testing. Discover, define, and run experiments.

## Cost Management

*Monitor and optimize cloud infrastructure costs.*

- [Kubecost](https://www.kubecost.com/) - Kubernetes cost monitoring. Real-time allocation by namespace, label, and team.
- [Infracost](https://www.infracost.io/) - Cloud cost estimates in Terraform pull requests. Shift cost visibility left.
- [OpenCost](https://www.opencost.io/) - Open source Kubernetes cost monitoring. CNCF sandbox project.
- [Vantage](https://www.vantage.sh/) - Multi-cloud cost transparency. AWS, Azure, GCP, Datadog, Snowflake.
- [Komiser](https://www.komiser.io/) - Open source cloud cost inspector. Discover idle and underutilized resources.

## Networking

*Cloud-native networking, DNS, and load balancing.*

- [CoreDNS](https://coredns.io/) - DNS server for Kubernetes and cloud-native environments. Plugin-based.
- [MetalLB](https://metallb.io/) - Bare-metal load balancer for Kubernetes. L2 and BGP modes.
- [Nginx Ingress Controller](https://kubernetes.github.io/ingress-nginx/) - Production-grade ingress for Kubernetes using Nginx.
- [Traefik](https://traefik.io/) - Cloud-native reverse proxy and load balancer. Auto-discovery with Let's Encrypt.
- [Caddy](https://caddyserver.com/) - Automatic HTTPS web server. Simple config, production-ready.
- [Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/) - Expose local services to the internet without port forwarding.

## Database DevOps

*Database schema management and migration tools.*

- [Flyway](https://flywaydb.org/) - Version control for databases. SQL-based migrations.
- [Liquibase](https://www.liquibase.com/) - Database schema change management. XML, YAML, JSON, or SQL changelog.
- [Atlas](https://atlasgo.io/) - Modern database schema management. Declarative migrations for any database.
- [SchemaHero](https://schemahero.io/) - Kubernetes-native database schema management. Declarative schema as code.
- [Bytebase](https://www.bytebase.com/) - Database DevOps and CI/CD. Schema review, migration, and access control.

## ChatOps

*Integrate DevOps workflows with chat platforms.*

- [Hubot](https://hubot.github.com/) - Customizable bot framework by GitHub. Automate workflows from chat.
- [Botkube](https://botkube.io/) - Kubernetes monitoring and troubleshooting from Slack, Discord, Teams, and Mattermost.
- [PagerDuty](https://www.pagerduty.com/) - Incident management and on-call scheduling. Integrates with everything.
- [Opsgenie](https://www.atlassian.com/software/opsgenie) - Incident management by Atlassian. Alerting and on-call management.

---

## Contributing

Contributions welcome! Please read the [contributing guidelines](CONTRIBUTING.md) first.

## License

MIT
