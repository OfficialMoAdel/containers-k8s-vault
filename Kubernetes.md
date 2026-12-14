---
title: Kubernetes — المذكرة الكاملة
tags:
  - devops/kubernetes
  - kubernetes
  - k8s
  - cka
  - containers
  - infrastructure
aliases:
  - Kubernetes Notes
  - K8s Notes
  - CKA Notes
  - CKA Preparation
  - Kubernetes Guide
  - ملاحظات كوبرنيتس
created: 2026-11-13
status: complete
difficulty: intermediate-to-advanced
---

# ☸️ Kubernetes — المذكرة الكاملة

> [!abstract] عن هذه المذكرة
> دمج لملاحظتي **CKA (KodeKloud)** النظرية و**الملاحظات العملية** (minikube + Killercoda) في ملف واحد.
> كل قسم مرتب كالتالي: ==لماذا؟ ← كيف تعمل؟ ← الكود الأساسي ← المانيفست الكامل والأوامر داخل Toggle مطوي==.
> ملاحظات مرتبطة: [[Material#الماتيريال الخاصة بـiti|ITI]]

## 🗺️ معمارية الـ Cluster


```mermaid
flowchart LR
    U(["💻 kubectl / REST API<br/>Dashboard"]) --> API

    subgraph Cluster["☸️ Kubernetes Cluster"]
        subgraph CP["Control Plane"]
            direction TB
            API["⚡ kube-apiserver"]
            ETCD[("🗄️ etcd<br/>(Persistence Store)")]
            SCH["🧭 kube-scheduler"]
            CM["⚙️ kube-controller-manager"]
            CCM["☁️ cloud-controller-manager<br/>(optional)"]

            API <--> ETCD
            SCH <--> API
            CM <--> API
            CCM <-.-> API
        end

        Cloud(("☁️ Cloud Provider<br/>API"))
        CCM --> Cloud

        subgraph WN["🖥️ Worker Node(s)"]
            direction LR
            KL["🚢 kubelet"]
            CRI["📦 Container Runtime<br/>(containerd / CRI-O)"]
            KP["🌐 kube-proxy"]

            subgraph Pods["Pods"]
                direction TB
                P1["🟦 Pod 1"]
                P2["🟦 Pod 2"]
            end

            KL --> CRI
            CRI --> Pods
            KP -.->|"iptables / IPVS"| Pods
        end

        API <--> KL
        API <--> KP
    end

    classDef client fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#f8fafc
    classDef api fill:#1e3a8a,stroke:#60a5fa,stroke-width:2.5px,color:#eff6ff
    classDef cpComp fill:#1e1b4b,stroke:#818cf8,stroke-width:1.5px,color:#e0e7ff
    classDef etcdStyle fill:#3b0764,stroke:#c084fc,stroke-width:2px,color:#f3e8ff
    classDef cloudStyle fill:#0c4a6e,stroke:#38bdf8,stroke-width:1.5px,color:#e0f2fe
    classDef wnComp fill:#042f2e,stroke:#2dd4bf,stroke-width:1.5px,color:#ccfbf1
    classDef podStyle fill:#064e3b,stroke:#34d399,stroke-width:1.5px,color:#d1fae5

    class U client
    class API api
    class SCH,CM,CCM cpComp
    class ETCD etcdStyle
    class Cloud cloudStyle
    class KL,CRI,KP wnComp
    class P1,P2 podStyle

    style Cluster fill:#0b1120,stroke:#475569,stroke-width:2px,color:#e2e8f0
    style CP fill:#0f172a,stroke:#60a5fa,stroke-width:1.5px,stroke-dasharray: 6 4,color:#bfdbfe
    style WN fill:#0f172a,stroke:#2dd4bf,stroke-width:1.5px,color:#99f6e4
    style Pods fill:#022c22,stroke:#34d399,stroke-width:1px,stroke-dasharray: 4 3,color:#a7f3d0
```

> [!info]- 📖 قاموس المصطلحات الأساسية — اضغط للفتح
>
> | المصطلح | المعنى |
> | --- | --- |
> | **Cluster** | مجموعة أجهزة (Nodes) تشغّل تطبيقات الحاويات، افتراضية أو فعلية أو سحابية |
> | **Node** | جهاز عامل تديره الـ Control Plane، ويحمل عدة Pods |
> | **Pod** | أصغر وحدة نشر: حاوية أو أكثر تشترك في الشبكة والتخزين ومصير واحد |
> | **Workload** | تطبيق يعمل على Kubernetes داخل مجموعة Pods |
> | **ReplicaSet** | يحافظ على عدد ثابت من نسخ الـ Pods المتطابقة |
> | **Deployment** | يدير ReplicaSets ويتحكم في التحديث والتراجع وعدد النسخ |
> | **Service** | عنوان ثابت (اسم + IP) لمجموعة Pods متغيرة، مع توزيع للحمل |
> | **Ingress** | قواعد توجيه HTTP/HTTPS من خارج الـ Cluster إلى الخدمات |
> | **Volume** | تخزين على مستوى الـ Pod يُركَّب في كل حاوياته |
> | **Namespace** | تقسيم افتراضي للـ Cluster لعزل الفرق والبيئات |
> | **Orchestration** | أتمتة دورة حياة الحاويات: نشر، توسيع، شبكة، توازن حمل، تعافي |

## 📑 الفهرس

- [[#1. Control Plane Components|1) مكونات الـ Control Plane]]
- [[#2. Worker Node Components|2) مكونات الـ Worker Node]]
- [[#3. kubectl and minikube|3) التجهيز: kubectl و minikube]]
- [[#4. Pods|4) الـ Pods والحاويات المتعددة]]
- [[#5. Labels, Selectors and Annotations|5) Labels و Selectors و Annotations]]
- [[#6. ReplicaSet and Deployment|6) ReplicaSet و Deployment والتوسيع]]
- [[#7. Imperative vs Declarative|7) الأوامر مقابل الملفات + نصائح الامتحان]]
- [[#8. Services|8) الخدمات: NodePort و ClusterIP و LoadBalancer]]
- [[#9. Namespaces and ResourceQuota|9) الـ Namespaces والحصص والـ DNS]]
- [[#10. Scheduling|10) الجدولة اليدوية وآلية الـ Scheduler]]
- [[#11. Deployment Strategies|11) استراتيجيات النشر]]
- [[#12. Node.js App on Kubernetes|12) نشر تطبيق Node.js عمليًا]]
- [[#13. Ingress|13) Ingress: التوجيه بالمسار والـ Host]]
- [[#14. Storage|14) التخزين: emptyDir و PV و PVC]]
- [[#15. ConfigMaps|15) ConfigMaps]]
- [[#16. Secrets|16) Secrets]]
- [[#17. StatefulSets|17) StatefulSets وقواعد البيانات]]
- [[#18. Jobs and CronJobs|18) Jobs و CronJobs]]
- [[#19. Security RBAC, ServiceAccounts and NetworkPolicies|19) Security]]
- [[#20. Dashboard and Headlamp|20) لوحات التحكم]]
- [[#21. Resources and Tools|21) المصادر والأدوات واللابات]]

---

## 1. Control Plane Components

> [!question] لماذا؟
> الـ Cluster ليس مجرد أجهزة تشغّل حاويات. لا بد من جهة تحفظ ==الحالة المطلوبة (Desired State)== وتقارنها بالحالة الفعلية وتصحح الفرق باستمرار. هذه الجهة هي الـ **Control Plane**، وهي العقل المدبر لكل عملية داخل الـ Cluster.

### ⚙️ كيف تعمل؟

| المكوّن | الوظيفة |
| --- | --- |
| `kube-apiserver` | بوابة الدخول الوحيدة: مصادقة ← تفويض ← تحقق ← قراءة/كتابة في etcd |
| `etcd` | مخزن key-value موزع يحفظ حالة الـ Cluster كاملة |
| `kube-scheduler` | يختار أنسب Node لكل Pod جديد |
| `kube-controller-manager` | حلقات تحكم تقارن المطلوب بالفعلي وتصحح الفرق |
| `cloud-controller-manager` | منطق خاص بمزود السحابة (LoadBalancer، Routes، Nodes) |

#### 🔄 تدفق إنشاء Pod من الأمر حتى التشغيل
1. `kubectl` يرسل طلب REST إلى **kube-apiserver** → مصادقة وتحقق.
2. الـ API Server ينشئ كائن Pod **بدون `nodeName`** ويحفظه في etcd.
3. الـ **Scheduler** يراقب الـ API باستمرار، فيرى Pod بلا Node:
   - **Filtering**: استبعاد الـ Nodes التي لا تملك الموارد المطلوبة.
   - **Ranking**: إعطاء درجة من ==0 إلى 10== لكل Node متبقية (مثل مقدار الموارد الحرة بعد وضع الـ Pod).
4. الـ Scheduler يعيد اسم الـ Node الفائزة للـ API عبر **Binding object** → يُحفظ في etcd.
5. الـ API Server يمرر التعليمات إلى **kubelet** على الـ Node المختارة.
6. الـ kubelet يطلب من **Container Runtime** سحب الصورة وتشغيل الحاوية.
7. الـ kubelet يرفع الحالة للـ API Server → تُحدَّث في etcd. ونفس النمط يتكرر مع كل تغيير.

> [!important] قاعدة ذهبية
> ==kube-apiserver هو المكوّن الوحيد الذي يتحدث مع etcd مباشرة==.
> الـ Scheduler والـ Controller Manager والـ kubelet كلهم يعملون **عبره** ولا يلمسون etcd أبدًا.

#### 🎛️ ما الذي يتحكم فيه الـ Controller Manager؟
حلقات مستقلة تعمل بالتوازي، أشهرها: **Node Controller** (تصرف عند سقوط Node)، **ReplicaSet Controller** (ضبط عدد النسخ)، **Endpoints Controller**، ومسؤولو **Service Accounts** و **API Tokens**.

#### 📂 أين أجد إعدادات كل مكوّن؟
- **مع kubeadm**: كل مكوّن يعمل كـ Pod في namespace `kube-system`، وملفه في `/etc/kubernetes/manifests/`.
- **بدون kubeadm (Hard Way)**: خدمة systemd في `/etc/systemd/system/`.
- في الحالتين: العملية نفسها تظهر بـ `ps aux | grep <component>`.

### 🔑 الكود الأساسي
```bash
kubectl get pods -n kube-system
cat /etc/kubernetes/manifests/kube-apiserver.yaml
ps -aux | grep kube-apiserver
```

> [!tip] خيارات الـ API Server الكثيرة
> معظمها **شهادات TLS** لتأمين الاتصال بين المكونات، بالإضافة إلى `--etcd-servers` الذي يحدد عنوان etcd. لا تحتاج حفظها الآن؛ارجع للملف عند دراسة الشهادات.

> [!example]- 📄 أوامر فحص كل المكونات — اضغط للفتح
> ```bash
> # نظرة عامة على مكونات الـ Control Plane
> kubectl get pods -n kube-system
> kubectl get pods -n kube-system -o wide
>
> # 1) kube-apiserver
> cat /etc/kubernetes/manifests/kube-apiserver.yaml
> cat /etc/systemd/system/kube-apiserver.service   # التثبيت اليدوي
> ps -aux | grep kube-apiserver
>
> # 2) kube-controller-manager
> cat /etc/kubernetes/manifests/kube-controller-manager.yaml
> cat /etc/systemd/system/kube-controller-manager.service
> ps -aux | grep kube-controller-manager
>
> # 3) kube-scheduler
> cat /etc/kubernetes/manifests/kube-scheduler.yaml
> ps -aux | grep kube-scheduler
>
> # 4) kubelet (على كل Node)
> ps -aux | grep kubelet
> systemctl status kubelet
>
> # 5) kube-proxy
> kubectl get daemonset -n kube-system
> kubectl get pods -n kube-system -o wide | grep proxy
> ```

> [!example]- 📄 etcd والنسخ الاحتياطي (etcdctl) — اضغط للفتح
> ```bash
> # الأداة الرسمية لإدارة etcd: snapshot / restore
> export ETCDCTL_API=3
>
> # أخذ نسخة احتياطية
> etcdctl snapshot save /tmp/etcd-backup.db \
>   --endpoints=https://127.0.0.1:2379 \
>   --cacert=/etc/kubernetes/pki/etcd/ca.crt \
>   --cert=/etc/kubernetes/pki/etcd/server.crt \
>   --key=/etc/kubernetes/pki/etcd/server.key
>
> # التحقق من النسخة
> etcdctl snapshot status /tmp/etcd-backup.db --write-out=table
>
> # الاستعادة (بعد إيقاف الـ API Server)
> etcdctl snapshot restore /tmp/etcd-backup.db --data-dir=/var/lib/etcd-restore
> ```
> **ماذا تلاحظ؟**
> - الشهادة والمفتاح ضروريان لأن اتصال etcd مؤمَّن بـ TLS.
> - الاستعادة تُنشئ مجلد بيانات جديدًا، ثم تعدّل `--data-dir` في ملف `kube-apiserver.yaml` ليشير إليه.

---

## 2. Worker Node Components

> [!question] لماذا؟
> الـ Control Plane تقرر، لكن ==التنفيذ الفعلي يحدث على الـ Worker Nodes==. كل Node تحتاج ثلاثة أشياء: محرّك يشغّل الحاويات، ووكيل يستقبل الأوامر ويراقب، ومكوّن يضبط قواعد الشبكة.

### ⚙️ كيف تعمل؟

| المكوّن               | الدور                                                               |
| --------------------- | ------------------------------------------------------------------- |
| **Container Runtime** | تشغيل الحاويات فعليًا (containerd أو CRI-O) عبر واجهة **CRI**       |
| **kubelet**           | وكيل على كل Node: يسجّل الـ Node، ينفذ أوامر الـ Pods، ويرفع الحالة |
| **kube-proxy**        | يكتب قواعد الشبكة (iptables/IPVS) لتوجيه الترافيك إلى الـ Pods      |
| **Addons**            | إضافات خارجية: DNS، Dashboard، Metrics، Logging                     |

#### 🚢 الـ kubelet بالتفصيل
تشبيه الكورس: الـ kubelet هو ==قبطان السفينة==:
1. يسجّل الـ Node لدى الـ Cluster (الأوراق الرسمية للانضمام).
2. نقطة الاتصال الوحيدة مع الـ Control Plane.
3. يطلب من الـ Container Runtime سحب الصورة وتشغيل الحاوية.
4. يراقب حالة الـ Pods ويرسل تقارير دورية للـ API Server.

> [!warning] الفرق المهم في التثبيت
> `kubeadm` ينشر باقي المكونات تلقائيًا، لكنه ==لا ينشر الـ kubelet==.
> الـ kubelet يجب تثبيته **يدويًا على كل Node**: تنزيل الملف، فك الضغط، وتشغيله كخدمة.

#### 🌐 الـ kube-proxy بالتفصيل
1. حل الـ **Pod Network** يجعل كل Pod يصل لكل Pod عبر شبكة افتراضية تمتد على كل الـ Nodes.
2. لكن IPs الـ Pods ==متغيرة==، لذلك نستخدم **Service** باسم ثابت.
3. الـ Service **ليس حاوية** ولا يملك واجهة شبكة — إنه كائن افتراضي يعيش في ذاكرة Kubernetes فقط.
4. هنا يأتي دور kube-proxy: عملية على **كل Node** تراقب الـ Services الجديدة وتكتب قواعد **iptables** تحوّل الترافيك المتجه إلى IP الخدمة (مثل `10.96.0.12`) إلى IP الـ Pod الحقيقي (مثل `10.32.0.15`).
5. يُنشر عبر kubeadm كـ **DaemonSet** → ==Pod واحد على كل Node== تلقائيًا.

#### 🧩 الـ Addons
| الإضافة                   | الوظيفة                                            |
| ------------------------- | -------------------------------------------------- |
| **Cluster DNS (CoreDNS)** | يعطي أسماء DNS لكائنات الـ Cluster — إلزامي عمليًا |
| **Dashboard**             | واجهة ويب لإدارة الـ Cluster                       |
| **Metrics / Monitoring**  | جمع مقاييس الحاويات وتخزينها مركزيًا               |
| **Logging**               | جمع اللوجات مركزيًا للتحليل                        |

### 🔑 الكود الأساسي
```bash
ps -aux | grep kubelet
systemctl status kubelet
kubectl get daemonset -n kube-system
crictl ps            # الحاويات من منظور الـ CRI
```

> [!example]- 📄 أوامر تشخيص الـ Worker Node — اضغط للفتح
> ```bash
> # حالة الـ Node من منظور الـ Control Plane
> kubectl get nodes -o wide
> kubectl describe node <node-name>
>
> # الـ kubelet
> systemctl status kubelet
> journalctl -u kubelet -f          # لوجات مباشرة
> cat /var/lib/kubelet/config.yaml  # إعدادات الـ kubelet
>
> # الـ Container Runtime عبر CRI
> crictl ps          # الحاويات العاملة
> crictl images      # الصور المحمّلة
> crictl pods        # الـ Pods من منظور الـ runtime
>
> # kube-proxy والـ DNS
> kubectl get daemonset -n kube-system
> kubectl get pods -n kube-system -o wide
> kubectl logs -n kube-system <kube-proxy-pod>
> ```
> **ماذا تلاحظ؟**
> - `crictl` يعمل حتى لو كان الـ API Server معطلًا — أداة تشخيص أساسية.
> - `kubectl describe node` يعرض الموارد المتاحة، والـ Taints، والـ Pods المجدولة عليه.

---

## 3. kubectl and minikube

> [!question] لماذا؟
> تحتاج بيئة تدريب آمنة على جهازك بدل Cluster إنتاجي. **minikube** يشغّل Cluster كامل داخل حاوية Docker، و**kubectl** هي الأداة التي تخاطب بها الـ API Server في أي Cluster.

### ⚙️ كيف تعمل؟
1. `kubectl` يقرأ ملف **kubeconfig** (`~/.kube/config`) ليعرف عنوان الـ Cluster والشهادات والـ Context الحالي.
2. كل أمر يتحول إلى طلب REST إلى الـ API Server — لا يوجد اتصال مباشر بالـ Nodes.
3. `minikube start --driver=docker` ينشئ حاوية تعمل كـ Node كاملة بداخلها كل المكونات.
4. `minikube ssh` يدخلك إلى تلك الـ Node لتفحص الشبكة والحاويات من الداخل.

```mermaid
flowchart LR
    U(["💻 kubectl / REST API<br/>Dashboard"]) --> API

    subgraph Cluster["☸️ Kubernetes Cluster"]
        subgraph CP["Control Plane"]
            direction TB
            API["⚡ kube-apiserver"]
            ETCD[("🗄️ etcd<br/>(Persistence Store)")]
            SCH["🧭 kube-scheduler"]
            CM["⚙️ kube-controller-manager"]
            CCM["☁️ cloud-controller-manager<br/>(optional)"]

            API <--> ETCD
            SCH <--> API
            CM <--> API
            CCM <-.-> API
        end

        Cloud(("☁️ Cloud Provider<br/>API"))
        CCM --> Cloud

        subgraph WN["🖥️ Worker Node(s)"]
            direction LR
            KL["🚢 kubelet"]
            CRI["📦 Container Runtime<br/>(containerd / CRI-O)"]
            KP["🌐 kube-proxy"]

            subgraph Pods["Pods"]
                direction TB
                P1["🟦 Pod 1"]
                P2["🟦 Pod 2"]
            end

            KL --> CRI
            CRI --> Pods
            KP -.->|"iptables / IPVS"| Pods
        end

        API <--> KL
        API <--> KP
    end

    classDef client fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#f8fafc
    classDef api fill:#1e3a8a,stroke:#60a5fa,stroke-width:2.5px,color:#eff6ff
    classDef cpComp fill:#1e1b4b,stroke:#818cf8,stroke-width:1.5px,color:#e0e7ff
    classDef etcdStyle fill:#3b0764,stroke:#c084fc,stroke-width:2px,color:#f3e8ff
    classDef cloudStyle fill:#0c4a6e,stroke:#38bdf8,stroke-width:1.5px,color:#e0f2fe
    classDef wnComp fill:#042f2e,stroke:#2dd4bf,stroke-width:1.5px,color:#ccfbf1
    classDef podStyle fill:#064e3b,stroke:#34d399,stroke-width:1.5px,color:#d1fae5

    class U client
    class API api
    class SCH,CM,CCM cpComp
    class ETCD etcdStyle
    class Cloud cloudStyle
    class KL,CRI,KP wnComp
    class P1,P2 podStyle

    style Cluster fill:#0b1120,stroke:#475569,stroke-width:2px,color:#e2e8f0
    style CP fill:#0f172a,stroke:#60a5fa,stroke-width:1.5px,stroke-dasharray: 6 4,color:#bfdbfe
    style WN fill:#0f172a,stroke:#2dd4bf,stroke-width:1.5px,color:#99f6e4
    style Pods fill:#022c22,stroke:#34d399,stroke-width:1px,stroke-dasharray: 4 3,color:#a7f3d0
```

### 🔑 الكود الأساسي
```bash
minikube start --driver=docker
kubectl cluster-info
kubectl get nodes
kubectl get all
```

> [!tip] أداة اكتشاف لا غنى عنها
> `kubectl explain pod.spec` يعرض لك حقول أي كائن وشرحها من داخل الأداة نفسها — أسرع من البحث في الموقع أثناء الامتحان.
> ```bash
> kubectl api-resources          # كل أنواع الكائنات واختصاراتها
> kubectl explain pod.spec.containers
> ```

> [!example]- 📄 التثبيت والتشغيل الكامل — اضغط للفتح
> ```bash
> # تثبيت kubectl على Linux
> # https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
> kubectl version --client
>
> # تشغيل الـ Cluster
> minikube start --driver=docker
> minikube start --driver=docker --kubernetes-version=latest
> minikube start --container-runtime=cri-o     # بديل runtime
>
> # التحقق والحالة
> minikube status
> minikube version
> kubectl cluster-info
> kubectl get nodes
> kubectl version -o yaml
>
> # الإضافات والواجهة
> minikube addons list
> minikube addons enable metrics-server
> minikube dashboard
>
> # الدخول إلى الـ Node نفسها
> minikube ssh
>
> # التنظيف
> minikube stop
> minikube delete
> ```

> [!example]- 📄 أول Deployment ومخرجاته المفيدة — اضغط للفتح
> ```bash
> kubectl create deployment nginx-web --image=nginx
> kubectl get deployments
> kubectl get pods
> kubectl get services
> kubectl get all
> kubectl scale deployment nginx-web --replicas=3
> kubectl get replicaset
> kubectl delete deployment --all
> ```
> **المخرجات المختصرة:**
> ```text
> NAME                        READY   UP-TO-DATE   AVAILABLE   AGE
> deployment.apps/nginx-web   1/1     1            1           4h22m
>
> NAME                                   DESIRED   CURRENT   READY   AGE
> replicaset.apps/nginx-web-5b757f798d   1         1         1         4h22m
>
> NAME                             READY   STATUS    RESTARTS   AGE
> pod/nginx-web-5b757f798d-rrw7r   1/1     Running   1          4h22m
>
> NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
> service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   4h38m
> ```
> **ماذا تلاحظ؟**
> - الـ Deployment لم ينشئ Pods مباشرة، بل أنشأ **ReplicaSet** وهو الذي أنشأ الـ Pods.
> - اسم الـ Pod = `اسم الـ Deployment` + `hash الـ ReplicaSet` + ` لاحقة عشوائية`.
> - خدمة `kubernetes` موجودة دائمًا في كل Cluster: نوعها ClusterIP وعنوانها `10.96.0.1:443` — وهي واجهة الـ API Server من داخل الـ Cluster.
> - عند التوسيع إلى 3 تتغير أرقام ReplicaSet فقط، ولا يتغير اسمه لأن الـ Pod Template لم يتغير.

> [!example]- 📄 minikube من منظور Docker — اضغط للفتح
> ```bash
> docker container ls
> docker rmi -f <image-id>     # حذف صورة محلية عند الحاجة
> ```
> **المخرجات المختصرة:**
> ```text
> CONTAINER ID   IMAGE                                 NAMES
> 227db7af4067   gcr.io/k8s-minikube/kicbase:v0.0.42   minikube
> PORTS: 127.0.0.1:32768->22/tcp, 32769->2376/tcp, 32771->8443/tcp ...
> ```
> **ماذا تلاحظ؟** الـ Cluster كله ==حاوية Docker واحدة== على جهازك؛ المنفذ 22 للـ SSH و8443 للـ API Server. لذلك `minikube delete` يزيل كل شيء دفعة واحدة.

---

## 4. Pods

> [!question] لماذا؟
> Kubernetes ==لا ينشر الحاويات مباشرة== على الـ Nodes، بل يغلفها داخل كائن اسمه **Pod** — أصغر وحدة يمكن إنشاؤها وإدارتها. هذا الغلاف يمنحك تلقائيًا ما كنت ستبنيه يدويًا مع Docker: شبكة مشتركة، تخزين مشترك، ومصير واحد للحاويات المرتبطة.

### ⚙️ كيف تعمل؟
1. الـ Pod = نسخة واحدة من تطبيقك، والعلاقة المعتادة ==1:1 مع حاوية التطبيق==.
2. **التوسيع**: tăng عدد الـ Pods وليس عدد الحاويات داخل نفس الـ Pod. للتخفيض: احذف Pods.
3. لو امتلأت الـ Node → تُنشر Pods جديدة على Node أخرى (الـ Scheduler يتولى ذلك).
4. الـ Pod **Ephemeral**: يُحذف ويُنشأ فيتغير IPه — لذلك الوصول الخارجي يكون عبر [[#8. Services|Service]] لاحقًا.
5. هيكل الملف ثابت: `apiVersion: v1` + `kind: Pod` + `metadata` + `spec.containers`.

> [!info] ماذا يوفر لك الـ Pod مقارنة بـ Docker الخام؟
> بدون Pods كنت ستحتاج يدويًا: ربط الشبكات بين حاوية التطبيق والـ Helper، إنشاء Volumes مشتركة، مراقبة الحاوية الأساسية وقتل المساعد عند موتها، وإعادة إنشاء الاثنين معًا.
> ==الـ Pod يفعل كل هذا تلقائيًا==: الحاويات بداخله تشترك في الشبكة (تتخاطب عبر `localhost`)، والتخزين، والمصير (تُنشأ معًا وتُحذف معًا).

### 🔑 الكود الأساسي
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
    type: front-end
spec:
  containers:
    - name: nginx-container
      image: nginx
```

> [!example]- 📄 أول Pod: المانيفست + الأوامر + المخرجات المفيدة — اضغط للفتح
> ```yaml
> # helloword-pod.yml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: nginx
> spec:
>   containers:
>     - name: nginx
>       image: nginx:latest
>       ports:
>         - containerPort: 80
> ```
> ```bash
> # الطريقة السريعة (Imperative)
> kubectl run nginx --image=nginx
>
> # توليد ملف YAML بدون إنشاء (قالب جاهز للتعديل)
> kubectl run redis --image=redis123 --dry-run=client -o yaml > redis.yml
>
> # الطريقة بالملف
> kubectl apply -f helloword-pod.yml
> kubectl get pods
> kubectl get pod -o wide          # يظهر الـ IP والـ Node
> kubectl describe pod nginx
> kubectl get pod nginx -o json
> kubectl logs nginx
> kubectl exec -it nginx -- /bin/bash
> kubectl delete pod nginx
> ```
> **مختصر `kubectl describe pod nginx`:**
> ```text
> Node:       minikube/192.168.58.2
> Status:     Running
> IP:         10.244.0.3
> QoS Class:  BestEffort
> Conditions: PodScheduled=True, Initialized=True, Ready=True, ContainersReady=True
> Events:
>   Scheduled  default-scheduler  Successfully assigned default/nginx to minikube
>   Pulling    kubelet            Pulling image "nginx:latest"
>   Pulled     kubelet            Successfully pulled image
>   Created    kubelet            Created container: nginx
>   Started    kubelet            Started container nginx
> ```
> **ماذا تلاحظ؟**
> - ترتيب الـ Events يحكي القصة كاملة: ==Scheduler يعيّن الـ Node ← kubelet يسحب الصورة ← ينشئ الحاوية ← يشغلها==.
> - الـ IP من شبكة الـ Pods الداخلية (`10.244.x.x`) — لا يمكن الوصول إليه من جهازك مباشرة.
> - `QoS: BestEffort` لأننا لم نحدد requests/limits للموارد.
> - قسم Events هو ==أول مكان تنظر فيه== عند أي مشكلة (ImagePullBackOff، Pending، CrashLoop...).

#### 🧩 Multi-Container Pod (نمط الـ Sidecar)

حالة الاستخدام: حاوية مساعدة تدعم التطبيق (تجهيز محتوى، معالجة ملفات، سحب بيانات) وتعيش معه في نفس الـ Pod. في اللاب التالي: حاوية **Ubuntu** تكتب ملف `index.html` في Volume مشترك، وحاوية **Nginx** تخدمه — تخاطبها عبر `localhost` مباشرة.


> [!example]- 📄 لاب الـ Multi-Container كاملًا (شرح + Mermaid + مانيفست + أوامر) — اضغط للفتح
>
> #### 🔗 طرق التواصل داخل Multi-Container Pod
> تتواصل الحاويات داخل نفس الـ Pod عبر ثلاث آليات مشتركة:
> - **Shared Network Namespace:** نفس الـ IP وتتخاطب عبر `localhost`.
> - **Shared Storage Volumes:** مشاركة الملفات عبر Volume مشترك.
> - **Shared Process Namespace:** مشاركة مساحة العمليات (عند تفعيلها).
>
> ```mermaid
> graph LR
>     subgraph Node[Kubernetes Node]
>         subgraph Pod[Pod: multi-pod]
>             C1["nginx-container<br/>/usr/share/nginx/html"]
>             C2["ubuntu-container<br/>/pod-data"]
>         end
>         V[("Volume: shared-data<br/>(emptyDir)")]
>     end
>     C2 -->|writes index.html| V
>     V -->|reads index.html| C1
> ```
>
> #### 🏛️ أنماط التصميم الثلاثة (Multi-Container Design Patterns)
>
> | النمط | الدور باختصار | مثال عملي |
> | --- | --- | --- |
> | **Sidecar** | حاوية إضافية ==تعزّز وتوسّع== وظائف الحاوية الأساسية | التطبيق يكتب اللوجات في Volume مشترك، والـ Sidecar يرفعها إلى Bucket |
> | **Ambassador** | ==Proxy== يربط الحاوية الأساسية بالعالم الخارجي عبر `localhost` | التطبيق يتصل بـ `localhost` والـ Ambassador يوجّه الاتصال لقاعدة بيانات Dev / Test / Prod |
> | **Adapter** | ==تحوّل وتوحّد== مخرجات الحاوية الأساسية لصيغة قياسية | تحويل لوجات أو مقاييس تطبيق قديم إلى صيغة يفهمها Prometheus |
>
> ```mermaid
> graph TB
>     subgraph S[Sidecar Pattern]
>         direction LR
>         SA["App Container<br/>Writes logs"] --> SF[("Shared Filesystem")]
>         SF --> SS["Sidecar<br/>Sends logs to bucket"]
>     end
>
>     subgraph AM[Ambassador Pattern]
>         direction LR
>         AA["App Container<br/>Connects via localhost"] --> AMB["Ambassador<br/>Network Proxy"]
>         AMB --> DB1[(Production)]
>         AMB --> DB2[(Test)]
>         AMB --> DB3[(Local)]
>     end
>
>     subgraph AD[Adapter Pattern]
>         direction LR
>         ADA["App Container<br/>Raw output"] --> ADP["Adapter<br/>Transforms output"]
>         ADP --> EXT["Monitoring / External System"]
>     end
> ```
>
> #### 📄 المانيفست والأوامر العملية
>
> ```yaml
> # multi-pod.yml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: multi-pod
> spec:
>   restartPolicy: Never          # لا تعُد تشغيل الحاويات تلقائيًا
>   volumes:
>     - name: shared-data         # Volume مشترك بين الحاويتين
>       emptyDir: {}
>   containers:
>     - name: nginx-container     # تخدم المحتوى
>       image: nginx
>       volumeMounts:
>         - name: shared-data
>           mountPath: /usr/share/nginx/html
>     - name: ubuntu-container    # تكتب المحتوى ثم تنتهي
>       image: ubuntu
>       volumeMounts:
>         - name: shared-data
>           mountPath: /pod-data
>       command: ["/bin/sh"]
>       args: ["-c", "echo 'Hello, World!!!' > /pod-data/index.html"]
> ```
> ```bash
> kubectl apply -f multi-pod.yml
> kubectl exec -it multi-pod -c nginx-container -- /bin/bash
> curl localhost        # من داخل حاوية nginx → Hello, World!!!
>
> # أسماء كل الحاويات داخل الـ Pod
> kubectl get pods multi-pod -o jsonpath='{.spec.containers[*].name}'
> ```
> **ماذا تلاحظ؟**
> - `-c` ضرورية مع `exec` لتحديد الحاوية المستهدفة داخل الـ Pod.
> - حاوية Ubuntu حالتها ==Completed== (أنهت مهمتها وخرجت) بينما nginx مستمرة — الـ READY يظهر `1/2` وهذا طبيعي هنا.
> - الملف ظهر عند nginx فورًا لأن الاثنين يشتركان في نفس الـ Volume — تفاصيل emptyDir في [[#14. Storage|قسم التخزين]].
> - أنماط التصميم الشهيرة (Sidecar / Ambassador / Adapter): [The Distributed System Toolkit Patterns](https://kubernetes.io/blog/2015/06/the-distributed-system-toolkit-patterns/)


---

## 5. Labels, Selectors and Annotations

> [!question] لماذا؟
> مع الوقت ستملك مئات أو آلاف الكائنات (Pods، Services، Deployments...). تحتاج طريقة ==للتجميع والفلترة==: حسب التطبيق، الوظيفة، البيئة، المسؤول. والأهم: Kubernetes نفسها تستخدم هذه الآلية **داخليًا** لربط الكائنات ببعضها (ReplicaSet يكتشف الـ Pods، وService يكتشف أهدافه).

### ⚙️ كيف تعمل؟
1. **Labels**: خصائص `key: value` تُضاف تحت `metadata.labels` — بأي عدد تريد.
2. **Selectors**: شروط فلترة تُطابق الـ Labels، سواء في `kubectl get -l` أو داخل كائن آخر.
3. عوامل الفلترة المدعومة:

| العامل | المعنى | مثال |
| --- | --- | --- |
| `=` أو `==` | يساوي | `-l env=production` |
| `!=` | لا يساوي | `-l owner!=MohamedAdel` |
| `in` | ضمن قائمة | `-l 'release in (prod,dev)'` |
| `notin` | خارج قائمة | `-l 'release notin (prod)'` |
| `key` | المفتاح موجود | `-l release` |
| `!key` | المفتاح غير موجود | `-l '!release'` |

4. **Annotations**: بيانات وصفية ==للمعلومات فقط== (إصدار البناء، بيانات التواصل، تكاملات أدوات) — لا تُستخدم في الفلترة إطلاقًا.

> [!warning] أشهر خطأ للمبتدئين: مكانا الـ Labels
> في ملف ReplicaSet/Deployment توجد Labels في **مكانين**:
> - `metadata.labels` →.labels الـ ReplicaSet **نفسه** (يستخدمها كائن آخر ليكتشفه).
> - `spec.template.metadata.labels` → labels الـ **Pods** التي سينشئها.
> الـ `selector.matchLabels` يجب أن يطابق ==labels الـ template== وليس labels الكائن الأب.

### 🔑 الكود الأساسي
```yaml
metadata:
  name: nginx
  labels:
    env: production
    owner: MohamedAdel
    webserver: nginx
    country: EG
```
```bash
kubectl get pods --show-labels
kubectl get pods -l owner=MohamedAdel
kubectl get pods -l 'release in (prod,dev),owner in (MohamedAdel)'
```

> [!example]- 📄 لاب الـ Labels كاملًا (مانيفست + أوامر + مخرجات) — اضغط للفتح
> ```yaml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: nginx
>   labels:
>     env: production
>     owner: MohamedAdel
>     webserver: nginx
>     country: EG
> spec:
>   containers:
>     - name: nginx
>       image: nginx:latest
>       ports:
>         - containerPort: 80
> ```
> ```bash
> # إضافة وتعديل وحذف Labels على كائن حي
> kubectl label pod nginx owner=MohamedAdel
> kubectl label pod nginx release=dev
> kubectl label pod nginx release=prod --overwrite   # تعديل قيمة موجودة
> kubectl label pod nginx release-                   # حذف الـ Label
>
> # العرض والفلترة
> kubectl get pods --show-labels
> kubectl get pods --selector owner=MohamedAdel
> kubectl get pods -l owner=MohamedAdel              # نفس الشيء باختصار
> kubectl get pods -l owner!=MohamedAdel
> kubectl get pods -l 'release in (prod, dev), owner in (MohamedAdel)'
> kubectl get pods -l 'release notin (prod), owner in (MohamedAdel)'
> ```
> **مختصر المخرجات:**
> ```text
> $ kubectl get pods --show-labels
> nginx   1/1   Running   owner=MohamedAdel,release=dev
>
> $ kubectl get pods -l owner!=MohamedAdel
> No resources found in default namespace.
>
> $ kubectl get pods -l 'release in (prod, dev), owner in (MohamedAdel)'
> nginx   1/1   Running
>
> $ kubectl get pods -l 'release in (prod), owner in (MohamedAdel)'
> No resources found in default namespace.
> ```
> **ماذا تلاحظ؟**
> - الشروط المتعددة في `-l` واحدة تُجمع بـ **AND** — يجب تحققها كلها.
> - `in (prod)` لم تطابق لأن القيمة الفعلية `dev` — الفلترة حرفية على القيم.
> - ضع التعبير بين علامات تنصيص دائمًا حتى لا يفسر الـ shell الأقواس والمسافات.

> [!example]- 📄 Annotations: مثال كامل — اضغط للفتح
> ```yaml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: nginx
>   labels:
>     app: nginx
>   annotations:
>     build-version: "1.4.2"
>     owner-email: "team@example.com"
>     imageregistry: "https://hub.docker.com/"
> spec:
>   containers:
>     - name: nginx
>       image: nginx:latest
> ```
> ```bash
> kubectl annotate pod nginx build-version=1.4.3 --overwrite
> kubectl describe pod nginx | grep -A5 Annotations
> ```
> **ماذا تلاحظ؟** Annotations تقبل قيمًا طويلة وروابط ونصوصًا حرة (عكس Labels المقيدة بـ 63 حرفًا وبصيغة محددة)، ولا يمكن الفلترة بها بـ `-l`.

---

## 6. ReplicaSet and Deployment

> [!question] لماذا؟
> الـ Pod وحده ==لا يعيد إنشاء نفسه== إذا مات. نحتاج متحكمًا يحافظ على عدد النسخ المطلوب، يستبدل الفاشلة تلقائيًا (Self-Healing)، ويتيح التوسيع والتحديث المتدرج والتراجع. الحل على ثلاث طبقات:

```mermaid
graph LR
    D[Deployment] -->|ينشئ ويدير| RS[ReplicaSet]
    RS -->|يحافظ على العدد| P1[Pod 1]
    RS --> P2[Pod 2]
    RS --> P3[Pod 3]
```

### ⚙️ كيف تعمل؟
1. **ReplicationController** (الجيل القديم): يحافظ على عدد نسخ — بلا `selector` إلزامي.
2. **ReplicaSet** (البديل الحديث): نفس الدور + `selector.matchLabels` إلزامي، ويستطيع ==تبنّي Pods موجودة== تطابق الـ selector حتى لو لم ينشئها.
3. **Deployment**: يدير ReplicaSets ويضيف ما لا يملكه الـ RS: ==Rolling Updates، Rollback، وسجل مراجعات==.
4. الـ RS يراقب الـ Pods عبر الـ Labels باستمرار: نقص العدد → ينشئ بديلًا فورًا، زاد → يحذف الفائض.
5. اسم الـ Pod يوضح النسب: `webserver-7588cb4b59-x9vzb` = اسم Deployment + hash الـ RS + لاحقة عشوائية.

|                   | ReplicationController            | ReplicaSet                                              |
| ----------------- | -------------------------------- | ------------------------------------------------------- |
| apiVersion        | `v1`                             | `apps/v1`                                               |
| selector          | اختياري (يستنتج من الـ template) | ==إلزامي== (`matchLabels`)                              |
| تبنّي Pods موجودة | لا                               | نعم                                                     |
| الاستخدام اليوم   | مهجور                            | عبر Deployment غالبًا                                   |
| نوع الـ Selector  | Equality-based فقط               | يدعم ==Set-based== (`matchLabels` / `matchExpressions`) |

> [!tip] ملاحظتان عمليتان
> - تعديل الصورة في **ReplicaSet** وحده ==لا يعيد إنشاء الـ Pods القديمة== (فقط الجديدة عند إنشائها) — لهذا نستخدم Deployment للتحديثات.
> - `kubectl scale` يغيّر الكائن الحي فقط ولا يحدّث ملفك — سيبقى الملف قديمًا. الأفضل: عدّل `replicas` في الملف ثم `kubectl apply`.

### 🔑 الكود الأساسي
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webserver
spec:
  replicas: 4
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web          # يجب أن يطابق matchLabels أعلاه
    spec:
      containers:
        - name: web
          image: nginx:latest
          ports:
            - containerPort: 80
```

> [!example]- 📄 ReplicationController كاملًا — اضغط للفتح
> ```yaml
> # rc-definition.yml
> apiVersion: v1
> kind: ReplicationController
> metadata:
>   name: myapp-rc
>   labels:
>     app: myapp
>     type: front-end
> spec:
>   replicas: 3
>   template:
>     metadata:
>       name: myapp-pod
>       labels:
>         app: myapp
>         type: front-end
>     spec:
>       containers:
>         - name: nginx-container
>           image: nginx
> ```
> ```bash
> kubectl create -f rc-definition.yml
> kubectl get replicationcontroller
> kubectl get pods
> kubectl delete rc myapp-rc
> ```

> [!example]- 📄 ReplicaSet كاملًا + التوسيع — اضغط للفتح
> ```yaml
> # replicaset-definition.yml
> apiVersion: apps/v1
> kind: ReplicaSet
> metadata:
>   name: myapp-replicaset
>   labels:
>     app: myapp
>     type: front-end
> spec:
>   replicas: 3
>   selector:
>     matchLabels:
>       type: front-end
>   template:
>     metadata:
>       name: myapp-pod
>       labels:
>         app: myapp
>         type: front-end
>     spec:
>       containers:
>         - name: nginx-container
>           image: nginx
> ```
> ```bash
> kubectl create -f replicaset-definition.yml
> kubectl get replicaset
> kubectl get pods
>
> # التوسيع — ثلاث طرق
> # 1) عدّل replicas في الملف ثم:
> kubectl replace -f replicaset-definition.yml
> # 2) من الملف مباشرة:
> kubectl scale --replicas=6 -f replicaset-definition.yml
> # 3) بالاسم:
> kubectl scale --replicas=6 replicaset myapp-replicaset
>
> kubectl explain replicaset       # استكشاف الحقول
> kubectl delete rs myapp-replicaset
> ```
> **ماذا تلاحظ؟** حذف الـ RS يحذف كل الـ Pods التابعة له. جرّب حذف Pod واحدة فقط وهي تعمل → سترى بديلًا يُنشأ فورًا (Self-Healing).

> [!example]- 📄 Deployment عمليًا: المانيفست + Self-Healing + المخرجات — اضغط للفتح
> ```bash
> kubectl apply -f deployment.yml     # المانيفست في الكود الأساسي أعلاه
> kubectl get pods
> kubectl get all
> kubectl describe deployment webserver
>
> # تجربة الـ Self-Healing: احذف Pod وراقب
> kubectl delete pod webserver-7588cb4b59-x9vzb
> kubectl get pods
>
> # التوسيع ثم التنظيف
> kubectl scale deployment webserver --replicas=6
> kubectl delete deployment webserver
> ```
> **مختصر `kubectl describe deployment webserver`:**
> ```text
> Replicas:               4 desired | 4 updated | 4 total | 4 available
> StrategyType:           RollingUpdate
> RollingUpdateStrategy:  25% max unavailable, 25% max surge
> NewReplicaSet:          webserver-7588cb4b59 (4/4 replicas created)
> Events:
>   ScalingReplicaSet  deployment-controller  Scaled up replica set webserver-7588cb4b59 from 0 to 4
> ```
> **مختصر تجربة الحذف:**
> ```text
> $ kubectl delete pod webserver-7588cb4b59-x9vzb
> pod "webserver-7588cb4b59-x9vzb" deleted
>
> $ kubectl get pods
> webserver-7588cb4b59-8sf4q   1/1   Running             4m24s
> webserver-7588cb4b59-ggx6v   1/1   Running             4m24s
> webserver-7588cb4b59-qb5ql   0/1   ContainerCreating   3s     ← البديل الجديد
> webserver-7588cb4b59-x5knp   1/1   Running             4m24s
> ```
> **ماذا تلاحظ؟**
> - الـ Deployment لم ينشئ Pods مباشرة — أنشأ **ReplicaSet** وهو أنشأ الـ Pods (`Controlled By: ReplicaSet/...` في describe الـ Pod).
> - البديل الجديد يحمل ==نفس hash الـ RS== لأن الـ template لم يتغير — تغيّرت اللاحقة العشوائية فقط.
> - حذف الـ Deployment يحذف الـ RS والـ Pods كلها معه.
> - سطر `RollingUpdateStrategy` هو مدخلنا لـ [[#11. Deployment Strategies|استراتيجيات النشر]].

---

## 7. Imperative vs Declarative

> [!question] لماذا؟
> هناك أسلوبان لإدارة الكائنات، ولكلٍ مقامه:
> - **Imperative** (التاكسي 🚕): تعطي التعليمات خطوة بخطوة — "أنشئ، عدّل، احذف". سريع وممتاز ==في الامتحان== والمهام اللحظية.
> - **Declarative** (أوبر 🚗): تعلن ==الوجهة النهائية== فقط (ملف YAML بالحالة المطلوبة) والنظام يقرر كيف يصل إليها. هذا هو أسلوب الإنتاج: الملفات في Git، مراجعات، وسجل تغييرات.

### ⚙️ كيف تعمل؟
1. **أوامر مباشرة**: `run` / `create` / `expose` للإنشاء، و `edit` / `scale` / `set image` للتعديل — بلا ملفات، لكنها تعيش في سجل جلستك فقط ويصعب تتبعها.
2. **أوامر + ملفات**: `create -f` / `replace -f` / `delete -f` — الملف موثّق، لكن عليك معرفة الحالة الحالية قبل كل أمر.
3. **Declarative**: `apply -f` يقارن الملف بالحالة الحية ويطبق ==الفرق فقط== — ينشئ إن غاب الكائن ويحدّث إن وُجد، ويقبل مجلدًا كاملًا دفعة واحدة.

| الأسلوب         | المميزات (Pros)                                     | العيوب (Cons)                         |
| --------------- | --------------------------------------------------- | ------------------------------------- |
| **Imperative**  | سريع في المهام اللحظية والامتحان                    | يصعب تتبّع التغييرات، وغير Idempotent |
| **Declarative** | ==Idempotent==، مناسب لـ Git، ويحفظ الحالة المطلوبة | يتطلب كتابة وإدارة ملفات YAML         |

| الأمر | الكائن موجود | الكائن غير موجود |
| --- | --- | --- |
| `create -f` | خطأ AlreadyExists | ينشئه |
| `replace -f` | يستبدله | خطأ NotFound |
| `replace --force -f` | ==يحذف ويعيد الإنشاء== | ينشئه |
| `apply -f` | يحدّث الفرق فقط | ينشئه |

> [!warning] فخ kubectl edit
> `kubectl edit` يعدّل الكائن الحي **في ذاكرة Kubernetes فقط** — ملفك المحلي يبقى قديمًا.
> أول `apply` قادم من ملفك ==سيمسح تعديل edit بصمت==.
> الأأمن: عدّل الملف المحلي أولًا ثم `kubectl apply -f`.

> [!tip] استراتيجية الامتحان (CKA)
> - مهمة بسيطة (Pod/Deployment بصورة معينة) → أمر Imperative مباشر.
> - تعديل خاصية لكائن حي → `kubectl edit` أو `kubectl set` الأسرع.
> - متطلب معقد (حاويات متعددة، env، init containers) → ولّد قالبًا بـ `--dry-run=client -o yaml` وعدّله ثم `apply`.
> - اختصر الوقت: `alias k=kubectl` من أول الجلسة.

### 🔑 الكود الأساسي
```bash
# ولّد قالبًا بدل الكتابة من الصفر
kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx-deployment.yaml
# عدّل الملف (replicas مثلًا) ثم:
kubectl apply -f nginx-deployment.yaml
# لاحقًا: عدّل الملف مرة أخرى وطبّق نفس الأمر — يحدّث الفرق فقط
kubectl apply -f nginx-deployment.yaml
```

> [!example]- 📄 كل الأوامر الـ Imperative — اضغط للفتح
> ```bash
> # إنشاء
> kubectl run nginx --image=nginx
> kubectl create deployment nginx --image=nginx
> kubectl expose deployment nginx --port=80
>
> # تعديل الكائن الحي
> kubectl edit deployment nginx
> kubectl scale deployment nginx --replicas=5
> kubectl set image deployment nginx nginx=nginx:1.18
>
> # إدارة بالملفات (Imperative with files)
> kubectl create -f nginx.yaml
> kubectl replace -f nginx.yaml
> kubectl replace --force -f nginx.yaml   # حذف + إعادة إنشاء
> kubectl delete -f nginx.yaml
>
> # إنشاء Pod وService معه بأمر واحد
> kubectl run httpd --image=httpd:alpine --port=80 --expose
> kubectl describe svc httpd
> ```

> [!example]- 📄 مرجع أوامر الامتحان: POD / Deployment / Service — اضغط للفتح
> **الفكرتان المفتاح:**
> - `--dry-run=client` → يختبر الأمر ويتحقق منه ==بدون إنشاء أي كائن==.
> - `-o yaml` → يطبع تعريف الكائن — اجمعهما لتوليد ملفات جاهزة في ثوانٍ.
>
> ```bash
> # ===== POD =====
> kubectl run nginx --image=nginx
> kubectl run nginx --image=nginx --dry-run=client -o yaml
>
> # ===== Deployment =====
> kubectl create deployment nginx --image=nginx
> kubectl create deployment nginx --image=nginx --dry-run=client -o yaml
> kubectl create deployment nginx --image=nginx --replicas=4
> kubectl scale deployment nginx --replicas=4
> # أو ولّد الملف وعدّله ثم أنشئه:
> kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx-deployment.yaml
> kubectl create -f nginx-deployment.yaml
>
> # ===== Service: ClusterIP =====
> # expose: يستخدم labels الـ Pod تلقائيًا كـ selector ✔
> kubectl expose pod redis --port=6379 --name redis-service --dry-run=client -o yaml
> # create service: يفترض selector باسم app=redis ولا يقبل تمرير selectors ✘
> kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml
>
> # ===== Service: NodePort =====
> # expose: يستخدم labels الـ Pod لكنه لا يقبل تحديد nodePort ✘
> kubectl expose pod nginx --type=NodePort --port=80 --name=nginx-service --dry-run=client -o yaml
> # create service: يقبل nodePort لكنه لا يستخدم labels الـ Pod ✘
> kubectl create service nodeport nginx --tcp=80:80 --node-port=30080 --dry-run=client -o yaml
> ```
> **الخلاصة الموصى بها:** استخدم `kubectl expose` دائمًا (يضمن الـ selectors الصحيحة)، وإن احتجت `nodePort` محددًا → ولّد الملف به ثم ==أضف nodePort يدويًا== قبل الإنشاء.
>
> **مراجع رسمية:**
> - [kubectl commands reference](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands)
> - [kubectl conventions](https://kubernetes.io/docs/reference/kubectl/conventions/)


> [!example]- ⚡ اختصارات `kubectl` والأوامر الناقصة المهمة — اضغط للفتح
> | الاختصار | المورد | الاختصار | المورد |
> | --- | --- | --- | --- |
> | `po` | Pod | `ns` | Namespace |
> | `deploy` | Deployment | `cm` | ConfigMap |
> | `rs` | ReplicaSet | `pv` / `pvc` | PersistentVolume / Claim |
> | `sts` | StatefulSet | `svc` | Service |
> | `ds` | DaemonSet | `ing` | Ingress |
>
> ```bash
> # أوامر تشخيص وصيانة مهمة
> kubectl logs -f <pod>                        # متابعة اللوجات مباشرة (Stream)
> kubectl top nodes                            # استهلاك CPU/RAM للعقد (يتطلب metrics-server)
> kubectl top pods                             # استهلاك CPU/RAM للـ Pods
> kubectl drain <node> --ignore-daemonsets     # تفريغ Node للصيانة بأمان
> ```

---

## 8. Services

> [!question] لماذا؟
> الـ Pod له IP على شبكة داخلية (`10.244.0.2`) وجهازك خارجها → لا تصل إليه مباشرة، والدخول بـ SSH على الـ Node ليس حلًا عمليًا. والأهم: الـ Pod ==Ephemeral== يُحذف ويُنشأ فيتغير IPه.
> نحتاج **عنوانًا ثابتًا** (اسم + IP) ومنفذًا معروفًا وتوزيعًا للحمل — وهذا يحقق **Loose Coupling** بين أجزاء التطبيق: الـ Front-end لا يعرف IPs الـ Back-end، بل يعرف اسم الخدمة فقط.

### ⚙️ كيف تعمل؟
1. الـ Service **كائن افتراضي**: ليس حاوية ولا يملك واجهة شبكة — يعيش في ذاكرة Kubernetes وله ClusterIP ثابت.
2. `kube-proxy` على كل Node يراقب الخدمات الجديدة ويكتب قواعد **iptables** تحوّل الترافيك المتجه للـ ClusterIP إلى IPs الـ Pods الحقيقية ([[#2. Worker Node Components|القسم 2]]).
3. الربط بالـ Pods عبر **Labels + Selector** وليس بالأسماء ([[#5. Labels, Selectors and Annotations|القسم 5]]).
4. عدة Pods مطابقة؟ → توزيع حمل بخوارزمية **عشوائية**، ويتحدّث تلقائيًا عند إضافة/حذف أي Pod.
5. عدة Nodes؟ → نفس الـ NodePort يُفتح على ==كل الـ Nodes== دون أي إعداد إضافي.

```mermaid
graph LR
    U[خارج الـ Cluster] -->|NodeIP:30008| KP[kube-proxy / iptables]
    C[Pod داخلي] -->|myapp-service:80| KP
    KP --> P1[Pod :80]
    KP --> P2[Pod :80]
    KP --> P3[Pod :80]
```

| النوع | زيادة الوصول                 | الاستخدام |
| --- | --- | --- |
| `ClusterIP` | داخلي فقط — ==الافتراضي==    | تواصل الـ Microservices |
| `NodePort` | `NodeIP:30000–32767`         | وصول خارجي مباشر / تجارب |
| `LoadBalancer` | LB من مزود السحابة           | الإنتاج على AWS/GCP/Azure |
| `ExternalName` | alias لخدمة خارج الـ Cluster | ربط قاعدة بيانات خارجية باسم داخلي |

> [!info] Service مقابل Deployment
> الـ **Deployment** يضمن أن عدد النسخ المطلوب يعمل دائمًا. الـ **Service** يضمن أن هذه النسخ ==قابلة للوصول== بعنوان ثابت. مكملان لبعضهما وليسا بديلين.
> و**Ingress ليس نوع Service** — إنه كائن مستقل لتوجيه HTTP/HTTPS → [[#13. Ingress|القسم 13]].

#### 🔌 منافذ الـ NodePort الثلاثة

| المنفذ | مكانه | إلزامي؟ |
| --- | --- | --- |
| `targetPort` | على الـ Pod (التطبيق) | لا — يأخذ قيمة `port` افتراضيًا |
| `port` | على الـ Service نفسه | ==نعم== |
| `nodePort` | على كل Node — المدى `30000–32767` | لا — يُختار تلقائيًا |

> [!tip] أول أمر عند تشخيص خدمة لا تعمل
> ```bash
> kubectl get endpoints myapp-service
> ```
> يعرض IPs الـ Pods المطابقة فعلًا. لو القائمة **فارغة** → الـ Selector لا يطابق أي Pod (راجع الـ Labels).

### 🔑 الكود الأساسي
```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: NodePort
  ports:
    - targetPort: 80
      port: 80
      nodePort: 30008
  selector:
    app: myapp
    type: front-end
```

> [!example]- 📄 NodePort: المانيفست الكامل + الأوامر — اضغط للفتح
> ```yaml
> # service-definition.yml
> apiVersion: v1
> kind: Service
> metadata:
>   name: myapp-service
> spec:
>   type: NodePort
>   ports:
>     - targetPort: 80
>       port: 80
>       nodePort: 30008
>   selector:
>     app: myapp
>     type: front-end
> ```
> ```yaml
> # مثال ثانٍ من اللاب: منفذ مختلف على الخدمة والـ Pod
> apiVersion: v1
> kind: Service
> metadata:
>   name: webapp-service
>   namespace: default
> spec:
>   type: NodePort
>   ports:
>     - nodePort: 30080
>       port: 8080
>       targetPort: 8080
>   selector:
>     name: simple-webapp
> ```
> ```bash
> kubectl create -f service-definition.yml
> kubectl get services
> curl http://192.168.1.2:30008     # IP أي Node + نفس المنفذ
>
> # على minikube: يعطيك الرابط جاهزًا
> minikube service myapp-service --url
> ```
> **مختصر المخرجات:**
> ```text
> NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
> myapp-service   NodePort   10.101.147.69   <none>        80:30008/TCP   17s
> ```
> **ماذا تلاحظ؟**
> - `80:30008/TCP` = منفذ الخدمة : منفذ الـ Node.
> - `ports` قائمة (لاحظ الشرطة `-`) → يمكن عمل أكثر من mapping في نفس الخدمة.
> - الـ Service يعمل بنفس الشكل تمامًا سواء كان لديك Pod واحدة، أو عدة Pods، أو Pods موزعة على عدة Nodes.

> [!example]- 📄 ClusterIP كاملًا — اضغط للفتح
> ```yaml
> apiVersion: v1
> kind: Service
> metadata:
>   name: back-end
> spec:
>   type: ClusterIP        # يمكن حذفه — هو الافتراضي
>   ports:
>     - targetPort: 80
>       port: 80
>   selector:
>     app: myapp
>     type: back-end
> ```
> ```bash
> kubectl create -f service-definition.yml
> kubectl get services
> kubectl get endpoints back-end
> kubectl describe svc kubernetes    # الخدمة الافتراضية الموجودة בכל Cluster
> ```
> **ماذا تلاحظ؟**
> - لا يوجد NodePort → الخدمة ==غير مرئية من خارج الـ Cluster== إطلاقًا.
> - من داخل أي Pod تصل إليها بالاسم: `curl http://back-end`.
> - خدمة `kubernetes` (بالـ IP `10.96.0.1:443`) هي واجهة الـ API Server نفسها من داخل الـ Cluster.

> [!example]- 📄 LoadBalancer كاملًا — اضغط للفتح
> ```yaml
> apiVersion: v1
> kind: Service
> metadata:
>   name: myapp-service
> spec:
>   type: LoadBalancer
>   ports:
>     - targetPort: 80
>       port: 80
>   selector:
>     app: myapp
>     type: front-end
> ```
> ```bash
> kubectl create -f service-definition.yml
> kubectl get svc
>
> # على minikube (لا يوجد مزود سحابة):
> minikube tunnel        # يشغّل LB محلي ويعطي EXTERNAL-IP
> ```
> **ماذا تلاحظ؟**
> - الـ LoadBalancer يبني فوق NodePort الذي يبني فوق ClusterIP → الثلاثة موجودون معًا.
> - خارج السحابة يبقى `EXTERNAL-IP: <pending>` للأبد — هذا طبيعي وليس عطلًا.

> [!example]- 📄 ExternalName كاملًا — اضغط للفتح
> ```yaml
> apiVersion: v1
> kind: Service
> metadata:
>   name: external-db
> spec:
>   type: ExternalName
>   externalName: db.example.com   # عنوان الخدمة الخارجية
> ```
> ```bash
> kubectl apply -f external-db.yml
> kubectl get svc external-db
> ```
> **ماذا تلاحظ؟**
> - لا ports ولا selector ولا ClusterIP — مجرد ==CNAME في DNS==.
> - التطبيق يتصل بـ `external-db` فيُترجم الاسم إلى `db.example.com`. لا يمر أي Proxy أو Load Balancing.

> [!example]- 📄 لاب عملي: Apache و Nginx (ClusterIP + NodePort + port-forward) — اضغط للفتح
> ```yaml
> # nginx-deployment.yml
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: nginx-deployment
> spec:
>   replicas: 3
>   selector:
>     matchLabels:
>       app: nginx
>   template:
>     metadata:
>       labels:
>         app: nginx
>     spec:
>       containers:
>         - name: nginx
>           image: nginx:latest
>           ports:
>             - containerPort: 80
> ```
> ```yaml
> # apache-deployment.yml
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: apache-deployment
>   labels:
>     app: apache
> spec:
>   replicas: 7
>   selector:
>     matchLabels:
>       app: apache
>   template:
>     metadata:
>       labels:
>         app: apache
>     spec:
>       containers:
>         - name: apache
>           image: httpd:latest
>           ports:
>             - containerPort: 80
> ```
> ```bash
> # Apache خلف ClusterIP: منفذ خدمة 8080 → منفذ حاوية 80
> kubectl apply -f apache-deployment.yml
> kubectl expose deployment apache-deployment --name=apache-service --type=ClusterIP --port=8080 --target-port=80
>
> # نفق مؤقت من جهازك إلى الخدمة (للتجربة فقط)
> kubectl port-forward service/apache-service 8080:8080
> kubectl port-forward service/apache-service 8090:8080   # منفذ محلي مختلف
>
> # Nginx خلف NodePort
> kubectl apply -f nginx-deployment.yml
> kubectl expose deployment nginx-deployment --type=NodePort --port=80 --target-port=80
> kubectl get svc nginx-deployment
> minikube service nginx-deployment --url
> ```
> **مختصر المخرجات:**
> ```text
> NAME               TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
> nginx-deployment   NodePort   10.101.147.69   <none>        80:31799/TCP   17s
>
> $ minikube service nginx-deployment --url
> http://192.168.58.2:31799
> ```
> **ماذا تلاحظ؟**
> - صيغة port-forward هي `منفذ-محلي:منفذ-الخدمة` — النفق يعيش ما دام الأمر يعمل ثم يختفي. ==أداة تشخيص وليست حل نشر==.
> - `kubectl expose` يبني الـ Selector تلقائيًا من labels الـ Deployment — لهذا هو الأسرع في الامتحان.
> - منفذ الـ NodePort (31799) اختير عشوائيًا لأننا لم نحدده.

---

## 9. Namespaces and ResourceQuota

> [!question] لماذا؟
> تخيل بيتين في كل منهما ولد اسمه Mark — داخل البيت ينادونه باسمه الأول، ومن الخارج يستخدم الاسم الكامل (Mark Smith / Mark Williams). الـ **Namespaces** هي هذه البيوت: عزل بين الفرق والبيئات (dev/prod) على نفس الـ Cluster، مع ==سياسات صلاحيات وحصص موارد مستقلة== لكل بيت، فلا تعدّل على Production وأنت تعمل على Dev.

### ⚙️ كيف تعمل؟
1. الـ Namespace = Cluster افتراضي داخل الـ Cluster. أسماء الكائنات فريدة **داخل** الـ Namespace فقط.
2. الـ Namespaces الافتراضية عند إنشاء الـ Cluster:

| Namespace | الغرض |
| --- | --- |
| `default` | كل ما تنشئه بدون تحديد |
| `kube-system` | مكونات Kubernetes الداخلية (DNS، الشبكة...) — ==لا تعدّل عليها== |
| `kube-public` | موارد متاحة للجميع (مثل إعدادات الـ Cluster) |
| `kube-node-lease` | نبضات heartbeat الخاصة بالـ Nodes |

3. **التخاطب**: داخل نفس الـ Namespace → بالاسم القصير `db-service`. عبر الـ Namespaces → بالاسم الكامل:

```text
db-service.dev.svc.cluster.local
```

| الجزء | المعنى |
| --- | --- |
| `db-service` | اسم الـ Service |
| `dev` | الـ Namespace |
| `svc` | نوع الكائن (Service) |
| `cluster.local` | الدومين الافتراضي للـ Cluster |

4. سجل DNS بهذا الشكل يُنشأ ==تلقائيًا== لكل Service (بفضل CoreDNS).
5. **ResourceQuota**: سقف للاستهلاك (عدد Pods، CPU، ذاكرة) لكل Namespace — يضمن ألا يلتهم فريق موارد الباقين.

> [!warning] ليست كل الكائنات داخل Namespace
> الـ Nodes و PersistentVolumes و ClusterRoles كائنات ==على مستوى الـ Cluster كله==.
> اكتشف الفرق بنفسك: `kubectl api-resources --namespaced=false`

### 🔑 الكود الأساسي

```bash
kubectl get pods --namespace=dev        # أو اختصارًا -n dev
kubectl get pods -A                     # كل الـ Namespaces (أو --all-namespaces)

# التبديل الدائم إلى dev (بدل كتابة -n كل مرة)
kubectl config set-context $(kubectl config current-context) --namespace=dev
```

> [!example]- 📄 إنشاء Namespace و Pod بداخله — اضغط للفتح
> ```bash
> # الطريقة السريعة
> kubectl create namespace dev
>
> # أو بملف
> kubectl create -f namespace-dev.yml
> ```
> ```yaml
> # namespace-dev.yml
> apiVersion: v1
> kind: Namespace
> metadata:
>   name: dev
> ```
> ```yaml
> # pod-definition.yaml — التثبيت الدائم داخل dev
> apiVersion: v1
> kind: Pod
> metadata:
>   name: webapp-pod
>   namespace: dev          # يضمن الإنشاء في dev دائمًا
>   labels:
>     app: myapp
>     type: front-end
> spec:
>   containers:
>     - name: nginx-container
>       image: nginx
> ```
> ```bash
> kubectl create -f pod-definition.yaml --namespace=dev
> kubectl get pods -n dev
> kubectl get pods -n kube-system
>
> # التبديل الدائم ثم العودة
> kubectl config set-context $(kubectl config current-context) --namespace=dev
> kubectl get pods                                   # الآن يعرض dev
> kubectl config set-context $(kubectl config current-context) --namespace=default
> ```
> **ماذا تلاحظ؟**
> - كتابة `namespace` داخل `metadata` أأمن من الاعتماد على الـ flag — لا أحد ينشئ الـ Pod في المكان الخطأ بالغلط.
> - أمر التبديل يعدّل الـ **Context الحالي** في kubeconfig: أي (Cluster + User + Namespace).

> [!example]- 📄 ResourceQuota كاملًا — اضغط للفتح
> ```yaml
> # compute-quota.yml
> apiVersion: v1
> kind: ResourceQuota
> metadata:
>   name: compute-quota
>   namespace: dev
> spec:
>   hard:
>     pods: "10"
>     requests.cpu: "4"
>     requests.memory: 5Gi
>     limits.cpu: "10"
>     limits.memory: 10Gi
> ```
> ```bash
> kubectl create -f compute-quota.yml
> kubectl get resourcequota -n dev
> kubectl describe quota compute-quota -n dev
> ```
> **مختصر المخرجات:**
> ```text
> Name:            compute-quota
> Namespace:       dev
> Resource         Used  Hard
> --------         ----  ----
> limits.cpu       0     10
> limits.memory    0     10Gi
> pods             2     10
> requests.cpu     0     4
> requests.memory  0     5Gi
> ```
> **ماذا تلاحظ؟**
> - بعد تفعيل حصة CPU/ذاكرة، أي Pod جديد ==بلا requests/limits سيُرفض==.
> - الحصص تُحسب على الكائنات الجديدة — الموجودة قبل تفعيل الحصة لا تتأثر.
> - عمودا Used/Hard هما أول مكان تنظر فيه عند رفض إنشاء Pod بحجة `exceeded quota`.

---

## 10. Scheduling

> [!question] لماذا؟
> الوضع الطبيعي: الـ Scheduler يختار الـ Node تلقائيًا ([[#1. Control Plane Components|القسم 1]]). لكن في سيناريو امتحان CKA الشهير: ==الـ Scheduler معطّل أو غير موجود== → كل Pod جديد يبقى `Pending` للأبد. يجب أن تعرف كيف تجدول الـ Pods يدويًا، وكيف تشخّص المشكلة أصلًا.

### ⚙️ كيف تعمل؟
1. كل Pod يملك حقل `spec.nodeName` — فارغ افتراضيًا. الـ Scheduler يبحث عن الـ Pods التي بلا `nodeName`، يرشّح الـ Nodes (Filtering ثم Ranking)، ثم يكتب الاسم عبر **Binding object**.
2. لا Scheduler؟ → الـ Pods تبقى **Pending** بلا أي Events، وحقل NODE يظهر `<none>`.
3. **الطريقة الأولى (عند الإنشاء)**: ضع `nodeName` في ملف الـ YAML مباشرة — الأسهل والأشهر.
4. **الطريقة الثانية (Pod موجود بالفعل)**: لا يمكن تعديل `nodeName` لـ Pod أُنشئ →قلّد الـ Scheduler: أنشئ **Binding object** وأرسله بطلب POST إلى binding API الخاص بالـ Pod.
5. "نقل" Pod بين الـ Nodes = ==حذف وإعادة إنشاء== (`replace --force`). الـ Pod في النهاية عملية على جهاز — لا تُنقل عملية حية بين جهازين.

> [!tip] مسار التشخيص السريع
> Pod عالقة `Pending` + لا Events + حقل NODE فارغ → افحص الـ Scheduler:
> ```bash
> kubectl get pods -n kube-system | grep scheduler
> ```
> لا نتائج؟ وجدت السبب.

### 🔑 الكود الأساسي

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  nodeName: node01        # جدولة يدوية — يتجاوز الـ Scheduler
  containers:
    - name: nginx
      image: nginx
```
```bash
kubectl replace --force -f nginx.yaml   # حذف + إعادة إنشاء بالملف المعدّل
kubectl get pods -o wide --watch        # راقب عمود NODE مباشرة
```

> [!example]- 📄 اللاب كاملًا: من Pending إلى Running على Node محددة — اضغط للفتح
> ```bash
> # 1) أنشئ الـ Pod وشخّص
> kubectl create -f nginx.yaml
> kubectl get pods                       # Pending
> kubectl describe pod nginx             # لا Events + Node: <none>
> kubectl get pods -n kube-system        # لا يوجد kube-scheduler
>
> # 2) عدّل nginx.yaml وأضف: nodeName: node01 ثم:
> kubectl replace --force -f nginx.yaml
> kubectl get pods -o wide --watch
>
> # 3) للتدريب: انقله إلى controlplane (عدّل nodeName ثم نفس الأمر)
> kubectl replace --force -f nginx.yaml
> kubectl get pods -o wide
> ```
> ```yaml
> # النسخة الثانية من الملف
> apiVersion: v1
> kind: Pod
> metadata:
>   name: nginx
> spec:
>   nodeName: controlplane
>   containers:
>     - name: nginx
>       image: nginx
> ```
> **مختصر المخرجات:**
> ```text
> $ kubectl get pods
> NAME    READY   STATUS    RESTARTS   AGE
> nginx   0/1     Pending   0          10s
>
> $ kubectl replace --force -f nginx.yaml
> pod "nginx" deleted
> pod/nginx replaced
>
> $ kubectl get pods -o wide --watch
> NAME    READY   STATUS              RESTARTS   AGE   IP          NODE
> nginx   0/1     ContainerCreating   0          2s    <none>      node01
> nginx   1/1     Running             0          5s    10.44.0.1   node01
> ```
> **ماذا تلاحظ؟**
> - `--watch` يغنيك عن تكرار الأمر — يحدّث الحالة لحظة تغيّرها.
> - الحذف قد يستغرق ثواني: Kubernetes يرسل إشارة إيقاف والحاوية تنغلق بهدوء (graceful shutdown) — ==هذا طبيعي وليس عطلًا==.
> - الـ Pod اشتغل على `controlplane` رغم أن عليها Taint يمنع الجدولة عادة — لأن `nodeName` ==يتجاوز الـ Scheduler وقواعده بالكامل==؛ الـ kubelet على الـ Node يلتقط الـ Pod مباشرة.

> [!example]- 📄 الطريقة المتقدمة: Binding object لـ Pod موجود — اضغط للفتح
> ```json
> // binding.json — يقلد ما يفعله الـ Scheduler بالضبط
> {
>   "apiVersion": "v1",
>   "kind": "Binding",
>   "metadata": {
>     "name": "nginx"
>   },
>   "target": {
>     "apiVersion": "v1",
>     "kind": "Node",
>     "name": "node01"
>   }
> }
> ```
> ```bash
> # افتح قناة محلية للـ API ثم أرسل الـ Binding
> kubectl proxy --port=8001 &
> curl -X POST -H "Content-Type: application/json" \
>   --data @binding.json \
>   http://localhost:8001/api/v1/namespaces/default/pods/nginx/binding
> ```
> **ماذا تلاحظ؟**
> - تُستخدم فقط والـ Pod ==موجود وPending== — لا تحتاج حذفه وإعادة إنشاءه.
> - الـ POST يذهب إلى مسار فرعي اسمه `binding` تحت الـ Pod نفسه — لهذا الاسم في الـ Binding يجب أن يطابق اسم الـ Pod.
> - في الواقع العملي نادرًا ما تستخدمها يدويًا؛ المهم فهم أن ==هذا ما يفعله الـ Scheduler داخليًا==.

### 🎯 التحكم في الجدولة: Node Selector و Affinity و Taints & Tolerations

```mermaid
graph LR
    P[Pending Pod] --> S[kube-scheduler]
    S -->|NodeSelector / Affinity / Taints| N[Best Node]
    N --> R[Pod Scheduled]
```

| المفهوم | الغرض | يُطبّق على | الأثر / الاستخدام |
| --- | --- | --- | --- |
| **Node Selector** | اختيار بسيط بالـ Labels (تطابق حرفي) | `Pod` | يجدول الـ Pod على Nodes تحمل نفس الـ Label |
| **Affinity** | قواعد جدولة متقدمة (Hard & Soft) | `Pod` | جدولة على Nodes معينة أو بالقرب/بعيدًا عن Pods أخرى |
| **Taints** | طرد/منع الـ Pods من الـ Node | `Node` | حجز Nodes لأحمال محددة — لا يُجدول Pod بلا Toleration |
| **Tolerations** | السماح للـ Pod بتحمّل Taint معين | `Pod` | يجب أن يطابق `key` و `value` و `effect` الخاص بالـ Taint |

> [!important] القاعدة الذهبية للتمييز بين Taints و Tolerations
> - **Taints** على الـ **Node** لتطرد الـ Pods غير المصرح لها.
> - **Tolerations** على الـ **Pod** لتسمح له بالجدولة على Node عليها Taint (لكنها لا تجبره على ذلك وحدها؛ للإجبار اجمعها مع Node Affinity).

#### 🏷️ أنواع الـ Affinity وتأثيرات الـ Taints

- **أنواع Affinity:**
  - `nodeAffinity`: جدولة الـ Pod على Nodes بـ Labels محددة (يدعم قواعد صارمة `required` وتفضيلية `preferred`).
  - `podAffinity`: جدولة الـ Pod بالقرب من Pods معينة.
  - `podAntiAffinity`: جدولة الـ Pod بعيدًا عن Pods معينة (للتوزيع وزيادة التوافر).
- **تأثيرات الـ Taint الثلاثة (`effect`):**
  - `NoSchedule`: لن تُجدوَل أي Pods جديدة لا تملك Toleration مطابقًا.
  - `PreferNoSchedule`: يحاول الـ Scheduler تجنب الـ Node قدر الإمكان (غير صارم).
  - `NoExecute`: يمنع الجديدة **ويطرد (Evict)** الـ Pods العاملة حاليًا على الـ Node إذا لم تملك Toleration.

> [!example]- 📄 أمثلة YAML والأوامر: Node Selector + Affinity + Taints & Tolerations — اضغط للفتح
> ```yaml
> # 1) Node Selector (تطابق حرفي)
> spec:
>   nodeSelector:
>     disktype: ssd
>     env: prod
> ```
> ```yaml
> # 2) Node Affinity (قواعد متقدمة)
> spec:
>   affinity:
>     nodeAffinity:
>       requiredDuringSchedulingIgnoredDuringExecution:
>         nodeSelectorTerms:
>           - matchExpressions:
>               - key: disktype
>                 operator: In
>                 values: ["ssd"]
> ```
> ```bash
> # 3) إضافة Taint على Node
> kubectl taint nodes node1 dedicated=api:NoSchedule
> ```
> ```yaml
> # 4) إضافة Toleration على Pod ليقبل الـ Taint أعلاه
> spec:
>   tolerations:
>     - key: "dedicated"
>       operator: "Equal"
>       value: "api"
>       effect: "NoSchedule"
> ```

---

## 11. Deployment Strategies

> [!question] لماذا؟
> تحديث التطبيق لا يجب أن يعني توقفه. استراتيجية النشر تحدد ==كيف تُستبدل النسخ القديمة بالجديدة==: دفعة واحدة؟ تدريجيًا؟ أم على subset من المستخدمين أولًا؟ والأجمل: كل شيء مؤتمت — تعدّل الـ Pod Template فقط والـ Deployment يتولى الباقي في الخلفية.

### ⚙️ كيف تعمل؟

| الاستراتيجية | Downtime | نسختان تعملان معًا؟ | متى تستخدمها |
| --- | --- | --- | --- |
| `RollingUpdate` (==الافتراضي==) | لا | نعم، مؤقتًا | الحالة العامة |
| `Recreate` | ==نعم== | لا | تطبيق لا يحتمل خلط الإصدارات |
| `Canary` | لا | نعم، بنسبة صغيرة | اختبار إصدار جديد على مستخدمين حقيقيين |

#### 🔄 RollingUpdate
يستبدل الـ Pods ==واحدة تلو الأخرى== — النظام يظل متاحًا طوال التحديث، مع انخفاض طفيف في السعة أثناءه. يتحكم معاملان:

| المعامل | المعنى |
| --- | --- |
| `maxSurge` | أقصى عدد (أو نسبة) Pods ==فوق== العدد المطلوب أثناء التحديث |
| `maxUnavailable` | أقصى عدد (أو نسبة) Pods ==غير متاحة== أثناء التحديث |

مثال: `replicas: 8` مع 25% لكل منهما → مسموح بـ Podين إضافيين وPodين غير متاحين كحد أقصى في أي لحظة.

#### ⏹️ Recreate
يوقف ==كل== الـ Pods القديمة دفعة واحدة، ثم ينشئ الجديدة كلها. فيه فترة انقطاع حقيقية — نختاره عندما يستحيل تشغيل إصدارين معًا (تغيير Schema لقاعدة بيانات مثلًا)، أو عندما نفضل انقطاعًا نظيفًا على تجربة مختلطة.

#### 🐤 Canary
==ليست نوع Strategy أصلي في Kubernetes== — بل نمط تطبيقي: Deployment صغير بالإصدار الجديد (نسبة 1:4 تقريبًا) يشارك نفس Labels الخدمة، فيصله جزء من الترافيك الحقيقي. لا مشاكل؟ وسّعه وقلّص القديم. مشاكل؟ احذفه والضرر محدود.

### 🔑 الكود الأساسي

```yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate        # أو Recreate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
```

> [!example]- 📄 لاب RollingUpdate كاملًا — اضغط للفتح
> ```mermaid
> flowchart LR
>     DS{"🔍 Check For<br/>Desired State (DS)"}
>     DS -->|"DS: True ✅"| Done(("🎉 Update Rollout<br/>Complete"))
>     DS -->|"DS: False 🔄"| S1["1. Select<br/>Old Pod"]
>     S1 --> S2["2. Deactivate<br/>Old Pod"]
>     S2 --> S3["3. Create<br/>Updated Pod"]
>     S3 --> S4["4. Activate<br/>Updated Pod"]
>     S4 --> DS
>
>     classDef check fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
>     classDef blueStep fill:#172554,stroke:#60a5fa,stroke-width:1.5px,color:#dbeafe
>     classDef amberStep fill:#451a03,stroke:#fbbf24,stroke-width:1.5px,color:#fef3c7
>     classDef doneStyle fill:#4c0519,stroke:#fb7185,stroke-width:2px,color:#ffe4e6
>
>     class DS check
>     class S1,S3 blueStep
>     class S2,S4 amberStep
>     class Done doneStyle
> ```
> ```bash
> # الـ Deployment هنا هو k8s-web-server من القسم التالي
> kubectl describe deploy k8s-web-server
>
> # تحديث الصورة → يبدأ الـ Rolling Update تلقائيًا
> kubectl set image deployment/k8s-web-server my-node-app=officialmoadel/my-node-app:1.5.0
> kubectl rollout status deployment/k8s-web-server
> kubectl get pods          # راقب: الجديدة تُنشأ والقديمة تُنهى تدريجيًا
> minikube service k8s-web-server --url
>
> # سجل المراجعات والتراجع
> kubectl rollout history deployment/k8s-web-server
> kubectl rollout undo deployment/k8s-web-server
> ```
> **مختصر `describe` أثناء التحديث:**
> ```text
> StrategyType:           RollingUpdate
> RollingUpdateStrategy:  25% max unavailable, 25% max surge
> OldReplicaSets:         k8s-web-server-6cc778bf54 (2/4 replicas created)
> NewReplicaSet:          k8s-web-server-7d9f8c5b6d (2/2 replicas created)
> Events:
>   ScalingReplicaSet  Scaled up replica set k8s-web-server-7d9f8c5b6d from 0 to 2
>   ScalingReplicaSet  Scaled down replica set k8s-web-server-6cc778bf54 from 4 to 2
> ```
> **ماذا تلاحظ؟**
> - أثناء التحديث يوجد ==ReplicaSetان حيان==: القديم يتقلص والجديد يتوسع — هذا هو جوهر الـ Rolling Update.
> - تغيّر hash الـ RS لأن الـ template تغيّر (الصورة) — عكس التوسيع العادي في [[#6. ReplicaSet and Deployment|القسم 6]].
> - `rollout undo` يعيد تفعيل الـ RS القديم فورًا — التراجع رخيص لأن القديم لم يُحذف.

> [!example]- 📄 لاب Recreate كاملًا (مانيفست + أوامر) — اضغط للفتح
>
> ```mermaid
> flowchart LR
>     DS{"🆕 DS:<br/>New Pods"} --> S1["1. Select All<br/>Old Pods"]
>     S1 --> S2["2. Terminate All<br/>Old Pods"]
>     S2 -.->|"⚠️ System Downtime"| S3["3. Create All<br/>Updated Pods"]
>     S3 --> S4["4. Activate All<br/>Updated Pods"]
>     S4 --> Done(("🎉 Update Rollout<br/>Complete"))
>
>     classDef check fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
>     classDef blueStep fill:#172554,stroke:#60a5fa,stroke-width:1.5px,color:#dbeafe
>     classDef amberStep fill:#451a03,stroke:#fbbf24,stroke-width:1.5px,color:#fef3c7
>     classDef doneStyle fill:#4c0519,stroke:#fb7185,stroke-width:2px,color:#ffe4e6
>
>     class DS check
>     class S1,S3 blueStep
>     class S2,S4 amberStep
>     class Done doneStyle
> ```
> ```yaml
> # deployment.yml
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: recreate-deployment
>   labels:
>     app: helloserver
> spec:
>   replicas: 8
>   selector:
>     matchLabels:
>       app: helloserver
>   strategy:
>     type: Recreate            # لا يوجد rollingUpdate هنا
>   template:
>     metadata:
>       labels:
>         app: helloserver
>     spec:
>       containers:
>         - name: helloserver
>           image: officialmoadel/my-node-app
>           ports:
>             - containerPort: 3000
> ```
> ```yaml
> # service.yml
> apiVersion: v1
> kind: Service
> metadata:
>   name: recreate-service
> spec:
>   selector:
>     app: helloserver
>   ports:
>     - port: 80
>       targetPort: 3000
>   type: NodePort
> ```
> ```bash
> # تنظيف النسخة السابقة من اللاب
> kubectl delete deployment k8s-web-server
> kubectl delete svc k8s-web-server
>
> kubectl apply -f deployment.yml
> kubectl apply -f service.yml
> minikube service recreate-service --url
>
> # جرّب التحديث وراقب: الكل يختفي ثم الكل يعود
> kubectl set image deployment/recreate-deployment helloserver=officialmoadel/my-node-app:1.5.0
> kubectl rollout status deployment recreate-deployment
> ```
> **ماذا تلاحظ؟** لحظة التحديث تظهر كل الـ Pods بحالة `Terminating` معًا ثم `ContainerCreating` معًا — ==نافذة انقطاع كاملة== بعكس Rolling.

> [!example]- 📄 نمط Canary: مانيفست كامل — اضغط للفتح
> 
> ```mermaid
> flowchart LR
>     subgraph Phase1["🧪 Phase 1: Canary Testing (75% / 25%)"]
>         direction LR
>         W1(("⚖️ Workload")) -->|"75% (Original RS)"| V1["🟦 V1 Pod ×3"]
>         W1 -->|"25% (Update RS)"| V2A["🟥 V2 Pod ×1"]
>     end
>
>     Phase1 -->|"✅ اختبار ناجح"| Phase2
>
>     subgraph Phase2["🚀 Phase 2: Full Rollout (100%)"]
>         direction LR
>         W2(("⚖️ Workload")) -->|"100%"| V2B["🟩 V2 Pod ×4"]
>     end
>
>     classDef wl fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
>     classDef v1Style fill:#172554,stroke:#60a5fa,stroke-width:1.5px,color:#dbeafe
>     classDef canaryStyle fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fee2e2
>     classDef v2Style fill:#042f2e,stroke:#2dd4bf,stroke-width:2px,color:#ccfbf1
>
>     class W1,W2 wl
>     class V1 v1Style
>     class V2A canaryStyle
>     class V2B v2Style
>     style Phase1 fill:#0f172a,stroke:#475569,stroke-width:1.5px,stroke-dasharray: 5 5,color:#e2e8f0
>     style Phase2 fill:#0f172a,stroke:#2dd4bf,stroke-width:1.5px,color:#99f6e4
> ```
> ```yaml
> # canary.yml — خدمة واحدة تشير للاثنين عبر نفس الـ Label
> apiVersion: v1
> kind: Service
> metadata:
>   name: helloserver
> spec:
>   selector:
>     app: helloserver        # يطابق stable و canary معًا
>   ports:
>     - port: 80
>       targetPort: 3000
>   type: NodePort
> ---
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: helloserver-stable
> spec:
>   replicas: 4               # 80% من السعة
>   selector:
>     matchLabels:
>       app: helloserver
>   template:
>     metadata:
>       labels:
>         app: helloserver
>     spec:
>       containers:
>         - name: helloserver
>           image: officialmoadel/my-node-app        # الإصدار القديم
>           ports:
>             - containerPort: 3000
> ---
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: helloserver-canary
> spec:
>   replicas: 1               # 20% من السعة
>   selector:
>     matchLabels:
>       app: helloserver
>   template:
>     metadata:
>       labels:
>         app: helloserver
>     spec:
>       containers:
>         - name: helloserver
>           image: officialmoadel/my-node-app:1.5.0  # الإصدار الجديد
>           ports:
>             - containerPort: 3000
> ```
> ```bash
> kubectl apply -f canary.yml
> # اختبر عدة مرات — حوالي طلب من كل 5 يصل للإصدار الجديد
> # نجح الاختبار؟ أكمل الطرح:
> kubectl scale deployment helloserver-canary --replicas=4
> kubectl scale deployment helloserver-stable --replicas=0
> # ظهرت مشكلة؟ التراجع فوري:
> kubectl scale deployment helloserver-canary --replicas=0
> ```
> **ماذا تلاحظ؟**
> - التوزيع ==عشوائي حسب عدد الـ Pods== وليس نسبة دقيقة مضبوطة — للتحكم الدقيق بالوزن تحتاج Ingress Canary Annotations أو أدوات مثل Flagger.
> - الـ Service لا تعرف شيئًا عن Canary — هي ترى 5 Pods متطابقة الـ Labels فقط.

---

## 12. Node.js App on Kubernetes

> [!example]- 🔄 دورة النشر الكاملة (End-to-End Kubernetes Workflow) — اضغط للفتح
> ```mermaid
> graph LR
>     A[1. Developer<br/>git push] --> B[2. CI Pipeline<br/>GitHub Actions / Jenkins]
>     B --> C[3. Build Image<br/>docker build & push]
>     C --> D[4. Registry<br/>Docker Hub / ECR / ACR]
>     D --> E[5. Deploy<br/>kubectl apply -f]
>     E --> F[6. K8s Cluster<br/>Schedule Pods]
>     F --> G[7. Expose<br/>Service / Ingress]
>     G --> H[8. Monitor & Scale<br/>Prometheus / Grafana / HPA]
> ```

> [!question] لماذا؟
> كل ما سبق كان صورًا جاهزة (nginx، httpd). الآن الدورة الكاملة على ==تطبيقك أنت==: كود ← صورة Docker ← Deployment ← Service ← توسيع. والتطبيق يعيد اسم الـ Pod الذي ردّ عليك — لتشاهد توزيع الحمل بعينك.

### ⚙️ كيف تعمل؟
1. تطبيق Express صغير على منفذ 3000، يرد على `/` برسالة تتضمن `os.hostname()` — وهو داخل Kubernetes ==اسم الـ Pod==.
2. نبني صورة وندفعها لـ DockerHub (`officialmoadel/my-node-app`).
3. `create deployment` → `expose` بـ ClusterIP → التوسيع إلى 6 نسخ.
4. من داخل الـ Cluster (عبر `minikube ssh`) نعمل curl متكررًا → ==أسماء Pods مختلفة== في كل رد.
5. للوصول من جهازك نحوّل الخدمة إلى NodePort.

### 🔑 الكود الأساسي

```bash
kubectl create deployment k8s-web-server --image=officialmoadel/my-node-app
kubectl expose deployment k8s-web-server --port=3000
kubectl scale deployment k8s-web-server --replicas=6
```

> [!example]- 📄 الكود والصورة كاملًا (index.mjs + Dockerfile) — اضغط للفتح
> ```bash
> node -v
> npm init -y
> npm install express
> ```
> ```javascript
> // index.mjs
> import express from 'express'
> import os from 'os'
>
> const app = express()
> const PORT = 3000
>
> app.get("/", (req, res) => {
>     const message = `Hello World, I am Pod ${os.hostname()}`
>     res.send(message)
> })
>
> app.listen(PORT, () => {
>     console.log(`Web Server is listening at port ${PORT}`)
> })
> ```
> ```json
> // package.json — أضف سكربت التشغيل (CMD يعتمد عليه)
> {
>   "scripts": {
>     "start": "node index.mjs"
>   }
> }
> ```
> ```dockerfile
> FROM node:alpine
> WORKDIR /app
> EXPOSE 3000
> COPY package.json package-lock.json ./
> RUN npm install
> COPY . ./
> CMD ["npm", "start"]
> ```
> ```bash
> node index.mjs                       # تجربة محلية أولًا
> docker build -t officialmoadel/my-node-app .
> docker push officialmoadel/my-node-app
> ```
> **ماذا تلاحظ؟** نسخ ملفات الحزم ==قبل== الكود مقصود: طبقة `npm install` تُخزَّن في Cache ولا يعاد بناؤها إلا لو تغيّرت الحزم — تعديل الكود وحده يجعل البناء ثوانيَ بدل دقائق.

> [!example]- 📄 اللاب كاملًا: نشر + توسيع + إثبات توزيع الحمل — اضغط للفتح
> ```bash
> minikube start --driver=docker --kubernetes-version=latest
>
> kubectl create deployment k8s-web-server --image=officialmoadel/my-node-app
> kubectl expose deployment k8s-web-server --port=3000     # ClusterIP
> kubectl scale deployment k8s-web-server --replicas=6
> kubectl get pods -o wide
> kubectl get svc k8s-web-server
>
> # الاختبار من داخل الـ Cluster
> minikube ssh
> curl 10.104.164.20:3000      # ضع CLUSTER-IP الظاهر عندك
> curl 10.104.164.20:3000
> curl 10.104.164.20:3000
> exit
>
> # التحويل للوصول الخارجي
> kubectl delete svc k8s-web-server
> kubectl expose deployment k8s-web-server --type=NodePort --port=3000
> kubectl get svc
> minikube service k8s-web-server --url
> ```
> **مختصر المخرجات:**
> ```text
> $ curl 10.104.164.20:3000
> Hello World, I am Pod k8s-web-server-6cc778bf54-2k5cs
> $ curl 10.104.164.20:3000
> Hello World, I am Pod k8s-web-server-6cc778bf54-dw8q2
> $ curl 10.104.164.20:3000
> Hello World, I am Pod k8s-web-server-6cc778bf54-4cm9s
> ```
> **ماذا تلاحظ؟**
> - نفس العنوان في كل مرة، لكن ==Pod مختلف يرد== → هذا هو Load Balancing الخاص بالـ Service يعمل أمامك ([[#8. Services|القسم 8]]).
> - حذف الـ Service لا يمسّ الـ Pods إطلاقًا — الكائنات مستقلة، والـ Deployment استمر يعمل طوال التجربة.
> - هذا الـ Deployment هو نفسه المستخدم في لاب RollingUpdate أعلاه.

---

## 13. Ingress

> [!question] لماذا؟
> خدمة NodePort لكل تطبيق = فوضى منافذ (30001، 30002، 30003...)، وLoadBalancer لكل تطبيق = فاتورة مضاعفة. الـ **Ingress** يوفر ==نقطة دخول واحدة== لكل التطبيقات: توجيه حسب المسار (`/app2`) أو حسب اسم الـ Host (`ahly.k8s`)، مع TLS Termination — تحت IP واحد ومنفذ واحد (80/443).

### ⚙️ كيف تعمل؟
1. **فصل ذهني أساسي**: كائن الـ Ingress = ==قواعد فقط== (YAML). أما الـ **Ingress Controller** فهو البروكسي الحقيقي (nginx مثلًا) الذي يقرأ القواعد وينفذها.
2. بدون Controller مثبت → ملف الـ Ingress مجرد حبر على ورق.
3. تثبيت Controller ينشئ namespace باسم `ingress-nginx` فيه Deployment + Service نوع LoadBalancer (يتحول عمليًا إلى NodePort في اللابات غير السحابية).
4. `ingressClassName: nginx` هي حلقة الوصل: بدونها ==يتجاهل الـ Controller موردك==.
5. كل قاعدة: `host` + قائمة `paths` → `service:port`. و `pathType: Prefix` يطابق أي مسار يبدأ بالقيمة.
6. في اللابات: الدخول = `NODE_IP` + NodePort الخاص بالـ Controller، ومع الـ Hosts نضيف سطرًا في `/etc/hosts`.

> [!info] مكونات الـ Ingress وخيارات التعريض
> - يتكوّن الـ Ingress من جزأين: **Ingress API Object** (يصف القواعد والحالة المطلوبة لتعريض الخدمات) و**Ingress Controller** (التنفيذ الفعلي الذي يعمل عادةً كـ Load Balancer لتوجيه الترافيك الخارجي).
> - **Ingress Rules:** قواعد تحدد أي اتصال وارد يصل إلى أي Service؛ وإذا أُنشئ Ingress ==بلا أي قواعد==، يُوجَّه كل الترافيك إلى **Default Backend Service** واحدة.
> - **خيارات تعريض التطبيقات الأربعة:** `ClusterIP` (داخلي) · `NodePort` · `LoadBalancer` · `Ingress` — بينما تعمل الـ **Service** كواجهة (Frontend) تعيد توزيع الترافيك بالتساوي تلقائيًا على الـ Pods المتاحة.

```mermaid
graph TB
    User([Incoming Request<br/>from Internet]) -->|"HTTP (Port 80)<br/>HTTPS (Port 443)"| IC

    subgraph Cluster[Kubernetes Cluster]
        IC[Ingress Controller]
        IC --> S1[Service A]
        IC --> S2[Service B]
        S1 --> P1[Pod]
        S1 --> P2[Pod]
        S2 --> P3[Pod]
        S2 --> P4[Pod]
    end
```

```mermaid
graph LR
    U[العميل] -->|Host + Path| IC[Ingress Controller :80]
    IC -->|/| S1[app1:80]
    IC -->|/app2| S2[app2:8080]
    IC -->|/app3| S3[app3:8080]
```

> [!warning] أشهر سببين لفشل Ingress في اللابات
> 1. نسيت تثبيت الـ Controller أو نسيت `ingressClassName`.
> 2. التطبيق يخدم على `/` بينما المسار `/app2` يصله كما هو → 404 من التطبيق. الحل: أنوتيشن `rewrite-target` (في اللاب بالأسفل).

> [!tip] بدائل الـ Controller
> غير nginx هناك: **Traefik** و **Contour** و **HAProxy** — المبدأ واحد والاختلاف في الإعدادات. (روابطها في [[#20. Resources and Tools|الملحق]]). ولتجاوز تعديل `/etc/hosts` استخدم خدمة `nip.io`: الاسم `ahly.172.30.1.2.nip.io` يُترجم تلقائيًا إلى الـ IP المضمّن فيه.

### 🔑 الكود الأساسي

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: multiapp-ingress
spec:
  ingressClassName: nginx        # إلزامي للربط بالـ Controller
  rules:
    - host: codographia.io
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: app1
                port:
                  number: 80
```

> [!example]- 📄 اللاب الأول: خدمة واحدة خلف Ingress — اضغط للفتح
> ```bash
> # 1) تثبيت الـ Controller
> kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.10.1/deploy/static/provider/cloud/deploy.yaml
> kubectl get all -n ingress-nginx
>
> # 2) التطبيق
> kubectl create deploy nginxservice --image=nginx:latest
> kubectl scale deploy nginxservice --replicas=4
> kubectl expose deploy nginxservice --port=80 --type=NodePort
>
> # 3) قاعدة Ingress بأمر واحد
> kubectl create ingress nginxservice-ingress --rule="/=nginxservice:80"
> kubectl get ingress
> kubectl describe ingress nginxservice-ingress
>
> # 4) التجربة من داخل Pod (إضافة hosts ثم curl)
> kubectl exec -it <nginxservice-pod> -- /bin/bash
> /bin/sh -c 'echo "192.168.0.7 nginxservice.io" >> /etc/hosts'
> curl nginxservice.io
> ```
> **مختصر المخرجات:**
> ```text
> $ kubectl get all -n ingress-nginx
> pod/ingress-nginx-admission-create-47tsv        0/1   Completed
> pod/ingress-nginx-admission-patch-7lbn4         0/1   Completed
> pod/ingress-nginx-controller-85f84bf86c-hqr2z   1/1   Running
> service/ingress-nginx-controller   LoadBalancer   80:32600/TCP,443:31385/TCP
>
> $ kubectl describe ingress nginxservice-ingress
> Rules:
>   Host  Path  Backends
>   *     /     nginxservice:80 (192.168.1.9:80,192.168.1.10:80,192.168.0.6:80 + 1 more...)
> ```
> **ماذا تلاحظ؟**
> - جوبا الـ `admission` بحالة Completed طبيعية — وظيفتها تجهيز شهادات التحقق وانتهت.
> - عمود Backends يعرض ==IPs الـ Pods الحقيقية== خلف الخدمة — الـ Ingress يوزع على الـ Pods مباشرة.
> - `HOSTS: *` تعني: قاعدة بلا host تطابق أي اسم.

> [!example]- 📄 اللاب الثاني: توجيه بالمسار لثلاثة تطبيقات (كامل) — اضغط للفتح
> ```bash
> # 1) التطبيقات الثلاثة
> kubectl create deploy app1 --image=httpd:latest
> kubectl create deploy app2 --image=gcr.io/google-samples/hello-app:1.0
> kubectl create deploy app3 --image=gcr.io/google-samples/hello-app:2.0
> kubectl scale deployment app1 --replicas=6
> kubectl scale deployment app2 --replicas=4
> kubectl scale deployment app3 --replicas=4
>
> # 2) الخدمات (ClusterIP يكفي مع Ingress — NodePort يعمل أيضًا)
> kubectl expose deployment app1 --port=80 --target-port=80 --type=NodePort
> kubectl expose deployment app2 --port=8080 --target-port=8080 --type=NodePort
> kubectl expose deployment app3 --port=8080 --target-port=8080 --type=NodePort
>
> # 3) اختبار الخدمات نفسها أولًا من Pod تشخيص
> kubectl apply -f debug-pod.yaml
> kubectl exec -it debug-pod -- /bin/sh
> wget -qO- http://<app2-cluster-ip>:8080     # Hello, world! Version: 1.0.0
> wget -qO- http://<app3-cluster-ip>:8080     # Hello, world! Version: 2.0.0
> exit
> kubectl get endpoints app1 app2 app3
> ```
> ```yaml
> # debug-pod.yaml — أداة تشخيص دائمة داخل الـ Cluster
> apiVersion: v1
> kind: Pod
> metadata:
>   name: debug-pod
> spec:
>   containers:
>     - name: debugger
>       image: busybox:latest
>       command: ["sleep", "3600"]
> ```
> ```yaml
> # multiapp-ingress.yml
> apiVersion: networking.k8s.io/v1
> kind: Ingress
> metadata:
>   name: multiapp-ingress
>   namespace: default
>   annotations:
>     # يحذف بادئة المسار قبل التمرير: /app2 → /
>     nginx.ingress.kubernetes.io/rewrite-target: /
> spec:
>   ingressClassName: nginx
>   rules:
>     - host: codographia.io
>       http:
>         paths:
>           - path: /
>             pathType: Prefix
>             backend:
>               service:
>                 name: app1
>                 port:
>                   number: 80
>           - path: /app2
>             pathType: Prefix
>             backend:
>               service:
>                 name: app2
>                 port:
>                   number: 8080
>           - path: /app3
>             pathType: Prefix
>             backend:
>               service:
>                 name: app3
>                 port:
>                   number: 8080
> ```
> ```bash
> kubectl apply -f multiapp-ingress.yml
> kubectl get ingress multiapp-ingress        # تأكد CLASS=nginx
>
> # 4) نقطة الدخول: IP العقدة + NodePort الخاص بالـ Controller
> NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
> INGRESS_NODEPORT=$(kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.spec.ports[?(@.name=="http")].nodePort}')
> echo "$NODE_IP   codographia.io" | sudo tee -a /etc/hosts
>
> # 5) الاختبار
> curl http://codographia.io:$INGRESS_NODEPORT/        # It works!  (app1)
> curl http://codographia.io:$INGRESS_NODEPORT/app2    # Version: 1.0.0
> curl http://codographia.io:$INGRESS_NODEPORT/app3    # Version: 2.0.0
> curl -v http://codographia.io:$INGRESS_NODEPORT/does-not-exist   # 404
> kubectl describe ingress multiapp-ingress
> ```
> **مختصر `describe`:**
> ```text
> Ingress Class:  nginx
> Rules:
>   Host            Path  Backends
>   codographia.io
>                   /       app1:80 (192.168.0.12:80,192.168.0.9:80 + 4 more...)
>                   /app2   app2:8080 (192.168.0.16:8080 + 3 more...)
>                   /app3   app3:8080 (192.168.0.8:8080 + 3 more...)
> Annotations:  nginx.ingress.kubernetes.io/rewrite-target: /
> Events:
>   Normal  Sync  nginx-ingress-controller  Scheduled for sync
> ```
> **ماذا تلاحظ؟**
> - حدث `Sync` في الـ Events = الـ Controller قرأ قواعدك فعلًا. غيابه = مشكلة ربط بالـ Class.
> - بدون `rewrite-target` كان `/app2` سيصل لتطبيق hello-app كما هو → 404، لأنه لا يعرف إلا `/`.
> - المسارات الأطول تُطابق أولًا: `/app2` يذهب لـ app2 وليس لـ app1 رغم أن `/` يطابق كل شيء.

> [!example]- 📄 اللاب الثالث: توجيه بالـ Host (ahly و zamalek) — اضغط للفتح
> ```bash
> kubectl create deploy ahly --image=nginx
> kubectl create deploy zamalek --image=httpd
> kubectl expose deploy ahly --port=80 --target-port=80
> kubectl expose deploy zamalek --port=80 --target-port=80
> ```
> ```yaml
> # dawrymasry-ingress.yaml
> apiVersion: networking.k8s.io/v1
> kind: Ingress
> metadata:
>   name: dawrymasry
> spec:
>   ingressClassName: nginx
>   rules:
>     - host: "ahly.k8s"
>       http:
>         paths:
>           - path: /
>             pathType: Prefix
>             backend:
>               service:
>                 name: ahly
>                 port:
>                   number: 80
>     - host: "zamalek.k8s"
>       http:
>         paths:
>           - path: /
>             pathType: Prefix
>             backend:
>               service:
>                 name: zamalek
>                 port:
>                   number: 80
> ```
> ```bash
> kubectl apply -f dawrymasry-ingress.yaml
> kubectl get ingress dawrymasry
> kubectl get svc -n ingress-nginx        # خذ NodePort الخاص بـ 80
>
> # بديل Imperative لنفس القاعدتين:
> kubectl create ingress dawrymasry --rule="ahly.k8s/=ahly:80" --rule="zamalek.k8s/=zamalek:80"
>
> # تعريف الاسمين على جهاز الاختبار (داخل minikube ssh مثلًا)
> sudo /bin/sh -c 'echo "192.168.94.2 ahly.k8s" >> /etc/hosts'
> sudo /bin/sh -c 'echo "192.168.94.2 zamalek.k8s" >> /etc/hosts'
>
> curl http://ahly.k8s:30096       # صفحة Nginx
> curl http://zamalek.k8s:30096    # صفحة It works! الخاصة بـ httpd
>
> # تنظيف اللاب بالكامل (احذر: يحذف كل شيء في default)
> kubectl delete all --all -n default
> ```
> **ماذا تلاحظ؟**
> - ==نفس الـ IP ونفس المنفذ== لكن تطبيقان مختلفان — الـ Controller يقرأ ترويسة `Host` في طلب HTTP ويقرر (Name-based Virtual Hosting).
> - لهذا لا يعمل هذا التوجيه مع `curl IP:PORT` مباشرة بدون Host صحيح — ستصيبك القاعدة الافتراضية أو 404.
> - `ADDRESS` فارغ في اللاب أمر طبيعي (لا يوجد Cloud LB) — الدخول عبر NodePort كما فعلنا.

### 🔒 تفعيل HTTPS / TLS الموثوق عبر Ingress (مع `cert-manager` أو CA داخلي)

```mermaid
flowchart LR
    B(["🌐 Browser"]) --> LB["⚖️ Cloud LoadBalancer<br/>(أو MetalLB محليًا)"]
    LB --> IC["🚪 Ingress Controller<br/>(Traefik)"]
    IC -->|"TLS Termination 🔒"| ING["📜 Ingress Rule<br/>+ TLS Secret"]
    ING --> SVC["🔌 Service<br/>(ClusterIP)"]
    SVC --> POD["🟦 Pods"]

    classDef client fill:#1e293b,stroke:#94a3b8,stroke-width:1.5px,color:#f8fafc
    classDef net fill:#172554,stroke:#60a5fa,stroke-width:1.5px,color:#dbeafe
    classDef tls fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
    classDef app fill:#2e1065,stroke:#a855f7,stroke-width:1.5px,color:#f3e8ff

    class B client
    class LB,IC net
    class ING tls
    class SVC,POD app
```

> [!warning] تحديث مهم حول Ingress Controller
> تم إيقاف دعم مشروع `ingress-nginx` المجتمعي في **مارس 2026**. للـ Clusters الجديدة يُفضَّل استخدام Controller مدعوم مثل **Traefik** — وتظل خطوات الـ Ingress و `cert-manager` متطابقة تمامًا باستثناء قيمة `ingressClassName`.

#### 🛤️ مسارا الحصول على شهادة TLS موثوقة

| المسار | متى تستخدمه؟ | الآلية |
| --- | --- | --- |
| **Path A: `cert-manager` + Let's Encrypt** | دومين عام متصل بالإنترنت | إصدار وتجديد تلقائي مجاني (قبل 30 يومًا من الانتهاء) موثوق في كل المتصفحات |
| **Path B: Internal CA** | مواقع وشبكات داخلية خاصة | إنشاء CA خاص وتوقيع الشهادة، وتثبيت `ca.crt` على أجهزة العملاء (ويمكن ربطه بـ `cert-manager` للتجديد التلقائي) |

> [!tip] لماذا نختبر على Let's Encrypt Staging قبل Production؟
> بيئة Production تفرض قيود **Rate Limits** صارمة (~5 محاولات تحقق فاشلة/ساعة لكل دومين، و~5 شهادات مكررة/أسبوع). اختبر على `letsencrypt-staging` أولًا للتأكد من سلامة الـ DNS والمنفذ 80 والـ Ingress، ثم بدّل إلى `letsencrypt-prod` بسطر واحد.

> [!example]- 📄 Path A: تثبيت Traefik + `cert-manager` + Let's Encrypt (كامل) — اضغط للفتح
> ```bash
> # 1) تثبيت Traefik كـ Ingress Controller (ينشئ LoadBalancer Service)
> helm repo add traefik [https://traefik.github.io/charts](https://traefik.github.io/charts)
> helm repo update
> helm install traefik traefik/traefik -n traefik --create-namespace
> kubectl get svc -n traefik traefik    # خذ EXTERNAL-IP ووجّه DNS إليه (A أو CNAME)
>
> # 2) تثبيت cert-manager
> helm repo add jetstack [https://charts.jetstack.io](https://charts.jetstack.io)
> helm repo update
> helm install cert-manager jetstack/cert-manager \
>   -n cert-manager --create-namespace \
>   --set crds.enabled=true
> kubectl get pods -n cert-manager      # تأكد أن الـ 3 Pods بحالة Running
> ```
> ```yaml
> # issuers.yaml — Staging أولًا ثم Production
> apiVersion: cert-manager.io/v1
> kind: ClusterIssuer
> metadata:
>   name: letsencrypt-staging
> spec:
>   acme:
>     server: [https://acme-staging-v02.api.letsencrypt.org/directory](https://acme-staging-v02.api.letsencrypt.org/directory)
>     email: you@example.com
>     privateKeySecretRef:
>       name: letsencrypt-staging-key   # مفتاح حساب ACME (ليس مفتاح TLS للموقع)
>     solvers:
>       - http01:
>           ingress:
>             ingressClassName: traefik
> ---
> apiVersion: cert-manager.io/v1
> kind: ClusterIssuer
> metadata:
>   name: letsencrypt-prod
> spec:
>   acme:
>     server: [https://acme-v02.api.letsencrypt.org/directory](https://acme-v02.api.letsencrypt.org/directory)
>     email: you@example.com
>     privateKeySecretRef:
>       name: letsencrypt-prod-key
>     solvers:
>       - http01:
>           ingress:
>             ingressClassName: traefik
> ```
> ```yaml
> # ingress-tls.yaml
> apiVersion: networking.k8s.io/v1
> kind: Ingress
> metadata:
>   name: myapp-ingress
>   annotations:
>     cert-manager.io/cluster-issuer: letsencrypt-staging  # بدّلها لـ letsencrypt-prod بعد النجاح
> spec:
>   ingressClassName: traefik
>   tls:
>     - hosts:
>         - app.example.com
>       secretName: myapp-tls          # هنا يحفظ cert-manager الشهادة والمفتاح
>   rules:
>     - host: app.example.com
>       http:
>         paths:
>           - path: /
>             pathType: Prefix
>             backend:
>               service:
>                 name: myapp-svc
>                 port:
>                   number: 80
> ```
> ```bash
> kubectl apply -f issuers.yaml
> kubectl apply -f ingress-tls.yaml
> kubectl get certificate              # انتظر READY = True
>
> # بعد نجاح Staging، بدّل إلى Production واحذف الـ Secret القديم لإعادة الإصدار:
> kubectl annotate ingress myapp-ingress cert-manager.io/cluster-issuer=letsencrypt-prod --overwrite
> kubectl delete secret myapp-tls
> kubectl get certificate -w
> curl -v [https://app.example.com](https://app.example.com)      # موثوقة بدون -k
> ```

> [!example]- 📄 Path B: شهادة داخلية (Internal CA) + ربطها مع `cert-manager` — اضغط للفتح
> ```bash
> # 1) إنشاء Secret من شهادة موقّعة بـ CA داخلي (يدويًا)
> kubectl create secret tls myapp-tls --cert=tls.crt --key=tls.key
>
> # 2) أو تحميل الـ CA داخل cert-manager لتجديد تلقائي للشهادات الداخلية:
> kubectl create secret tls my-ca -n cert-manager --cert=ca.crt --key=ca.key
> ```
> ```yaml
> # internal-ca-issuer.yaml
> apiVersion: cert-manager.io/v1
> kind: ClusterIssuer
> metadata:
>   name: internal-ca
> spec:
>   ca:
>     secretName: my-ca     # يجب أن يكون الـ Secret داخل namespace cert-manager
> ```
> **تثبيت `ca.crt` على أجهزة العملاء لتصبح موثوقة (لا تشارك `ca.key` أبدًا):**
>
> | النظام | الأمر |
> | --- | --- |
> | **Ubuntu / Debian** | `sudo cp ca.crt /usr/local/share/ca-certificates/my-ca.crt && sudo update-ca-certificates` |
> | **RHEL / Fedora** | `sudo cp ca.crt /etc/pki/ca-trust/source/anchors/ && sudo update-ca-trust` |
> | **Windows (Admin)** | `certutil -addstore -f "Root" ca.crt` |
> | **macOS** | `sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ca.crt` |
>
> **اختبار التجديد الفوري:** عبر `cmctl renew myapp-tls` أو حذف الـ Secret (`kubectl delete secret myapp-tls`) ليُعيد `cert-manager` إنشاءه تلقائيًا.

> [!example]- 🛠️ تشخيص أعطال شهادات TLS و `cert-manager` — اضغط للفتح
> | العرض | خطوة التشخيص / الحل |
> | --- | --- |
> | الشهادة عالقة على `READY=False` | `kubectl get challenges,orders -A` ثم `kubectl describe challenge <name>` |
> | فشل تحدّي `HTTP-01` | تأكد أن الـ DNS يشير لـ IP الـ LoadBalancer وأن المنفذ `80` مفتوح من الإنترنت |
> | الحاجة لشهادة Wildcard (`*.example.com`) | استخدم `DNS-01` solver (مثل Cloudflare أو Route53) بدلًا من `HTTP-01` |
> | ظهور شهادة خاطئة | تأكد من تطابق `secretName` و `tls.hosts` مع `rules.host` |

---

## 14. Storage

> [!question] لماذا؟
> نظام ملفات الحاوية ==مؤقت==: أعد تشغيل الحاوية تختفِ كل ملفاتك. والتطبيق الحقيقي يحتاج شيئًا من ثلاثة: تخزين يعيش أطول من الحاوية (ملفات مؤقتة مشتركة)، أو تخزين يعيش أطول من الـ Pod نفسه (قاعدة بيانات)، أو مشاركة ملفات بين حاويات نفس الـ Pod.

### ⚙️ كيف تعمل؟
1. الـ **Volume** يُعرَّف على مستوى الـ Pod، ثم يُركَّب داخل كل حاوية عبر `volumeMounts` بمسار تختاره.
2. عائلتان:
   - **Ephemeral** مثل `emptyDir`: يبدأ فارغًا، يعيش بعمر الـ Pod (ينجو من إعادة تشغيل الحاوية، ويموت بموت الـ Pod).
   - **Persistent** عبر PV/PVC: دورة حياة ==مستقلة تمامًا== عن أي Pod.
1. كتابة تفاصيل التخزين (hostPath مثلًا) داخل ملف الـ Pod مباشرة تكسر قابلية النقل بين البيئات →نطاق نفصلها في PV.
2. التشبيه الحاكم: ==الـ PV مثل الـ Node (مورد يجهزه المدير)، والـ PVC مثل الـ Pod (طلب يستهلك المورد)==. الـ Pod يطلب CPU وذاكرة، والـ PVC يطلب حجمًا وAccess Mode.
3. الربط (Binding) يتم تلقائيًا بمطابقة: الحجم + Access Modes + StorageClass.
4. **التر Provisioning الديناميكي**: بوجود StorageClass (مثل `local-path` في minikube وKillercoda) يُنشأ الـ PV ==تلقائيًا== فور إنشاء الـ PVC — لا حاجة لكتابة pv.yml يدويًا.

```mermaid
graph LR
    P[Pod] -->|persistentVolumeClaim| C[PVC: طلب تخزين]
    C -->|Bound| V[PV: قطعة تخزين]
    V --> S[(التخزين الفعلي: hostPath / NFS / Cloud)]
    SC[StorageClass] -.->|إنشاء تلقائي| V
```

#### 🔐 Access Modes الأربعة

| الوضع | الاختصار | من يصل؟ |
| --- | --- | --- |
| `ReadWriteOnce` | RWO | ==Node واحدة== قراءة/كتابة (كل الـ Pods عليها) |
| `ReadOnlyMany` | ROX | عدة Nodes قراءة فقط |
| `ReadWriteMany` | RWX | عدة Nodes قراءة وكتابة |
| `ReadWriteOncePod` | RWOP | ==Pod واحدة فقط== قراءة/كتابة |

> [!warning] مفهومان يخلط بينهما الكثيرون
> - `ReadWriteOnce` تعني **Node واحدة** وليس Pod واحدة — عدة Pods على نفس الـ Node تشترك فيه عادي. للـ Pod الواحدة استخدم `ReadWriteOncePod`.
> - `hostPath` يربط بياناتك بقرص Node بعينها ==للتعلم فقط==؛ في الإنتاج استخدم NFS أو تخزينًا سحابيًا.

> [!tip] اكتشف الأنواع بنفسك
> ```bash
> kubectl explain pod.spec.volumes          # كل أنواع الـ Volumes المدعومة
> kubectl get storageclass                  # ما المتاح للإنشاء الديناميكي؟
> minikube addons list | grep storage       # local-path مفعّل افتراضيًا
> ```
> **Reclaim Policy**: ماذا يحدث للـ PV عند حذف الـ PVC؟ `Delete` = يُمسح معه (الافتراضي في الديناميكي)، `Retain` = يبقى بحالة Released waiting للتدخل اليدوي (الافتراضي في اليدوي).

### 🔑 الكود الأساسي

```yaml
# الطلب
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-webserver
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 3Gi
---
# الاستهلاك داخل Pod
spec:
  volumes:
    - name: server-storage
      persistentVolumeClaim:
        claimName: pvc-webserver
  containers:
    - name: pv-container
      image: nginx
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: server-storage
```

> [!example]- 📄 لاب emptyDir: البيانات تنجو من موت الحاوية (Redis) — اضغط للفتح
> ```yaml
> # redis.yml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: redis
> spec:
>   containers:
>     - name: redis
>       image: redis
>       volumeMounts:
>         - name: redis-storage
>           mountPath: /data/redis
>   volumes:
>     - name: redis-storage
>       emptyDir: {}
> ```
> ```bash
> kubectl apply -f redis.yml
> kubectl get pod redis --watch
> kubectl exec -it redis -- /bin/bash
>
> # داخل الحاوية:
> cd /data/redis
> echo HelloWorld > file
> apt-get update && apt-get install -y procps
> ps aux                 # عملية redis-server هي PID 1
> kill 1                 # اقتل الحاوية عمدًا!
>
> # بعد إعادة التشغيل التلقائي:
> kubectl exec -it redis -- cat /data/redis/file
> ```
> **مختصر المخرجات:**
> ```text
> $ kubectl get pod redis
> NAME    READY   STATUS    RESTARTS      AGE
> redis   1/1     Running   1 (5s ago)    2m
>
> $ kubectl exec -it redis -- cat /data/redis/file
> HelloWorld
> ```
> **ماذا تلاحظ؟**
> - `RESTARTS: 1` = الحاوية ماتت وأعيد تشغيلها فعلًا، ومع ذلك ==الملف باقٍ== لأن الـ Volume على مستوى الـ Pod لا الحاوية.
> - احذف الـ Pod نفسه (`kubectl delete pod redis`) وأعد إنشاءه → الملف يختفي. هذا هو حد emptyDir.
> - `kill 1` ينجح لأن PID 1 هو العملية الرئيسية للحاوية — قتلها = قتل الحاوية.

> [!example]- 📄 لاب emptyDir: حاويتان تشتركان في نفس المجلد — اضغط للفتح
> ```yaml
> # vols-demo.yml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: vols-demo
> spec:
>   containers:
>     - name: ubuntu1
>       image: ubuntu
>       command: ["sleep", "3600"]
>       volumeMounts:
>         - name: vol
>           mountPath: /ubuntu1
>     - name: ubuntu2
>       image: ubuntu
>       command: ["sleep", "3600"]
>       volumeMounts:
>         - name: vol
>           mountPath: /ubuntu2
>   volumes:
>     - name: vol
>       emptyDir: {}
> ```
> ```bash
> kubectl apply -f vols-demo.yml
> kubectl exec -it vols-demo -c ubuntu1 -- touch /ubuntu1/Mohamed
> kubectl exec -it vols-demo -c ubuntu1 -- ls /ubuntu1
> kubectl exec -it vols-demo -c ubuntu2 -- ls /ubuntu2
> ```
> **مختصر المخرجات:**
> ```text
> $ ... -c ubuntu1 -- ls /ubuntu1
> Mohamed
> $ ... -c ubuntu2 -- ls /ubuntu2
> Mohamed          ← نفس الملف من الحاوية الثانية!
> ```
> **ماذا تلاحظ؟** Volume واحد بمساري تركيب مختلفين — هذه بالضبط آلية الـ Sidecar في [[#4. Pods|لاب الـ Multi-Container]].

> [!example]- 📄 PV و PVC يدويًا (Static Provisioning) — اضغط للفتح
>
> > **آلية الربط اليدوي (Static Provisioning):**
> 1. **الـ Admin** يجهّز قطعة التخزين (`PV`) مسبقًا داخل الـ Cluster (`provision`).
> 2. **الـ Developer** ينشئ طلب التخزين (`PVC`) والـ `Pod` (`create`).
> 3. يرتبط الـ `PV` بالـ `PVC` (`bind`)، ثم يستخدمه الـ `Pod` كـ `Volume` (`use`).
>
> ```mermaid
> flowchart LR
>     Admin(["👤 Admin"]) -->|provision| PV
>     Dev(["👨‍💻 Developer"]) -->|create| PVC
>     Dev -->|create| Pod
>
>     subgraph Cluster["☸️ Kubernetes Cluster"]
>         PV["💾 PV<br/>PersistentVolume"] -.->|bind| PVC["📄 PVC<br/>PersistentVolumeClaim"]
>         subgraph Pod["📦 Pod"]
>             Vol[("🗄️ Volume")]
>         end
>         PVC -.->|use| Vol
>     end
>
>     classDef actor fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#f8fafc
>     classDef pvStyle fill:#2e1065,stroke:#a855f7,stroke-width:2px,color:#f3e8ff
>     classDef pvcStyle fill:#172554,stroke:#3b82f6,stroke-width:2px,color:#dbeafe
>     classDef volStyle fill:#042f2e,stroke:#14b8a6,stroke-width:2px,color:#ccfbf1
>
>     class Admin,Dev actor
>     class PV pvStyle
>     class PVC pvcStyle
>     class Vol volStyle
>     style Cluster fill:#0f172a,stroke:#475569,stroke-width:1.5px,stroke-dasharray: 5 5,color:#cbd5e1
>     style Pod fill:#1e293b,stroke:#38bdf8,stroke-width:1.5px,color:#e0f2fe
> ```
> ```yaml
> # pv.yml — يجهزه المدير
> apiVersion: v1
> kind: PersistentVolume
> metadata:
>   name: pv-storage
> spec:
>   capacity:
>     storage: 2Gi
>   accessModes:
>     - ReadWriteOnce
>   hostPath:
>     path: "/tmp/data"
> ```
> ```yaml
> # pvc.yml — يطلبه المطور
> apiVersion: v1
> kind: PersistentVolumeClaim
> metadata:
>   name: pvc-storage
> spec:
>   accessModes:
>     - ReadWriteOnce
>   resources:
>     requests:
>       storage: 1Gi
> ```
> ```bash
> kubectl create -f pv.yml
> kubectl get pv                      # Available
> kubectl apply -f pvc.yml
> kubectl get pvc                     # Bound
> kubectl describe pvc pvc-storage
> kubectl get pv                      # Bound → default/pvc-storage
> kubectl delete pvc pvc-storage
> kubectl get pv                      # Released
> ```
> **مختصر المخرجات:**
> ```text
> NAME         CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM
> pv-storage   2Gi        RWO            Retain           Available
> # بعد الـ PVC:
> pv-storage   2Gi        RWO            Retain           Bound       default/pvc-storage
> # بعد حذف الـ PVC:
> pv-storage   2Gi        RWO            Retain           Released    default/pvc-storage
> ```
> **ماذا تلاحظ؟**
> - PVC بحجم 1Gi ارتبط بـ PV بحجم 2Gi واستهلكه ==كاملًا== — لا تقسيم للـ PV بين طلبين.
> - دورة الحالة: `Available → Bound → Released`. ومع سياسة `Retain` لا يعود Available تلقائيًا — يتدخل المدير لتنظيفه.

> [!example]- 📄 الإنشاء الديناميكي: PVC + Pod بدون PV يدوي — اضغط للفتح
> ```yaml
> # pod-volume.yml
> apiVersion: v1
> kind: PersistentVolumeClaim
> metadata:
>   name: pvc-webserver
> spec:
>   accessModes:
>     - ReadWriteOnce
>   resources:
>     requests:
>       storage: 3Gi
> ---
> apiVersion: v1
> kind: Pod
> metadata:
>   name: pod-nginx
> spec:
>   volumes:
>     - name: server-storage
>       persistentVolumeClaim:
>         claimName: pvc-webserver
>   containers:
>     - name: pv-container
>       image: nginx
>       ports:
>         - containerPort: 80
>           name: webserver
>       volumeMounts:
>         - mountPath: "/usr/share/nginx/html"
>           name: server-storage
> ```
> ```bash
> kubectl apply -f pod-volume.yml
> kubectl get pvc
> kubectl get pv            # PV ظهر من تلقاء نفسه!
> kubectl describe pod pod-nginx
>
> # أثبت أن الملف على قرص الـ Node فعلًا:
> kubectl exec pod-nginx -- touch /usr/share/nginx/html/code
> ssh node01
> sudo ls -l /opt/local-path-provisioner/pvc-90b33740-950d-4856-999b-d593d0d130b8_default_pvc-webserver
> ```
> **مختصر المخرجات:**
> ```text
> NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                   STORAGECLASS
> pvc-90b33740-950d-4856-999b-d593d0d130b8   3Gi        RWO            Delete           Bound    default/pvc-webserver   local-path
>
> # على الـ Node:
> -rw-r--r-- 1 root root 0 Apr 26 21:06 code
> ```
> **ماذا تلاحظ؟**
> - لم نكتب أي PV — الـ **StorageClass** واسطته `local-path` أنشأه فور ظهور الـ PVC، باسم `pvc-<uuid>`.
> - سياسة `Delete` هنا: حذف الـ PVC ==يمسح الـ PV والبيانات معه== — عكس لاب اليدوي.
> - الملف الذي كتبناه من داخل nginx موجود فعليًا على قرص الـ Node — هذا هو معنى Persistent.
> - نفس الفكرة ستعود بشكل أقوى في `volumeClaimTemplates` داخل [[#17. StatefulSets|StatefulSets]].

> [!example]- 📄 مثال مانيفست `StorageClass` (التخصيص الديناميكي) — اضغط للفتح
> ```yaml
> apiVersion: storage.k8s.io/v1
> kind: StorageClass
> metadata:
>   name: gp2-storage
> provisioner: kubernetes.io/aws-ebs
> parameters:
>   type: gp2
>   fsType: ext4
> reclaimPolicy: Delete
> volumeBindingMode: WaitForFirstConsumer
> ```
> **ماذا تلاحظ؟**
> - `volumeBindingMode: WaitForFirstConsumer` تؤجّل إنشاء وربط الـ PV حتى يُجدوَل الـ Pod على Node فعلية (مهمة في السحابة لتجنّب إنشاء قرص في Zone مختلفة عن الـ Node).

---

## 15. ConfigMaps

> [!question] لماذا؟
> إعدادات التطبيق (عنوان قاعدة البيانات، وضع البيئة، ملفات conf) لا يجب أن تُخبز داخل صورة Docker — وإلا بنيت صورة لكل بيئة! الـ **ConfigMap** يفصل الإعداد عن الصورة: ==نفس الصورة تعمل في dev وprod== بإعدادات مختلفة تُحقن وقت التشغيل، من مكان مركزي يعاد استخدامه عبر عدة Pods.

### ⚙️ كيف تعمل؟
1. مخزن key-value بسيط، يُنشأ من: `--from-literal` (قيم مباشرة)، `--from-file` (ملف: اسمه مفتاح ومحتواه قيمة)، أو `--from-file=./` (مجلد كامل: كل ملف يصبح مفتاحًا).
2. الاستهلاك بطريقتين:
   - **Environment Variables**: مفتاح واحد بـ `configMapKeyRef` أو كل المفاتيح بـ `envFrom`.
   - **Volume**: كل مفتاح يصبح ==ملفًا== داخل المسار المركَّب (مناسب لملفات conf الكاملة).
3. `items` تحت volume من نوع configMap تسمح باختيار مفاتيح محددة وتسمية ملفاتها (`key: redis-config → path: redis.conf`).
4. **التحديث**: تعديل الـ ConfigMap لا يعيد تشغيل الـ Pods. ملفات الـ Volume تتحدث تلقائيًا بعد فترة، أما متغيرات البيئة ==فلا تتحدث أبدًا== → أعد إنشاء الـ Pod.

### 🔑 الكود الأساسي

```bash
kubectl create configmap newconfig --from-literal=env=test --from-literal=ipaddr=127.0.0.2
kubectl create configmap config-file --from-file=./db.properties
kubectl get cm
kubectl get configmaps config-file -o yaml
```
```yaml
# الاستهلاك كمتغيرات بيئة
env:
  - name: ENVIRONMENT
    valueFrom:
      configMapKeyRef:
        name: newconfig
        key: env
# أو كل المفاتيح دفعة واحدة:
envFrom:
  - configMapRef:
      name: newconfig
```

> [!tip] مرجع إضافي ممتاز
> [Master Guide for ConfigMaps & Secrets in Kubernetes](https://medium.com/@salwan.mohamed/master-guide-for-configmaps-secrets-in-kubernetes-c3e16f583273)

> [!example]- 📄 طرق الإنشاء الثلاثة (لاب كامل) — اضغط للفتح
> ```bash
> # 1) من ملف واحد
> cat db.properties
> # env=pro
> # databaseserver=hrmdb
> # ip=127.0.0.1
> kubectl create configmap config-file --from-file=./db.properties
>
> # 2) من مجلد كامل — كل ملف يصبح مفتاحًا
> cat mydatabase.conf
> # mysql_user=ahmed
> # mysql_root_password=password
> kubectl create configmap keys --from-file=./
>
> # 3) من قيم مباشرة
> kubectl create configmap newconfig --from-literal=env=test --from-literal=ipaddr=127.0.0.2
>
> kubectl get cm
> kubectl get configmaps config-file -o yaml
> ```
> **مختصر المخرجات:**
> ```text
> NAME               DATA   AGE
> config-file        1      8s
> keys               12     5m3s
> newconfig          2      11s
> kube-root-ca.crt   1      2d
> ```
> **ماذا تلاحظ؟**
> - `keys` فيه 12 مفتاحًا لأن المجلد كان يحوي 12 ملفًا — احذر تشغيل `--from-file=./` في مجلد فيه ملفات حساسة أو ضخمة.
> - `kube-root-ca.crt` موجود تلقائيًا في ==كل Namespace== — شهادة الـ Cluster، ليس من إنشائك.
> - الفرق الجوهري عن [[#16. Secrets|Secrets]]: ConfigMap للقيم العادية فقط — لا كلمات مرور.

> [!example]- 📄 لاب Redis: ملف إعدادات كامل عبر Volume — اضغط للفتح
> ```yaml
> # redis-configmap.yaml — النسخة الأولى: إعداد فارغ
> apiVersion: v1
> kind: ConfigMap
> metadata:
>   name: redis-configmap
> data:
>   redis-config: ""
> ```
> ```yaml
> # redis.yaml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: redis
> spec:
>   containers:
>     - name: redis
>       image: redis
>       command:
>         - redis-server
>         - "/redis-master/redis.conf"    # يشغّل redis بملف الإعدادات المركَّب
>       env:
>         - name: MASTER
>           value: "true"
>       ports:
>         - containerPort: 6379
>       resources:
>         limits:
>           cpu: "0.1"
>       volumeMounts:
>         - mountPath: /redis-master-data
>           name: data
>         - mountPath: /redis-master
>           name: config
>   volumes:
>     - name: data
>       emptyDir: {}
>     - name: config
>       configMap:
>         name: redis-configmap
>         items:
>           - key: redis-config      # المفتاح في الـ ConfigMap
>             path: redis.conf       # اسم الملف داخل الحاوية
> ```
> ```bash
> kubectl apply -f redis-configmap.yaml
> kubectl apply -f redis.yaml
> kubectl exec -it redis -- redis-cli
> # CONFIG GET maxmemory          → "0"
> # CONFIG GET maxmemory-policy   → "noeviction"   (الافتراضيات)
> exit
>
> # الآن عدّل redis-configmap.yaml ليصبح:
> # data:
> #   redis-config: |
> #     maxmemory 5mb
> #     maxmemory-policy allkeys-lru
> kubectl apply -f redis-configmap.yaml
> kubectl delete pod redis          # إعادة الإنشاء ضرورية
> kubectl apply -f redis.yaml
> kubectl exec -it redis -- redis-cli
> # CONFIG GET maxmemory          → "5242880"
> # CONFIG GET maxmemory-policy   → "allkeys-lru"
> ```
> **مختصر المخرجات:**
> ```text
> # قبل التعديل:
> 1) "maxmemory"          2) "0"
> 1) "maxmemory-policy"   2) "noeviction"
> # بعد التعديل وإعادة الإنشاء:
> 1) "maxmemory"          2) "5242880"
> 1) "maxmemory-policy"   2) "allkeys-lru"
> ```
> **ماذا تلاحظ؟**
> - `5242880` بايت = 5mb بالضبط — الإعداد وصل فعلًا من الـ ConfigMap إلى ملف `redis.conf` داخل الحاوية.
> - الـ Pod قرأ الملف ==عند الإقلاع فقط== — لهذا حذفناه وأعدنا إنشاءه بعد التعديل.
> - `items` هي جسر الترجمة: مفتاح باسم `redis-config` يظهر كملف باسم `redis.conf`.

---

## 16. Secrets

> [!question] لماذا؟
> كلمات المرور والتوكنات والمفاتيح لا توضع في ConfigMap ولا في الكود ولا في الصورة. الـ **Secret** كائن مخصص للبيانات الحساسة: يُدار بصلاحيات منفصلة، ويُستهلك كمتغيرات بيئة أو ملفات، بحجم أقصى ==1MB==.

> [!danger] تحذير جوهري: base64 ليس تشفيرًا
> قيم الـ Secrets مخزنة بترميز **base64** فقط — ==أي شخص يملك صلاحية قراءة الـ Secret يفك الترميز بأمر واحد==.
> الحماية الحقيقية تأتي من: RBAC صارم + تفعيل Encryption at Rest في etcd + أدوات مثل Sealed Secrets أو External Secrets.

### ⚙️ كيف تعمل؟
1. أنواع جاهزة لكل غرض:

| النوع | الاستخدام |
| --- | --- |
| `Opaque` | ==الافتراضي== — أي بيانات key-value |
| `kubernetes.io/service-account-token` | توكن ServiceAccount للوصول للـ API |
| `kubernetes.io/basic-auth` | يحوي مفتاحي `username` و `password` |
| `kubernetes.io/ssh-auth` | يحوي `ssh-privatekey` |
| `kubernetes.io/tls` | يحوي `tls.crt` و `tls.key` (لـ [[#13. Ingress\|Ingress]] مثلًا) |
| `kubernetes.io/dockerconfigjson` | بيانات دخول Registry → `imagePullSecrets` |
| `bootstrap.kubernetes.io/token` | توكن انضمام Nodes جديدة للـ Cluster |

2. حقلان للإدخال: `data` (قيم base64 جاهزة) و `stringData` (نص صريح ==يُرمَّز تلقائيًا== عند الإنشاء — أسهل للبشر).
3. الاستهلاك: `secretKeyRef` لمفتاح واحد، `envFrom` للكل، أو Volume (كل مفتاح = ملف، ويُخزَّن في ==tmpfs أي RAM== لا على قرص الـ Node).
4. متغيرات البيئة قد تتسرب عبر Logs أو dump للأخطاء → للبيانات شديدة الحساسية فضّل الـ Volume.

### 🔑 الكود الأساسي

```bash
kubectl create secret generic my-secret --from-literal=MARIADB_ROOT_PASSWORD=passcode1
```
```yaml
env:
  - name: SECRET_SERVERUSER
    valueFrom:
      secretKeyRef:
        name: server-user
        key: server-username
```

> [!example]- 📄 الإنشاء والفحص (وأوامر الأنواع الخاصة) — اضغط للفتح
> ```bash
> kubectl create secret generic test-secret --from-literal='username=admin' --from-literal='password=1234567890'
> kubectl create secret generic my-secret --from-literal=MARIADB_ROOT_PASSWORD=passcode1
> kubectl get secrets
> kubectl describe secrets my-secret
> kubectl get secrets my-secret -o yaml
>
> # فك الترميز (وأثبت لنفسك أن base64 ليس حماية):
> echo 'cGFzc2NvZGUx' | base64 -d        # → passcode1
> # والترميز عند كتابة data يدويًا:
> echo -n 'admin' | base64               # → YWRtaW4=
>
> # أنواع خاصة بأوامر مخصصة:
> kubectl create secret docker-registry regcred \
>   --docker-server=index.docker.io --docker-username=<user> --docker-password=<token>
> kubectl create secret tls my-tls --cert=tls.crt --key=tls.key
> ```
> **مختصر المخرجات:**
> ```text
> $ kubectl describe secrets my-secret
> Type:  Opaque
> Data
> ====
> MARIADB_ROOT_PASSWORD:  9 bytes        ← لا يعرض القيمة
>
> $ kubectl get secrets my-secret -o yaml
> data:
>   MARIADB_ROOT_PASSWORD: cGFzc2NvZGUx  ← base64 مكشوف
> ```
> **ماذا تلاحظ؟**
> - `describe` يخفي القيم (يعرض عدد البايتات) لكن `-o yaml` يكشفها بترميز قابل للفك — ==الصلاحيات هي خط الدفاع الحقيقي==.
> - سر `regcred` يُستخدم في Pod هكذا: `spec.imagePullSecrets: [{name: regcred}]` لسحب صور خاصة ([[#12. Node.js App on Kubernetes|القسم 12]]).

> [!example]- 📄 لاب MariaDB: من CrashLoopBackOff إلى Running — اضغط للفتح
> ```bash
> kubectl create deployment mariadb --image=mariadb
> kubectl get po                          # CrashLoopBackOff!
> kubectl logs <mariadb-pod>              # اقرأ سبب السقوط
>
> kubectl create secret generic my-secret --from-literal=MARIADB_ROOT_PASSWORD=passcode1
> kubectl set env deploy mariadb --from=secret/my-secret
> kubectl get po                          # Running
> ```
> **مختصر المخرجات:**
> ```text
> $ kubectl get po
> mariadb-ff7b9b4dc-lqwrc   0/1   CrashLoopBackOff   1 (5s ago)   9s
>
> $ kubectl logs mariadb-ff7b9b4dc-lqwrc
> # error: specify one of MARIADB_ROOT_PASSWORD, MARIADB_ALLOW_EMPTY_ROOT_PASSWORD ...
>
> $ kubectl set env deploy mariadb --from=secret/my-secret
> deployment.apps/mariadb env updated
>
> $ kubectl get po
> mariadb-7d9c8b5f6d-x2k4p   1/1   Running   0   20s
> ```
> **ماذا تلاحظ؟**
> - الصورة ==ترفض الإقلاع== بدون كلمة مرور root — والـ Logs أخبرتك بالمتغير المطلوب بالاسم.
> - `set env --from=secret` حقن كل مفاتيح السر كمتغيرات بيئة، وعدّله على الـ Deployment → ==Rolling Update تلقائي== أنشأ Pod جديدة سليمة.
> - هذا هو نمط التشخيص القياسي: `get po` ← `logs` ← أصلح ← راقب.

> [!example]- 📄 المانيفستات: data و stringData و basic-auth — اضغط للفتح
> ```yaml
> # db-secret.yaml — خليط بين الحقلين
> apiVersion: v1
> kind: Secret
> metadata:
>   name: db-secret
> type: Opaque
> data:                      # قيم مرمزة مسبقًا
>   username: YWRtaW4=
>   password: MWYyZDF1MmU2N2Rm
> stringData:                # نص صريح — يُرمّز عند الإنشاء
>   server: database-server
> ```
> ```yaml
> # db-secret-un.yaml — ملف إعدادات كامل كمفتاح واحد
> apiVersion: v1
> kind: Secret
> metadata:
>   name: db-secret-un
> type: Opaque
> stringData:
>   config.yaml: |
>     ytchannel: "https://www.youtube.com/c/codographia"
>     username: admin
>     password: password
> ```
> ```yaml
> # basic-auth.yaml — نوع مخصص يفرض مفتاحي username/password
> apiVersion: v1
> kind: Secret
> metadata:
>   name: secret-basic-auth
> type: kubernetes.io/basic-auth
> stringData:
>   username: admin
>   password: pa$$word
> ```
> ```bash
> kubectl apply -f db-secret.yaml
> kubectl apply -f db-secret-un.yaml
> kubectl apply -f basic-auth.yaml
> kubectl get secrets db-secret -o yaml
> kubectl get secrets db-secret-un -o yaml
> ```
> **ماذا تلاحظ؟**
> - عند القراءة بـ `-o yaml` ستجد كل شيء تحت `data` مرمزًا — حتى ما كتبته في `stringData`. الحقلان واجهة إدخال واحدة من الداخل.
> - تعدد الأسطر بـ `|` يجعل ملف إعدادات كامل قيمة مفتاح واحد — نفس فكرة ConfigMap لكن للبيانات الحساسة.

> [!example]- 📄 الاستهلاك كمتغير بيئة (secretKeyRef) — اضغط للفتح
> ```bash
> kubectl create secret generic server-user --from-literal=server-username='ca_admin'
> ```
> ```yaml
> # server-user.yaml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: env-server-user-secret
> spec:
>   containers:
>     - name: envvar-container
>       image: nginx
>       env:
>         - name: SECRET_SERVERUSER     # الاسم داخل الحاوية
>           valueFrom:
>             secretKeyRef:
>               name: server-user       # اسم الـ Secret
>               key: server-username    # المفتاح داخله
> ```
> ```bash
> kubectl apply -f server-user.yaml
> kubectl exec env-server-user-secret -- env | grep SECRET
> kubectl exec -it env-server-user-secret -- /bin/sh -c 'echo $SECRET_SERVERUSER'
> ```
> **مختصر المخرجات:**
> ```text
> SECRET_SERVERUSER=ca_admin
> ca_admin
> ```
> **ماذا تلاحظ؟** اسم المتغير داخل الحاوية حر تمامًا — لا يشترط أن يطابق اسم المفتاح في الـ Secret.

> [!example]- 📄 الاستهلاك كـ Volume (كل مفتاح = ملف) — اضغط للفتح
> ```yaml
> # my-secret.yaml
> apiVersion: v1
> kind: Secret
> metadata:
>   name: vol-secret
> data:
>   username: bXktYXBw            # my-app
>   password: Mzk1MjgkdmRnN0pi    # 39528$vdg7Jb
> ```
> ```yaml
> # pod-volume-secret.yaml
> apiVersion: v1
> kind: Pod
> metadata:
>   name: secret-vol-pod
> spec:
>   containers:
>     - name: secret-container
>       image: nginx
>       volumeMounts:
>         - name: secret-volume
>           mountPath: /etc/secret-volume
>           readOnly: true
>   volumes:
>     - name: secret-volume
>       secret:
>         secretName: vol-secret
> ```
> ```bash
> kubectl apply -f my-secret.yaml
> kubectl apply -f pod-volume-secret.yaml
> kubectl exec -it secret-vol-pod -- ls /etc/secret-volume
> kubectl exec -it secret-vol-pod -- cat /etc/secret-volume/username
> kubectl exec -it secret-vol-pod -- cat /etc/secret-volume/password
> ```
> **مختصر المخرجات:**
> ```text
> password  username
> my-app
> 39528$vdg7Jb
> ```
> **ماذا تلاحظ؟**
> - كل مفتاح أصبح ==ملفًا مستقلًا== محتواه القيمة مفكوكة الترميز — التطبيق يقرأه كأي ملف إعدادات.
> - `readOnly: true` يمنع أي تعديل عرضي من داخل الحاوية.
> - ملفات Secrets من نوع Volume تعيش في **tmpfs (RAM)** ولا تُكتب على قرص الـ Node — ميزة أمان إضافية على متغيرات البيئة.
> - نفس النمط ستراه في [[#17. StatefulSets|لاب MySQL]]: كلمة مرور الـ root تأتي من Secret عبر `secretKeyRef`.

---

## 17. StatefulSets

> [!question] لماذا؟
> الـ Deployment يعامل الـ Pods كنسخ ==متطابقة وقابلة للاستبدال==: أسماء عشوائية، وتخزين مشترك. هذا ممتاز لتطبيق Stateless (Web Server، CDN) حيث كل طلب يبدأ من الصفر.
> لكن قاعدة البيانات **Stateful**: تحفظ بيانات وحالة، وتحتاج كل نسخة ==هوية ثابتة== (اسم لا يتغير)، ==وتخزينًا خاصًا بها==، ==وترتيبًا مضمونًا== عند البدء والإيقاف. هذا هو دور الـ StatefulSet.

### ⚙️ كيف تعمل؟
1. **هوية ثابتة**: الأسماء تسلسلية `web-0`, `web-1`, `web-2` — لو مات `web-1` يعود ==بنفس الاسم== على أي Node.
2. **تخزين مستقل**: `volumeClaimTemplates` ينشئ PVC لكل نسخة تلقائيًا (`www-web-0`, `www-web-1`...) — لا مشاركة ([[#14. Storage|القسم 14]]).
3. **ترتيب صارم**: الإنشاء `0 → 1 → 2` (التالي لا يبدأ حتى يصبح السابق Ready)، والحذف بالعكس `2 → 1 → 0`.
4. **Headless Service** (`clusterIP: None`): بدل VIP واحد، يعيد DNS ==عنوان كل Pod على حدة==:

```text
web-0.nginx.default.svc.cluster.local
└ اسم الـ Pod ┘└ الخدمة ┘└ الـ Namespace ┘
```

5. ==لا ينشئ ReplicaSet== — متحكم الـ StatefulSet يدير الـ Pods مباشرة.

```mermaid
graph TB
    HS[Headless Service: nginx]
    STS[StatefulSet: web] -->|0 ثم 1 ثم 2| P0[web-0]
    STS --> P1[web-1]
    STS --> P2[web-2]
    P0 --> V0[(PVC: www-web-0)]
    P1 --> V1[(PVC: www-web-1)]
    P2 --> V2[(PVC: www-web-2)]
    HS -.->|DNS لكل Pod| P0
```

| | Deployment | StatefulSet |
| --- | --- | --- |
| الهوية | اسم + hash عشوائي | اسم + ==رقم تسلسلي ثابت== |
| النسخ | متطابقة قابلة للتبادل | ==غير قابلة للتبادل== |
| التخزين | PVC مشترك | PVC خاص لكل نسخة |
| الإنشاء/الحذف | عشوائي | تسلسلي صارم |
| الشبكة | Service عادية | Headless Service |
| ReplicaSet | نعم | لا |

> [!warning] حدود StatefulSets (اعرفها قبل الإنتاج)
> - لا توجد طريقة مدمجة لتوسيع الـ Volumes بعد إنشائها.
> - الـ Volumes ==لا تُحذف== عند حذف الـ StatefulSet (حماية للبيانات، لكنها تتراكم).
> - حذف الـ StatefulSet لا يضمن إنهاء الـ Pods بالترتيب.
> - الـ Headless Service تنشئها ==يدويًا== — لا تُنشأ تلقائيًا.
> - لا يوجد `rollout undo` مثل الـ Deployment.

### 🔑 الكود الأساسي

```yaml
# Headless Service — شرط الهوية الشبكية
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  clusterIP: None            # هذا ما يجعلها Headless
  selector:
    app: nginx
  ports:
    - port: 80
---
# داخل StatefulSet
spec:
  serviceName: "nginx"       # يجب أن يطابق الخدمة أعلاه
  replicas: 3
  volumeClaimTemplates:      # PVC مستقل لكل نسخة
    - metadata:
        name: www
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: "local-path"
        resources:
          requests:
            storage: 1Gi
```

> [!example]- 📄 لاب Nginx: الهوية الثابتة والترتيب (كامل) — اضغط للفتح
> ```yaml
> # simple-sts.yaml
> apiVersion: v1
> kind: Service
> metadata:
>   name: nginx
>   labels:
>     app: nginx
> spec:
>   ports:
>     - port: 80
>       name: web
>   clusterIP: None
>   selector:
>     app: nginx
> ---
> apiVersion: apps/v1
> kind: StatefulSet
> metadata:
>   name: web
> spec:
>   selector:
>     matchLabels:
>       app: nginx
>   serviceName: "nginx"
>   replicas: 3
>   minReadySeconds: 10
>   template:
>     metadata:
>       labels:
>         app: nginx
>     spec:
>       terminationGracePeriodSeconds: 10
>       containers:
>         - name: nginx
>           image: nginx
>           ports:
>             - containerPort: 80
>               name: web
>           volumeMounts:
>             - name: www
>               mountPath: /usr/share/nginx/html
>   volumeClaimTemplates:
>     - metadata:
>         name: www
>       spec:
>         accessModes: ["ReadWriteOnce"]
>         storageClassName: "local-path"
>         resources:
>           requests:
>             storage: 1Gi
> ```
> ```bash
> kubectl apply -f simple-sts.yaml
> kubectl get pods -w          # راقب: web-0 ثم web-1 ثم web-2 بالترتيب
> kubectl get sts,pvc,pv
> kubectl describe sts web
>
> # اختبر الهوية الثابتة:
> kubectl delete pod web-1
> kubectl get pods             # يعود بنفس الاسم web-1!
>
> # التوسيع والتقليص:
> kubectl scale sts web --replicas=5
> kubectl scale sts web --replicas=3    # يحذف web-4 ثم web-3
> ```
> **مختصر المخرجات:**
> ```text
> NAME      READY   STATUS    RESTARTS   AGE
> web-0     1/1     Running   0          60s
> web-1     1/1     Running   0          45s
> web-2     1/1     Running   0          30s
>
> NAME          STATUS   VOLUME         CAPACITY   STORAGECLASS
> www-web-0     Bound    pvc-a1b2c3..   1Gi        local-path
> www-web-1     Bound    pvc-d4e5f6..   1Gi        local-path
> www-web-2     Bound    pvc-g7h8i9..   1Gi        local-path
> ```
> **ماذا تلاحظ؟**
> - اسم الـ PVC = `اسم القالب` + `اسم الـ Pod` → ربط دائم لا يتغير حتى لو انتقل الـ Pod لـ Node أخرى.
> - حذف `web-1` يعيده ==بنفس الاسم ونفس الـ PVC== — قارن هذا بالـ Deployment حيث يعود باسم عشوائي جديد.
> - التقليص يحذف من ==الرقم الأكبر== نزولًا، عكس التوسيع.
> - حذف الـ STS نفسه يترك الـ PVCs موجودة — بياناتك لا تضيع بالغلط.

> [!example]- 📄 لاب MySQL: قاعدة بيانات حقيقية + الدرس الأهم — اضغط للفتح
> ```yaml
> # mysql-sts.yml
> apiVersion: v1
> kind: Secret
> metadata:
>   name: mysqlpwd
> data:
>   password: YWhtYWRtb2hleQ==      # ahmadmohey
> ---
> apiVersion: v1
> kind: Service
> metadata:
>   name: db-mysql
>   labels:
>     app: db-mysql
> spec:
>   type: ClusterIP
>   clusterIP: "None"              # Headless
>   selector:
>     app: db-mysql
>   ports:
>     - port: 3306
>       protocol: TCP
> ---
> apiVersion: apps/v1
> kind: StatefulSet
> metadata:
>   name: db-mysql
> spec:
>   selector:
>     matchLabels:
>       app: db-mysql
>   serviceName: db-mysql
>   replicas: 1
>   template:
>     metadata:
>       labels:
>         app: db-mysql
>     spec:
>       terminationGracePeriodSeconds: 10
>       containers:
>         - name: db-mysql
>           image: mysql:8
>           ports:
>             - containerPort: 3306
>               name: db-mysql
>           env:
>             - name: MYSQL_ROOT_PASSWORD
>               valueFrom:
>                 secretKeyRef:
>                   name: mysqlpwd
>                   key: password
>             - name: MYSQL_DATABASE
>               value: "db_db"
>           volumeMounts:
>             - mountPath: /var/lib/mysql
>               name: db-volume
>   volumeClaimTemplates:
>     - metadata:
>         name: db-volume
>       spec:
>         storageClassName: "local-path"   # أو standard في السحابة
>         accessModes: ["ReadWriteOnce"]
>         resources:
>           requests:
>             storage: 1Gi
> ```
> ```bash
> kubectl apply -f mysql-sts.yml
> kubectl get po                          # db-mysql-0
>
> # ادخل وأنشئ بيانات حقيقية:
> kubectl exec --stdin --tty db-mysql-0 -- /bin/bash
> mysql -u root -p                        # كلمة المرور: ahmadmohey
> ```
> ```sql
> CREATE DATABASE hr;
> USE hr;
> CREATE TABLE Employees (emp_id INT AUTO_INCREMENT, emp_name VARCHAR(150) NOT NULL, PRIMARY KEY(emp_id));
> INSERT INTO Employees (emp_name) VALUES ('Ahmad');
> SELECT * FROM Employees;
> ```
> ```bash
> # الآن وسّع إلى نسختين وافحص الثانية:
> kubectl scale sts db-mysql --replicas=2
> kubectl exec --stdin --tty db-mysql-1 -- /bin/bash
> mysql -u root -p
> # SHOW DATABASES;  → لا يوجد hr!
> ```
> **ماذا تلاحظ؟ (الدرس الأهم في القسم)**
> - `db-mysql-1` نسخة ==فارغة تمامًا==: StatefulSet يمنح هوية وتخزينًا مستقلين، لكنه ==لا ينسخ البيانات بين النسخ==.
> - الـ Replication مسؤولية محرك القاعدة نفسه (إعداد Master/Replica) أو **Operator** مخصص — وليس Kubernetes.
> - كلمة المرور جاءت من Secret عبر `secretKeyRef` — نفس نمط [[#16. Secrets|القسم 16]]. تحقق بنفسك: `echo 'YWhtYWRtb2hleQ==' | base64 -d`.

---

## 18. Jobs and CronJobs

> [!question] لماذا؟
> الـ Deployment يبقي الـ Pods تعمل ==للأبد==. لكن مهام مثل النسخ الاحتياطي، ترحيل بيانات، أو توليد تقرير يجب أن ==تعمل حتى تكتمل ثم تتوقف==. الـ **Job** يضمن عدد نجاحات محددًا مع إعادة المحاولة عند الفشل، والـ **CronJob** يشغّل Jobs حسب جدول زمني فلا تُنسى المهام الدورية.

### ⚙️ كيف تعمل؟
1. الـ Job ينشئ Pods ويعيد المحاولة عند الفشل (حتى `backoffLimit`)، ويكتمل عند بلوغ `completions` ناجحة.
2. ثلاثة أنماط تشغيل:

| النمط | الإعدادات | السلوك |
| --- | --- | --- |
| Non-parallel | (الافتراضي) | Pod واحدة — تنتهي المهمة بنجاحها |
| Fixed completion count | `completions: 5` + `parallelism: 2` | 5 نجاحات مطلوبة، اثنان يعملان معًا |
| Work queue | `parallelism: 3` فقط | عمال يسحبون من طابور حتى يفرغ |

3. `restartPolicy` داخل قالب الـ Job يجب أن تكون ==Never أو OnFailure== (لا يجوز Always).
4. حذف الـ Job يحذف Pods التابعة له؛ و`suspend` يوقف النشطة حتى الاستئناف.
5. الـ CronJob ينشئ Job جديدًا في كل موعد (نفس صيغة cron: دقيقة ساعة يوم شهر يوم-أسبوع — [crontab.guru](https://crontab.guru/))، ويتحكم في التزامن:

| concurrencyPolicy | السلوك |
| --- | --- |
| `Allow` | يسمح بتشغيلات متزامنة (الافتراضي) |
| `Forbid` | ==يتخطى== الجولة لو السابقة ما زالت تعمل |
| `Replace` | يوقف السابقة ويبدأ الجديدة |

### 🔑 الكود الأساسي

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi
spec:
  backoffLimit: 4              # أقصى عدد إعادة محاولات
  template:
    spec:
      restartPolicy: Never     # إلزامي: Never أو OnFailure
      containers:
        - name: pi
          image: perl:5.34
          command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
```

> [!example]- 📄 Jobs: منفرد ومتوازٍ + التنظيف التلقائي — اضغط للفتح
> ```yaml
> # pi-job.yaml — مهمة واحدة
> apiVersion: batch/v1
> kind: Job
> metadata:
>   name: pi
> spec:
>   backoffLimit: 4
>   activeDeadlineSeconds: 300        # فشل لو تجاوز 5 دقائق
>   ttlSecondsAfterFinished: 3600     # حذف تلقائي بعد ساعة من الاكتمال
>   template:
>     spec:
>       restartPolicy: Never
>       containers:
>         - name: pi
>           image: perl:5.34
>           command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
> ```
> ```yaml
> # batch-job.yaml — 5 مهام، اثنان بالتوازي، لكل Pod فهرس
> apiVersion: batch/v1
> kind: Job
> metadata:
>   name: batch
> spec:
>   completions: 5
>   parallelism: 2
>   completionMode: Indexed
>   template:
>     spec:
>       restartPolicy: Never
>       containers:
>         - name: worker
>           image: busybox
>           command: ["/bin/sh", "-c", "echo Processing item $JOB_COMPLETION_INDEX; sleep 5"]
> ```
> ```bash
> kubectl apply -f pi-job.yaml
> kubectl get jobs
> kubectl get pods
> kubectl logs <pi-pod>          # نتيجة الحساب
>
> kubectl apply -f batch-job.yaml
> kubectl get pods -w            # اثنان يعملان معًا حتى 5 نجاحات
> kubectl delete job pi batch    # يحذف الـ Pods معه
> ```
> **مختصر المخرجات:**
> ```text
> NAME    COMPLETIONS   DURATION   AGE
> pi      1/1           12s        20s
> batch   5/5           18s        30s
>
> NAME           READY   STATUS      RESTARTS   AGE
> pi-x2k4p       0/1     Completed   0          20s
> ```
> **ماذا تلاحظ؟**
> - الـ Pod تبقى بحالة ==Completed== ولا تُحذف — لتقرأ اللوجات بعدها. `ttlSecondsAfterFinished` يؤتمت التنظيف.
> - `JOB_COMPLETION_INDEX` يعطي كل Pod رقم مهمتها (0 إلى 4) — لتقسيم عمل كبير على العمال.
> - `activeDeadlineSeconds` سقف زمني للمهمة كلها مهما كانت المحاولات.

> [!example]- 📄 CronJob: نسخ احتياطي مجدول — اضغط للفتح
> ```yaml
> # backup-cronjob.yaml
> apiVersion: batch/v1
> kind: CronJob
> metadata:
>   name: backup
> spec:
>   schedule: "*/5 * * * *"            # كل 5 دقائق
>   concurrencyPolicy: Forbid
>   successfulJobsHistoryLimit: 3      # احتفظ بآخر 3 ناجحة فقط
>   failedJobsHistoryLimit: 1
>   jobTemplate:
>     spec:
>       template:
>         spec:
>           restartPolicy: OnFailure
>           containers:
>             - name: backup
>               image: busybox
>               command: ["/bin/sh", "-c", "echo Backup started at $(date); sleep 10; echo Done"]
> ```
> ```bash
> kubectl apply -f backup-cronjob.yaml
> kubectl get cronjob
> kubectl get jobs --watch           # Job جديد كل 5 دقائق
>
> # تشغيل فوري خارج الجدول (لاختبار المهمة):
> kubectl create job backup-manual --from=cronjob/backup
>
> # إيقاف الجدولة مؤقتًا بدون حذف:
> kubectl patch cronjob backup -p '{"spec":{"suspend":true}}'
> ```
> **مختصر المخرجات:**
> ```text
> NAME     SCHEDULE      SUSPEND   ACTIVE   LAST SCHEDULE   AGE
> backup   */5 * * * *   False     0        30s             6m
>
> NAME              COMPLETIONS   DURATION   AGE
> backup-28912345   1/1           11s        5m
> backup-28912350   1/1           10s        60s
> ```
> **ماذا تلاحظ؟**
> - اسم كل Job = `اسم الـ CronJob` + طابع زمني — سهل التتبع.
> - حدود السجل (`HistoryLimit`) تنظف الـ Jobs القديمة تلقائيًا فلا تتراكم.
> - `create job --from=cronjob` هو الطريق القياسي لاختبار مهمة مجدولة فورًا.

### 🛰️ DaemonSet + مقارنة سريعة بين أنواع الـ Workloads

الـ **DaemonSet** يضمن تشغيل ==نسخة واحدة من الـ Pod على كل Node== (أو Nodes محددة) في الـ Cluster؛ وعند إضافة Node جديدة يُجدوَل عليها الـ Pod تلقائيًا. يُستخدم لمهام مستوى العقدة مثل جمع اللوجات (`fluentd`)، المراقبة، وإضافات الشبكة (`kube-proxy` و CNI).

> [!example]- 📄 مثال مانيفست `DaemonSet` — اضغط للفتح
> ```yaml
> apiVersion: apps/v1
> kind: DaemonSet
> metadata:
>   name: fluentd
> spec:
>   selector:
>     matchLabels:
>       app: fluentd
>   template:
>     metadata:
>       labels:
>         app: fluentd
>     spec:
>       containers:
>         - name: fluentd
>           image: fluent/fluentd
> ```

| الـ Workload    | الغرض                  | النقطة الجوهرية                 | أمثلة استخدام              |
| --------------- | ---------------------- | ------------------------------- | -------------------------- |
| **Deployment**  | تطبيقات Stateless      | نسخ متطابقة قابلة للتبادل       | Web servers، APIs          |
| **StatefulSet** | تطبيقات Stateful       | هوية ثابتة، ترتيب، وتخزين مستقل | MySQL، MongoDB، Kafka      |
| **DaemonSet**   | خدمات على كل Node      | Pod واحد على كل Node            | Fluentd، Monitoring، CNI   |
| **Job**         | مهمة تُنفّذ مرة وتنتهي | تتوقف بعد النجاح/الفشل          | Batch jobs، Data migration |
| **CronJob**     | مهمة مجدولة دوريًا     | ينشئ Jobs حسب جدول cron         | Backups، Reports، Cleanup  |

---

## 19. Security: RBAC, ServiceAccounts and NetworkPolicies

> [!question] لماذا؟
> يوفر Kubernetes عدة طبقات لحماية الـ Cluster والتطبيقات والبيانات وفق أربعة أهداف: **Authentication** (من أنت؟)، **Authorization** (ماذا يُسمح لك أن تفعل؟)، **Isolation** (عزل الأحمال)، و**Audit & Monitoring** (تتبع واكتشاف المشاكل).

### ⚙️ كيف تعمل؟

#### 1. RBAC (Role-Based Access Control)
يتحكم في من يستطيع تنفيذ إجراءات معينة على موارد Kubernetes وفق مبدأ ==أقل صلاحية ممكنة (Least Privilege)==:
- **`Role`** + **`RoleBinding`**: صلاحيات محصورة داخل **Namespace واحد**.
- **`ClusterRole`** + **`ClusterRoleBinding`**: صلاحيات على مستوى **الـ Cluster بالكامل**.

```mermaid
graph LR
    S[User / Group / ServiceAccount] -->|RoleBinding / ClusterRoleBinding| R[Role / ClusterRole]
    R -->|verbs: get, list, watch| Res[Resources: Pods, Deployments, Services]
```

#### 2. ServiceAccount
- يمنح **هوية (Identity)** للعمليات والتطبيقات العاملة داخل الـ Pods للتخاطب المصرّح به مع **Kubernetes API Server**.
- كل Namespace يحتوي على `default` ServiceAccount تلقائيًا، لكن الأفضل إنشاء ServiceAccount مخصص بصلاحيات دنيا لكل تطبيق وربطه عبر `spec.serviceAccountName`.

#### 3. NetworkPolicy
- يتحكم في حركة الشبكة (الترافيك) الداخلة (`Ingress`) والخارجة (`Egress`) من وإلى الـ Pods لتحقيق العزل بين التطبيقات.
- تُحدَّد قواعد السماح والمنع بناءً على: **Pod Selectors**، أو **Namespaces**، أو **IP Blocks**، والمنافذ (`ports`).

> [!tip] أفضل ممارسات الأمان (Security Best Practices)
> - استخدم **RBAC** دائمًا وتجنب منح `cluster-admin` إلا للضرورة القصوى.
> - أنشئ **ServiceAccounts** مخصصة لكل تطبيق بدل الاعتماد على `default`.
> - قيّد حركة الشبكة بين التطبيقات باستخدام **NetworkPolicies**.
> - فعّل المراقبة وسجلات التدقيق (**Monitoring & Auditing**) باستمرار.

> [!example]- 📄 أمثلة YAML: RBAC و ServiceAccount و NetworkPolicy — اضغط للفتح
> ```yaml
> # 1) RBAC: Role + RoleBinding (قراءة Pods داخل namespace dev فقط)
> apiVersion: rbac.authorization.k8s.io/v1
> kind: Role
> metadata:
>   name: pod-reader
>   namespace: dev
> rules:
>   - apiGroups: [""]
>     resources: ["pods"]
>     verbs: ["get", "list", "watch"]
> ---
> apiVersion: rbac.authorization.k8s.io/v1
> kind: RoleBinding
> metadata:
>   name: read-pods
>   namespace: dev
> subjects:
>   - kind: User
>     name: alice
> roleRef:
>   kind: Role
>   name: pod-reader
>   apiGroup: rbac.authorization.k8s.io
> ```
> ```yaml
> # 2) ServiceAccount + ربطه بـ Pod
> apiVersion: v1
> kind: ServiceAccount
> metadata:
>   name: my-sa
>   namespace: dev
> ---
> apiVersion: v1
> kind: Pod
> metadata:
>   name: my-pod
>   namespace: dev
> spec:
>   serviceAccountName: my-sa
>   containers:
>     - name: app
>       image: nginx
> ```
> ```yaml
> # 3) NetworkPolicy: السماح للـ frontend فقط بالوصول للـ backend على منفذ 80
> apiVersion: networking.k8s.io/v1
> kind: NetworkPolicy
> metadata:
>   name: allow-frontend-to-backend
>   namespace: app
> spec:
>   podSelector:
>     matchLabels:
>       app: backend
>   policyTypes:
>     - Ingress
>   ingress:
>     - from:
>         - podSelector:
>             matchLabels:
>               app: frontend
>       ports:
>         - protocol: TCP
>           port: 80
> ```

---

## 20. Dashboard and Headlamp

> [!question] لماذا؟
> الـ CLI قوي، لكن واجهة رسومية تسرّع الفهم والاستكشاف (خصوصًا أثناء التعلم): رؤية الكائنات، اللوجات، والأحداث بنقرة. الخياران: **Kubernetes Dashboard** الرسمي، و**Headlamp** الأحدث (قابل للتوسع بالإضافات). وفي لابات عن بُعد نحتاج نفقًا للوصول للواجهة.

### ⚙️ كيف تعمل؟
1. تثبيت الواجهة ينشئ namespace خاصًا بها (`kubernetes-dashboard` أو `headlamp`).
2. الدخول يحتاج **توكن**: ننشئ ServiceAccount ونربطه بصلاحية، ثم نولّد توكنًا بـ `kubectl create token`.
3. الوصول المحلي: `port-forward` ثم المتصفح. الوصول الخارجي في اللابات: **ngrok** أو **zrok**.
4. Headlamp يُثبَّت عبر **Helm** (مدير حزم Kubernetes) ويمكن تعريضه مباشرة بـ NodePort.

> [!danger] تحذيران أمنيان
> - ربط `cluster-admin` بواجهة مكشوفة = ==تحكم كامل بالـ Cluster لأي شخص يملك الرابط==. هذا للّابات فقط؛ في الإنتاج: صلاحيات دنيا وبلا تعريض عام.
> - التوكنات (ngrok وغيرها) ==لا تُكتب داخل ملفات الملاحظات أو الكود== — استخدم placeholders ومتغيرات بيئة، وألغِ أي توكن تسرّب سابقًا من لوحة المزود.

### 🔑 الكود الأساسي
```bash
kubectl create serviceaccount admin-user -n kubernetes-dashboard
kubectl create clusterrolebinding admin-user-binding \
  --clusterrole=cluster-admin \
  --serviceaccount=kubernetes-dashboard:admin-user
kubectl create token admin-user -n kubernetes-dashboard
kubectl port-forward -n kubernetes-dashboard svc/kubernetes-dashboard 9090:443
# ثم افتح https://localhost:9090 والصق التوكن
```

> [!example]- 📄 Kubernetes Dashboard + نفق ngrok (كامل) — اضغط للفتح
> ```bash
> # 1) التثبيت
> kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
> kubectl get pods -n kubernetes-dashboard
> # انتظر Running للـ dashboard والـ metrics-scraper
>
> # 2) الحساب والتوكن (أوامر الكود الأساسي أعلاه)
>
> # 3) الوصول المحلي — اترك الأمر يعمل
> kubectl port-forward -n kubernetes-dashboard svc/kubernetes-dashboard 9090:443
>
> # 4) وصول خارجي للّاب عبر ngrok
> curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.asc | sudo tee /etc/apt/trusted.gpg.d/ngrok.asc >/dev/null
> echo "deb https://ngrok-agent.s3.amazonaws.com buster main" | sudo tee /etc/apt/sources.list.d/ngrok.list
> sudo apt update && sudo apt install ngrok
> ngrok config add-authtoken <YOUR_NGROK_TOKEN>
> ngrok http https://localhost:9090
>
> # إنهاء النفق:
> killall ngrok
> ```
> **ماذا تلاحظ؟**
> - تحذير الشهادة في المتصفح طبيعي — الـ Dashboard يقدم HTTPS بشهادة ذاتية التوقيع.
> - التوكن ==مؤقت== (ساعة افتراضيًا): أعد توليده بـ `kubectl create token` عند انتهائه.
> - الطريقة الحديثة للتوكن هي `create token` — منذ الإصدار 1.24 لم تعد Secrets التوكن تُنشأ تلقائيًا لكل ServiceAccount.
> - لاحظ `https://` في أمر ngrok — لأن الهدف نفسه HTTPS وليس HTTP.

> [!example]- 📄 Headlamp عبر Helm + zrok (كامل) — اضغط للفتح
> ```bash
> # 1) التثبيت بـ Helm
> helm repo add headlamp https://kubernetes-sigs.github.io/headlamp/
> helm repo update
> kubectl create namespace headlamp --dry-run=client -o yaml | kubectl apply -f -
> helm install headlamp headlamp/headlamp \
>   --namespace headlamp \
>   --set service.type=NodePort \
>   --set service.nodePort=30003
>
> # 2) الحساب والتوكن
> kubectl -n headlamp create serviceaccount headlamp-admin
> kubectl create clusterrolebinding headlamp-admin \
>   --serviceaccount=headlamp:headlamp-admin \
>   --clusterrole=cluster-admin
> kubectl create token headlamp-admin -n headlamp
> kubectl get svc -n headlamp
>
> # 3) الوصول: مباشرة عبر NodePort أو نفق عام للّاب
> # http://<NODE_IP>:30003
> zrok share public http://node01:30003
>
> # تنظيف الحساب عند الحاجة (idempotent):
> kubectl -n headlamp delete serviceaccount headlamp-admin --ignore-not-found
> kubectl delete clusterrolebinding headlamp-admin --ignore-not-found
> ```
> **ماذا تلاحظ؟**
> - `--set` يتجاوز قيم الـ Chart الافتراضية — هكذا حوّلنا الخدمة إلى NodePort بمنفذ ثابت.
> - نمط `create ns --dry-run=client -o yaml | apply -f -` يجعل الأمر ==idempotent== (لا يفشل لو موجود).
> - بديل ممتاز بلا متصفح: **k9s** — واجهة طرفية قوية (رابطها في الملحق).

---

## 21. Resources and Tools

> [!info] عن هذا الملحق
> كل الروابط والمصادر المجمعة من الملاحظتين، مصنفة داخل Toggles — افتح ما تحتاجه فقط.

> [!example]- 📚 مصادر الدورة والمذاكرة — اضغط للفتح
> - [ملاحظات CKA — KodeKloud](https://notes.kodekloud.com/docs/CKA-Certification-Course-Certified-Kubernetes-Administrator/Core-Concepts/Namespaces)
> - [ريبو دورة CKA الرسمي](https://github.com/kodekloudhub/certified-kubernetes-administrator-course)
> - [Kubernetes by Example](https://kubebyexample.com/)
> - [CKAD Study Guide — bmuschko](https://github.com/bmuschko/ckad-study-guide/tree/master)
> - [Kubernetes Workload Resources — شرح كامل](https://wiki.advizors.net/s/MTc1NTE3NzU2NjA1NS0wLnplanNuYW1i)
> - [توثيق Namespaces الرسمي](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
> - [توثيق Ingress الرسمي](https://kubernetes.io/docs/concepts/services-networking/ingress/)
> - [DevOps Interview Questions — rohitg00](https://github.com/rohitg00/devops-interview-questions)
> - [مقابلات DevOps Community](https://interview.devopscommunity.in/topic/core-devops-concepts)
> - [أسئلة RHCSA EX200 (شهادة مساندة)](https://github.com/Abdulhamid97Mousa/RHCSA-EX200/tree/main/EX200-Exam-Questions)
> - [Kubernetes: Trusted TLS Certificate with LoadBalancer & Ingress — Omar Ahmed](https://dev.to/omar_ahmed/kubernetes-trusted-tls-certificate-with-a-loadbalancer-service-and-ingress-535e)

> [!example]- 🧪 لابات ومحاكيات امتحان — اضغط للفتح
> - [Play with Kubernetes](https://labs.play-with-k8s.com/) — Cluster مؤقت في المتصفح
> - [Killercoda Kubernetes](https://killercoda.com/kubernetes) — لابات فورية
> - [KodeKloud YAML Free Labs](https://kodekloud.com/pages/free-labs/kubernetes/yaml)
> - [KodeKloud Engineer — مجتمع مهام واقعية](https://kodekloud.com/community/c/kodekloud-engineer/8)
> - [K8s Simulation](https://k8simulation.com/)
> - [CK-X — محاكي CKA/CKAD/CKS بوقت محدد](https://github.com/sailor-sh/CK-X)
> - [Kubernetes Goat — لاب أمني مصمم للاختراق](https://madhuakula.com/kubernetes-goat/)
> - [k8s-cluster-rescue — سيناريوهات إنقاذ Cluster معطوب](https://github.com/Omar-268/k8s-cluster-rescue)

> [!example]- 🖥️ واجهات وأدوات Cluster — اضغط للفتح
> - [k9s](https://k9scli.io/) — واجهة طرفية الأشهر لإدارة الـ Cluster
> - [Kubeli](https://github.com/atilladeniz/Kubeli) — واجهة سطح مكتب
> - [Kite](https://github.com/kite-org/kite) — لوحة تحكم خفيفة
> - [kubie](https://github.com/sbstp/kubie) — إدارة contexts وnamespaces بلا أخطاء
> - [kftray](https://github.com/hcavarsan/kftray) — مدير port-forward لعدة اتصالات
> - [lfk](https://github.com/janosmiko/lfk) / [Radar](https://github.com/skyhook-io/radar) / [PigeonEye](https://github.com/tackish/pigeoneye) / [cubebot](https://github.com/vicotrbb/cubebot) — أدوات إضافية للاستكشاف

> [!example]- 📊 لوجات ومراقبة وذكاء اصطناعي — اضغط للفتح
> - [Kubetail](https://github.com/kubetail-org/kubetail) — لوجات عدة Pods في تدفق واحد
> - [LazyJournal](https://github.com/Lifailon/lazyjournal) — متصفح لوجات طرفي
> - [Kubeshark](https://github.com/kubeshark/kubeshark) — التقاط وتحليل ترافيك الـ API داخل الـ Cluster
> - [Kuberhealthy](https://github.com/kuberhealthy/kuberhealthy) — فحوصات صحة دورية تُنشر كـ Jobs
> - [Perforator — Yandex](https://github.com/yandex/perforator) — Continuous Profiling
> - [K8sGPT](https://github.com/johnbedeir/K8sGPT) — تشخيص المشاكل بالذكاء الاصطناعي
> - [Kagent](https://github.com/kagent-dev/kagent) و[نسخة johnbedeir](https://github.com/johnbedeir/Kagent) — وكلاء AI للـ Cluster
> - https://github.com/getseabird/seabird  Native Kubernetes desktop IDE
> - https://github.com/vortilis/vorpilot

> [!example]- 🧰 توليد YAML وبرمجة وشبكة — اضغط للفتح
> - [Kube Composer — الموقع](https://kube-composer.com/) و[الريبو](https://github.com/same7ammar/kube-composer) — مولد YAML مرئي
> - [kr8s](https://github.com/Kr8s-org/Kr8s) — عميل Python بأسلوب kubectl
> - [NetworkPolicy Editor](https://editor.networkpolicy.io/) — بناء سياسات الشبكة رسوميًا
> - [nip.io](https://nip.io/) — DNS سحري يغنيك عن /etc/hosts في لابات Ingress

> [!example]- 🏗️ منصات وبنية متقدمة — اضغط للفتح
> - [Nomad — HashiCorp](https://github.com/hashicorp/nomad) — منسق أحمال بديل أبسط
> - [Capsule](https://github.com/projectcapsule/capsule) — Multi-tenancy فوق الـ Namespaces
> - [Flagger](https://flagger.app/) — أتمتة Canary بالتدريج حسب المقاييس
> - [kro](https://kro.run/docs/overview/) — تجميع موارد في كائن واحد مخصص
> - [Istio](https://github.com/istio/istio) — Service Mesh كامل
> - [KEDA](https://github.com/kedacore/keda) — توسيع تلقائي حسب الأحداث (طوابير، Kafka...)
> - [Dapr](https://github.com/dapr/dapr) — واجهات جاهزة للتطبيقات الموزعة
> - [Envoy](https://github.com/envoyproxy/envoy) — البروكسي الذي تبنى عليه meshes كثيرة
> - [Karpenter](https://github.com/kubernetes-sigs/karpenter) — تجهيز Nodes تلقائيًا حسب الطلب
> - Ingress Controllers بديلة: [Contour](https://projectcontour.io/docs/1.33/) — [Traefik](https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-ingress-nginx/) — [HAProxy](https://www.haproxy.org/)
> - https://github.com/falcosecurity/falco
> - https://github.com/cilium/cilium
> - https://github.com/fluxcd/flux2
> - https://github.com/rancher/rancher
> - https://github.com/rancher/rke2

> [!example]- 🚀 مشاريع تطبيقية للتعلم — اضغط للفتح
> - [DevOpsLand — xavki (Kubernetes)](https://gitlab.com/xavki/devopsland/-/tree/master/kubernetes?ref_type=heads)
> - [Into the DevOps — Terraform](https://github.com/NotHarshhaa/into-the-devops/tree/master/topics/terraform)
> - [DevSecOps CI/CD بـ GitHub Actions و ArgoCD ومراقبة](https://github.com/omar99elnemr/DevSecOps-CI-CD-Pipline-using-Github-Actions-and-ArgoCD-with-monitoring/)
> - [k8s-weather — تطبيق طقس على Kubernetes](https://github.com/engymahmoud21/k8s-weather/)
> - [محاكاة تصيّد Paypal — مشروع أمني على K8s](https://github.com/rawdaessamrou/Paypal-Phishing-Simulation-Kubernetes-Project/)
> - [نشر LAMP آلي بـ Bash](https://github.com/omartamer630/automated_lamp_deployment_using_bash)
> - [Office365 Scripts](https://github.com/Zanrose/office365-scripts/)

> [!success] اكتملت المذكرة 🎉
> 20 قسمًا: من المعمارية حتى StatefulSets وJobs ولوحات التحكم.
> تنقّل من [[#📑 الفهرس]] — وكل قسم: لماذا ← كيف ← الكود الأساسي ← المانيفست والأوامر كاملة داخل Toggle مطوي.

## 🗺️ Map of Content (MOC)

- [[Docker]]
- [[Github Action]]
- [[Helm]]