# 🐳☸️ Docker, Kubernetes, Traefik & Nginx Study Notes

<img width="2752" height="1536" alt="KUBERNETES-3" src="https://github.com/user-attachments/assets/55b99938-a2ee-4201-b111-403428f86fb4" />

My personal **Obsidian Flavored Markdown** notes and **Interactive HTML Guides** for **Docker**, **Kubernetes**, **Traefik v3**, and **Nginx**. The Docker note (English) walks through container basics, Dockerfiles, image layers, networking, volumes, Compose, a hands-on Flask lab, and interview questions. The Kubernetes, Traefik, and Nginx notes (Arabic) combine theory, production hardening, real-world labs, and DevOps interview prep.

> [!NOTE] Best viewed in Obsidian
> These notes use [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown) (wikilinks, callouts, collapsible toggles, YAML properties, and Mermaid diagrams). Everything resolves natively in [Obsidian](https://obsidian.md/). On GitHub, wikilinks (`[[Note]]`) show up as plain text, so use the tables below to open each file.

## 🗺️ Containers, cluster & edge routing at a glance

```mermaid
flowchart LR
    DF["Dockerfile"] -- "docker build" --> IMG["Image (Layers)"]
    IMG -- "docker run" --> CTR["Container"]
    CTR --- NET["Networks (Bridge / Host / Overlay)"]
    CTR --- VOL["Storage (Volumes / Bind Mounts)"]
```

```mermaid
flowchart LR
    CLI["kubectl"] --> API["kube-apiserver"]
    subgraph CP["Control Plane"]
        API <--> ETCD[("etcd")]
        SCH["kube-scheduler"] <--> API
        CM["controller-manager"] <--> API
    end
    subgraph WN["Worker Node"]
        KL["kubelet"] --> CRI["containerd / CRI-O"] --> PODS["Pods"]
        KP["kube-proxy"] -.-> PODS
    end
    API <--> KL
    API <--> KP
```

```mermaid
flowchart LR
    CLIENT["Client (HTTPS :443)"] --> EDGE["Reverse Proxy (Traefik v3 / Nginx)"]
    EDGE --> ROUTE["Routing (Docker Labels / K8s Gateway API)"]
    ROUTE --> MW["Middlewares (TLS / Auth / RateLimit)"]
    MW --> SVC["Backend Services (Containers / K8s Pods)"]
```

## 📚 Study Notes (Obsidian Markdown)

| # | Note | What it covers | Tags |
| --- | --- | --- | --- |
| 1 | [Docker Complete Notes](Docker.md) | 14 sections in English: Docker big picture & VM vs Container, Linux post-install (`docker` group), Client–Server architecture (`dockerd`, `containerd`, `runc`), Image vs Container vs Dockerfile, Dockerfile instructions (`CMD` vs `ENTRYPOINT`, `COPY` vs `ADD`, `ARG` vs `ENV`), image layers & caching, container lifecycle, networking & storage (Volumes vs Bind Mounts), Docker Compose, a hands-on Flask app lab, CLI cheat sheet (classic + object-based syntax), 11 interview questions in collapsible toggles, and curated references. | `#docker` `#devops` `#containers` `#study-notes` `#cheatsheet` `#interview-prep` |
| 2 | [Kubernetes — المذكرة الكاملة](Kubernetes.md) | 21 sections in Arabic built as **Why → How → Core code → Full manifests & commands inside collapsible toggles**: Control Plane & `etcd` backup, Worker Node components, `kubectl` & `minikube`, Pods & multi-container patterns (Sidecar/Ambassador/Adapter), Labels/Selectors/Annotations, ReplicaSets & Deployments, Imperative vs Declarative + CKA exam tips, Services, Namespaces & ResourceQuota, manual scheduling + Affinity/Taints/Tolerations, RollingUpdate/Recreate/Canary strategies, deploying a Node.js app, Ingress (path & host routing), Storage (`emptyDir`, PV, PVC, StorageClass), ConfigMaps, Secrets, StatefulSets (Nginx & MySQL labs), Jobs/CronJobs/DaemonSets, Security (RBAC, ServiceAccounts, NetworkPolicies), Dashboard & Headlamp, plus a tools & labs appendix. | `#kubernetes` `#k8s` `#cka` `#devops` `#containers` `#infrastructure` |
| 3 | [Traefik v3 — Docker & Kubernetes](Traefik%20v3%20docker%20%26%20kubernetes.md) | Complete Arabic guide covering **Traefik v3** across both **Docker Compose** and **Kubernetes (Gateway API & cert-manager)**: Static vs Dynamic config, line-by-line breakdown of `command:` & `labels:`, Let's Encrypt HTTPS & secured Dashboard (`api@internal`), Middlewares & Docker network isolation (`504` fix), File Provider, Canary weighted routing, Active Health Checks, JSON Access Logs & Prometheus RED metrics, Production Hardening (`docker-socket-proxy`, `read_only`, `sniStrict`), Kubernetes `Gateway`/`HTTPRoute`/`ReferenceGrant`, Zero-Downtime migration (`ingress2gateway`), cheat sheets, and DevOps interview Q&As. | `#traefik` `#reverse-proxy` `#gateway-api` `#cert-manager` `#docker-compose` `#kubernetes` `#devops` |
| 4 | [Nginx — مذكرة Nginx](Nginx.md) | Arabic study notes for **Nginx** covering web server & reverse proxy fundamentals, server blocks, location matching, upstream load balancing, SSL/TLS termination, headers, caching, security hardening, and practical configuration snippets. | `#nginx` `#reverse-proxy` `#web-server` `#devops` `#infrastructure` |

## 🌐 Interactive HTML Guides

In addition to the Markdown notes, this repository includes standalone interactive HTML study guides (with simulators, quizzes, live YAML builders, and print-ready cheat sheets):

| Folder | Description |
| --- | --- |
| [`traefik/`](traefik/) | Interactive HTML course for **Traefik v3** (Docker Compose & Kubernetes Gateway API tracks) sharing a unified stylesheet (`traefik-shared.css`) with request-flow simulators, BasicAuth hash escaper, Canary & `ReferenceGrant` labs, HA/Node-Drain simulator, and Incident War Room. |
| [`nginx/`](nginx/) | Interactive HTML guides and practical reference pages for **Nginx** reverse proxy and web server configurations. |

## 🗺️ How to use

### In Obsidian (recommended for `.md` notes)

1. Clone this repo:

```bash
git clone https://github.com/OfficialMoAdel/docker-kubernetes-notes.git
cd docker-kubernetes-notes
```

2. Open Obsidian → **Open folder as vault** → select the cloned folder.
3. Wikilinks (`[[Note Name]]`), collapsible callouts, Mermaid diagrams, and frontmatter properties will work out of the box.

### Interactive HTML Guides (in your browser)

1. After cloning the repo, navigate into the `traefik/` or `nginx/` folder.
2. Open any `.html` file directly in your browser (make sure `traefik-shared.css` stays in the same folder as the Traefik HTML files).
3. Use the **Print / PDF** button inside the pages if you want an offline cheat-sheet copy.

### On GitHub

- Click any note in the **Study Notes** table above to read it directly on GitHub.
- Obsidian wikilinks do not turn into clickable links on GitHub, so navigate through the repository file list or the tables above instead.

## 🏷️ Tags used

`#docker` `#docker-compose` `#kubernetes` `#k8s` `#cka` `#traefik` `#nginx` `#reverse-proxy` `#gateway-api` `#cert-manager` `#containers` `#devops` `#infrastructure` `#study-notes` `#cheatsheet` `#interview-prep`

## 🤝 Contributing

These are my working study notes, so typos or outdated flags can slip in. If you spot a mistake or want to add a useful command or reference, feel free to open an issue or a pull request.