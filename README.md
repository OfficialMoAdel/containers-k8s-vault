# 🐳☸️ Docker & Kubernetes Study Notes

<!-- Replace with your Docker & Kubernetes banner image URL after uploading -->
<img width="2752" height="1536" alt="docker-kubernetes-banner" src="<your-banner-image-url>" />

My personal **Obsidian Flavored Markdown** notes for **Docker** and **Kubernetes**. The Docker note (English) walks through container basics, Dockerfiles, image layers, networking, volumes, Compose, a hands-on Flask lab, and interview questions. The Kubernetes note (Arabic) combines **CKA (KodeKloud)** theory with practical **minikube** and **Killercoda** labs across 21 sections.

> [!NOTE] Best viewed in Obsidian
> These notes use [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown) (wikilinks, callouts, collapsible toggles, YAML properties, and Mermaid diagrams). Everything resolves natively in [Obsidian](https://obsidian.md/). On GitHub, wikilinks (`[[Note]]`) show up as plain text, so use the table below to open each file.

## 🗺️ Containers & cluster at a glance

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

## 📚 Notes

| # | Note | What it covers | Tags |
| --- | --- | --- | --- |
| 1 | [Docker Complete Notes](Docker.md) | 14 sections in English: Docker big picture & VM vs Container, Linux post-install (`docker` group), Client–Server architecture (`dockerd`, `containerd`, `runc`), Image vs Container vs Dockerfile, Dockerfile instructions (`CMD` vs `ENTRYPOINT`, `COPY` vs `ADD`, `ARG` vs `ENV`), image layers & caching, container lifecycle, networking & storage (Volumes vs Bind Mounts), Docker Compose, a hands-on Flask app lab, CLI cheat sheet (classic + object-based syntax), 11 interview questions in collapsible toggles, and curated references. | `#docker` `#devops` `#containers` `#study-notes` `#cheatsheet` `#interview-prep` |
| 2 | [Kubernetes — المذكرة الكاملة](Kubernetes.md) | 21 sections in Arabic built as **Why → How → Core code → Full manifests & commands inside collapsible toggles**: Control Plane & `etcd` backup, Worker Node components, `kubectl` & `minikube`, Pods & multi-container patterns (Sidecar/Ambassador/Adapter), Labels/Selectors/Annotations, ReplicaSets & Deployments, Imperative vs Declarative + CKA exam tips, Services, Namespaces & ResourceQuota, manual scheduling + Affinity/Taints/Tolerations, RollingUpdate/Recreate/Canary strategies, deploying a Node.js app, Ingress (path & host routing), Storage (`emptyDir`, PV, PVC, StorageClass), ConfigMaps, Secrets, StatefulSets (Nginx & MySQL labs), Jobs/CronJobs/DaemonSets, Security (RBAC, ServiceAccounts, NetworkPolicies), Dashboard & Headlamp, plus a tools & labs appendix. | `#kubernetes` `#k8s` `#cka` `#devops` `#containers` `#infrastructure` |

## 🗺️ How to use

### In Obsidian (recommended)

1. Clone this repo:

```bash
git clone [https://github.com/OfficialMoAdel/docker-kubernetes-notes.git](https://github.com/OfficialMoAdel/docker-kubernetes-notes.git)
cd docker-kubernetes-notes

```

2. Open Obsidian → **Open folder as vault** → select the cloned folder.
3. Wikilinks (`[[Note Name]]`), collapsible callouts, Mermaid diagrams, and frontmatter properties will work out of the box.

### On GitHub

* Click either note in the table above to read it directly on GitHub.
* Obsidian wikilinks do not turn into clickable links on GitHub, so navigate through the repository file list instead.

## 🏷️ Tags used

`#docker` `#kubernetes` `#k8s` `#cka` `#containers` `#devops` `#infrastructure` `#study-notes` `#cheatsheet` `#interview-prep`

## 🤝 Contributing

These are my working study notes, so typos or outdated flags can slip in. If you spot a mistake or want to add a useful command or reference, feel free to open an issue or a pull request.
