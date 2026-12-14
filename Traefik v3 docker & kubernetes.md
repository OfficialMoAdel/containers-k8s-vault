---
title: دليل Traefik v3 الشامل (Docker Compose & Kubernetes — النسخة النهائية المدمجة)
date: 2026-12-05
tags:
  - devops
  - traefik
  - docker
  - docker-compose
  - kubernetes
  - gateway-api
  - cert-manager
  - reverse-proxy
  - sysadmin
  - helm
  - prometheus
aliases:
  - Traefik v3 Complete Guide
  - Traefik v3 Docker Guide
  - Traefik K8s Gateway API Guide
  - دليل Traefik الشامل
status: completed
---

# دليل Traefik v3 الشامل (Docker Compose & Kubernetes)

> [!abstract] ملخص الدليل المدمج
> مرجع عملي متكامل ومفصّل سطراً بسطر يجمع المسارين كاملين لاحتراف **Traefik v3**:
> 1. **القسم الأول:** تشغيل وتأمين **Traefik v3** مع **Docker Compose** في بيئة Production مؤمّنة، مع شرح أين تضع كل `command:` و `labels:` وملفات `dynamic/*.yml` وجسر الانتقال إلى Kubernetes.
> 2. **القسم الثاني:** تشغيل **Traefik v3** على **Kubernetes** باستخدام معيار **Gateway API** وأتمتة شهادات TLS عبر **cert-manager**، وصولاً إلى بيئة إنتاج عالية التوافر (HA) ومؤمّنة، وخطة الهجرة بدون توقف، وأوامر التشخيص وبنوك أسئلة الإنترفيو.

---

## الفهرس الشامل

### القسم الأول: Traefik v3 مع Docker Compose
- [[#الدرس 0001 النموذج الذهني لـ Traefik وأول Stack بـ Docker Compose]]
- [[#الدرس 0002 HTTPS التلقائي (Let's Encrypt) وتأمين الـ Dashboard]]
- [[#الدرس 0003 الـ Middlewares المتقدمة وعزل شبكات Docker]]
- [[#الدرس 0004 الـ File Provider وتوزيع الأحمال والـ Observability]]
- [[#الدرس 0005 تأمين الإنتاج (Production Hardening) وجسر Kubernetes]]
- [[#الورقة المرجعية الشاملة (Docker Compose Cheat Sheet)]]
- [[#بنك أسئلة الإنترفيو (Docker Compose — SysAdmin / DevOps)]]

### القسم الثاني: Traefik v3 على Kubernetes (Gateway API & cert-manager)
- [[#الدرس K8s-0001 معمارية Gateway API وتثبيت Traefik v3 عبر Helm]]
- [[#الدرس K8s-0002 أتمتة شهادات HTTPS عبر cert-manager مع Gateway API]]
- [[#الدرس K8s-0003 توزيع الأحمال (Canary)، الفلاتر، وعزل الموارد بـ ReferenceGrant]]
- [[#الدرس K8s-0004 تشغيل Traefik في الإنتاج (HA، التأمين، والـ Observability)]]
- [[#الدرس K8s-0005 استكشاف الأعطال المتقدم، الهجرة إلى Gateway API، والورقة المرجعية]]
- [[#الورقة المرجعية الشاملة (Kubernetes Cheat Sheet)]]
- [[#بنك أسئلة الإنترفيو (Kubernetes — Senior DevOps / Platform Engineer)]]

### المصادر
- [[#المصادر الرسمية]]

---

# القسم الأول: Traefik v3 مع Docker Compose وجسر Kubernetes

## الدرس 0001: النموذج الذهني لـ Traefik وأول Stack بـ Docker Compose

### 1. الفرق الجوهري: Static vs Dynamic Configuration (أين أضع `command:` وأين أضع `labels:`؟)

في Traefik، لا نعدل ملفات التوجيه يدوياً ولا نعمل Reload عند إضافة كل خدمة؛ بل يراقب Traefik أحداث Docker عبر الـ Socket ويحدّث المسارات لحظياً.

| النوع | متى يُقرأ؟ | أين يُكتب؟ | أمثلة |
| :--- | :--- | :--- | :--- |
| **Static Configuration** | عند التشغيل فقط (يتطلب **Restart**) | `command:` أو `traefik.yml` (داخل حاوية `traefik` فقط) | `EntryPoints` (`:80`, `:443`)، `Providers` (`docker`, `file`)، `CertificateResolvers` |
| **Dynamic Configuration** | لحظياً (**Hot Reload** بدون Restart) | `Docker Labels` (داخل حاوية تطبيقك) أو `File Provider` | `Routers`، `Middlewares`، `Services` |

> [!info] القاعدة الذهبية لتوزيع الإعدادات
> - **قسم `command:`** يوضع **حصرياً داخل خدمة `traefik`**.
> - **قسم `labels:`** يوضع **داخل كل حاوية تطبيق تريد نشرها** (مثل `whoami` أو `n8n` أو `wordpress`). الاستثناء الوحيد هو لوحة تحكم Traefik نفسها، فنضع الـ labels الخاصة بها على حاوية `traefik`.

### 2. مسار الطلب داخل Traefik

```text
Client (Browser / curl) ──▶ EntryPoint (:80/:443) ──▶ Router (Host/Path) ──▶ Middleware (اختياري) ──▶ Service (Container:Port)
```

> [!tip] أفضل الممارسات الأمنية من اليوم الأول
> - اربط الـ Docker Socket بـ `:ro` في التجارب المحلية، ولا تترك `exposedbydefault=true` أبداً.
> - فعّل دائماً `--providers.docker.exposedbydefault=false` حتى لا يكشف Traefik قواعد البيانات تلقائياً، بل فقط الحاويات التي تحمل `traefik.enable=true`.

### 3. قاعدة تشريح أي Label في Traefik

كل سطر في `labels:` يتكون من **3 أجزاء فقط**:
```text
traefik.http.routers.  +  <اسم_تختاره_أنت>  +  .rule=  +  <القيمة_لتطبيقك>
     (جزء ثابت)              (مثل: n8n)       (ثابت)     (مثل: Host(`n8n.local`))
```

### 4. اللاب العملي الأول (`docker-compose.yml`)

> [!example]- كود اللاب العملي الأول (`docker-compose.yml`)
> ```yaml
> services:
>   traefik:
>     image: traefik:v3.2
>     container_name: traefik
>     command:
>       - "--api.insecure=true"                         # للتجربة المحلية فقط - سنؤمّنه في الدرس 2
>       - "--providers.docker=true"
>       - "--providers.docker.exposedbydefault=false"   # أمان: لا تكشف أي حاوية إلا بـ traefik.enable=true
>       - "--entrypoints.web.address=:80"
>     ports:
>       - "80:80"
>       - "8080:8080"
>     volumes:
>       - /var/run/docker.sock:/var/run/docker.sock:ro
>     networks:
>       - proxy
> 
>   whoami:
>     image: traefik/whoami
>     container_name: whoami
>     labels:
>       - "traefik.enable=true"
>       - "traefik.http.routers.whoami.rule=Host(`whoami.localhost`)"
>       - "traefik.http.routers.whoami.entrypoints=web"
>       - "traefik.http.services.whoami.loadbalancer.server.port=80"
>     networks:
>       - proxy
> 
> networks:
>   proxy:
>     name: proxy
> ```

#### تشريح `command:` و `ports:` و `volumes:` (في حاوية `traefik` فقط)
| السطر | ماذا يفعل بالضبط؟ | هل أعدّله لتطبيقي؟ ومتى؟ |
| :--- | :--- | :--- |
| `--api.insecure=true` | يفتح لوحة التحكم (Dashboard) على المنفذ `8080` بدون كلمة سر. | **احذفه في الإنتاج!** للتجربة المحلية فقط، ونستبدله بـ `--api.dashboard=true` في الدرس 2. |
| `--providers.docker=true` | يخبر Traefik بمراقبة Docker Engine وقراءة الحاويات والـ Labels تلقائياً. | **ثابت دائماً** مع Docker. |
| `--providers.docker.exposedbydefault=false` | يمنع كشف الحاويات تلقائياً (مثل قواعد البيانات) ويجبر Traefik على تجاهل أي حاوية بدون `traefik.enable=true`. | **ثابت دائماً للأمان** — لا تجعله `true` أبداً. |
| `--entrypoints.web.address=:80` | يُنشئ نقطة دخول باسم `web` تستمع على المنفذ `80` داخل Traefik. | يمكنك تغيير الاسم `web`، بشرط تطابقه في `entrypoints=web` داخل التطبيقات. |
| `ports: "80:80"` | يربط منفذ 80 على السيرفر بـ Traefik. لاحظ أننا **لا نفتح `ports:` لتطبيقاتنا الخلفية**. | في الإنتاج نحذف `"8080:8080"` ونفتح `"443:443"`. |
| `/var/run/docker.sock:...sock:ro` | قناة قراءة لأحداث Docker. | ثابت في التجارب — ونستبدله بـ `docker-socket-proxy` في الدرس 5. |

#### تشريح `labels:` (توضع داخل حاوية تطبيقك أنت)
| السطر | ماذا يفعل؟ | ماذا تعدّل فيه ليناسب تطبيقك؟ |
| :--- | :--- | :--- |
| `traefik.enable=true` | إذن صريح لـ Traefik بنشر هذه الحاوية. | **ثابت** في كل تطبيق ويب (ولا تضعه في قواعد البيانات). |
| `traefik.http.routers.whoami.rule=Host(\`whoami.localhost\`)` | ينشئ Router باسم `whoami` يطابق الدومين المحدد (انتبه للـ Backtick `` ` ``). | غيّر `whoami` لاسم تطبيقك، وغيّر الدومين داخل `Host(...)` لدومينك. |
| `traefik.http.routers.whoami.entrypoints=web` | يربط الراوتر بمنفذ `web` (:80). | طابق اسم الراوتر، وعند تفعيل HTTPS غيّر `web` إلى `websecure`. |
| `traefik.http.services.whoami.loadbalancer.server.port=80` | يخبر Traefik بالمنفذ الداخلي الذي يعمل عليه التطبيق داخل الحاوية. | **أهم تعديل!** غيّر `80` لمنفذ تطبيقك الفعلي (مثل `5678` لـ n8n، `3000` لـ Node/Grafana، `8000` لـ FastAPI). |

> [!tip] مثال واقعي: تحويل نفس الـ 4 سطور لتشغيل `n8n` (منفذ داخلي `5678`)
> ```yaml
>   n8n:
>     image: docker.n8n.io/n8nio/n8n
>     labels:
>       - "traefik.enable=true"
>       - "traefik.http.routers.n8n.rule=Host(`n8n.localhost`)"
>       - "traefik.http.routers.n8n.entrypoints=web"
>       - "traefik.http.services.n8n.loadbalancer.server.port=5678"
> ```

#### خطوات التحقق للاب الأول
- [ ] شغّل الستاك: `docker compose up -d`
- [ ] اختبر التوجيه: `curl -H "Host: whoami.localhost" http://localhost`
- [ ] افتح الـ Dashboard: `http://localhost:8080/dashboard/`

---

## الدرس 0002: HTTPS التلقائي (Let's Encrypt) وتأمين الـ Dashboard

### 1. مقارنة تحديات ACME: HTTP-01 مقابل DNS-01

| وجه المقارنة | HTTP-01 Challenge | DNS-01 Challenge |
| :--- | :--- | :--- |
| **فتح منفذ 80** | مطلوب ومفتوح للإنترنت | غير مطلوب (عبر سجل `TXT` في DNS) |
| **شهادات Wildcard (`*.domain.com`)** | غير مدعوم | مدعوم بالكامل |
| **الشبكات الداخلية / Homelab** | لا يعمل بدون IP عام | يعمل ممتاز بدون فتح منافذ |
| **أفضل استخدام** | سيرفرات VPS عامة سريعة الإعداد | الإنتاج مع Cloudflare/Route53 أو شهادات شاملة |

> [!warning] فخاخ الإنتاج الحقيقية (Gotchas)
> 1. **صلاحيات `acme.json`:** يجب أن تكون `600` (`chmod 600 letsencrypt/acme.json`) وإلا سيرفض Traefik حفظ الشهادات.
> 2. **خادم التجربة (Staging CA):** أضف الفلاج `--certificatesresolvers.le.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory` أثناء التجربة الأولى لتجنب حظر Rate Limit (5 محاولات فاشلة/ساعة).
> 3. **مضاعفة علامة `$` في `BasicAuth`:** يفسّر Docker Compose علامة `$` الواحدة كمتغير بيئة؛ لذا حوّل كل `$` في هاش `bcrypt` إلى `$$`.

### 2. توليد هاش BasicAuth (يعمل على Windows و Linux)

```bash
docker run --rm httpd:2.4-alpine htpasswd -nbB admin 'MyStr0ngPass!'
```

### 3. اللاب العملي الثاني: HTTPS + تأمين الـ Dashboard (`api@internal`) + تطبيق ويب

> [!example]- كود اللاب العملي الثاني (`docker-compose.yml` مع HTTPS وتأمين Dashboard)
> ```yaml
> services:
>   traefik:
>     image: traefik:v3.2
>     container_name: traefik
>     restart: unless-stopped
>     command:
>       - "--api.dashboard=true"
>       - "--providers.docker=true"
>       - "--providers.docker.exposedbydefault=false"
>       # EntryPoints + Auto Redirect 80 -> 443
>       - "--entrypoints.web.address=:80"
>       - "--entrypoints.web.http.redirections.entrypoint.to=websecure"
>       - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
>       - "--entrypoints.websecure.address=:443"
>       # Let's Encrypt (ACME HTTP-01)
>       - "--certificatesresolvers.le.acme.httpchallenge=true"
>       - "--certificatesresolvers.le.acme.httpchallenge.entrypoint=web"
>       - "--certificatesresolvers.le.acme.email=admin@example.com"
>       - "--certificatesresolvers.le.acme.storage=/letsencrypt/acme.json"
>       # للتجربة الأولى فقط (أزل علامة # لتجنب Rate Limit):
>       # - "--certificatesresolvers.le.acme.caserver=https://acme-staging-v02.api.letsencrypt.org/directory"
>     ports:
>       - "80:80"
>       - "443:443"
>     volumes:
>       - /var/run/docker.sock:/var/run/docker.sock:ro
>       - ./letsencrypt:/letsencrypt
>     labels:
>       - "traefik.enable=true"
>       - "traefik.http.routers.dashboard.rule=Host(`traefik.example.com`)"
>       - "traefik.http.routers.dashboard.entrypoints=websecure"
>       - "traefik.http.routers.dashboard.tls.certresolver=le"
>       - "traefik.http.routers.dashboard.service=api@internal"
>       - "traefik.http.routers.dashboard.middlewares=dash-auth"
>       - "traefik.http.middlewares.dash-auth.basicauth.users=admin:$$2y$$05$$REPLACE_WITH_ESCAPED_HASH"
>     networks:
>       - proxy
> 
>   whoami:
>     image: traefik/whoami
>     container_name: whoami
>     labels:
>       - "traefik.enable=true"
>       - "traefik.http.routers.whoami.rule=Host(`app.example.com`)"
>       - "traefik.http.routers.whoami.entrypoints=websecure"
>       - "traefik.http.routers.whoami.tls.certresolver=le"
>     networks:
>       - proxy
> 
> networks:
>   proxy:
>     name: proxy
> ```

#### تشريح السطور الجديدة في `command:` و `labels:`
| السطر ومكانه | وظيفته بالضبط | ماذا تعدّل فيه لبيئتك؟ |
| :--- | :--- | :--- |
| `--api.dashboard=true` (`command`) | يفعّل الـ Dashboard داخلياً فقط بدون فتح 8080. | ثابت (لا تجمعه مع `--api.insecure=true`). |
| `--entrypoints.web.http.redirections...` (`command`) | تحويل إجباري شامل `301` من HTTP (:80) إلى HTTPS (:443) لجميع التطبيقات (مع استثناء تحدي Let's Encrypt تلقائياً). | تكتبه مرة واحدة في Traefik فقط. |
| `--entrypoints.websecure.address=:443` (`command`) | نقطة دخول HTTPS على منفذ `443`. | ثابت على VPS مع فتح `"443:443"`. |
| `--certificatesresolvers.le.acme.httpchallenge=true` (`command`) | تفعيل تحدي HTTP-01 عبر المحرك المسمّى `le`. | ثابت لـ HTTP-01. |
| `--certificatesresolvers.le.acme.email=...` (`command`) | إيميل التنبيهات لـ Let's Encrypt. | **عدّل الإيميل لإيميلك الحقيقي.** |
| `--certificatesresolvers.le.acme.storage=...` (`command`) | مسار حفظ الشهادات داخل الحاوية. | اربط `./letsencrypt:/letsencrypt` بـ `chmod 600`. |
| `service=api@internal` (`labels` على Traefik) | يربط الراوتر بخدمة لوحة تحكم Traefik المدمجة. | **ثابت للـ Dashboard فقط** (لا يُستخدم لتطبيقاتك!). |
| `tls.certresolver=le` (`labels`) | يأمر Traefik بإصدار شهادة SSL تلقائياً لهذا الدومين عبر المحرك `le`. | طابق الاسم `le` مع ما عرّفته في `command:`. |

---

## الدرس 0003: الـ Middlewares المتقدمة وعزل شبكات Docker

### 1. أشهر الـ Middlewares في الإنتاج

| Middleware | صيغة الـ Label في Docker Compose | الوظيفة |
| :--- | :--- | :--- |
| **StripPrefix** | `traefik.http.middlewares.m1.stripprefix.prefixes=/api` | حذف بادئة المسار قبل وصول الطلب للـ Backend API |
| **RateLimit** | `traefik.http.middlewares.m2.ratelimit.average=5` | حماية الخدمات من الضغط الزائد و Brute-Force (`429`) |
| **Headers** | `traefik.http.middlewares.m3.headers.frameDeny=true` | حقن Security Headers (`HSTS`, `nosniff`, `X-Frame-Options`) |
| **IPAllowList** | `traefik.http.middlewares.m4.ipallowlist.sourcerange=10.0.0.0/8` | تقييد الوصول للوحات الإدارة على IPs محددة (`403`) |
| **Compress** | `traefik.http.middlewares.m5.compress=true` | ضغط الاستجابات بـ Gzip / Brotli |

> [!danger] حل أشهر مشكلة `504 Gateway Timeout` العشوائية
> عندما تتصل حاوية التطبيق بشبكتين في Docker (مثلاً `proxy` و `backend_internal`) بدون تحديد الشبكة لـ Traefik، يختار Traefik عنوان IP عشوائياً؛ فإذا اختار IP الشبكة الداخلية المعزولة يفشل الاتصال بـ `504`.
> **الحل الجذري:** ضبط `--providers.docker.network=proxy` عالمياً في `command:` وتأكيدها بـ `traefik.docker.network=proxy` في `labels:` الحاوية.

### 2. اللاب العملي الثالث: عزل قاعدة البيانات + سلسلة Middlewares

```bash
docker network create proxy
```

> [!example]- كود اللاب العملي الثالث (`docker-compose.yml` لعزل الشبكات والـ Middlewares)
> ```yaml
> services:
>   traefik:
>     image: traefik:v3.2
>     container_name: traefik
>     command:
>       - "--providers.docker=true"
>       - "--providers.docker.exposedbydefault=false"
>       - "--providers.docker.network=proxy"        # الشبكة الافتراضية للتوجيه
>       - "--entrypoints.web.address=:80"
>     ports: ["80:80"]
>     volumes:
>       - /var/run/docker.sock:/var/run/docker.sock:ro
>     networks: [proxy]
> 
>   api-app:
>     image: traefik/whoami
>     container_name: api-app
>     networks: [proxy, backend_internal]
>     labels:
>       - "traefik.enable=true"
>       - "traefik.docker.network=proxy"            # يمنع 504 عند وجود شبكتين
>       - "traefik.http.routers.api.rule=Host(`app.localhost`) && PathPrefix(`/v1`)"
>       - "traefik.http.routers.api.entrypoints=web"
>       - "traefik.http.routers.api.middlewares=strip-v1,sec-headers,api-limit"
>       - "traefik.http.middlewares.strip-v1.stripprefix.prefixes=/v1"
>       - "traefik.http.middlewares.api-limit.ratelimit.average=20"
>       - "traefik.http.middlewares.api-limit.ratelimit.burst=40"
>       - "traefik.http.middlewares.sec-headers.headers.frameDeny=true"
>       - "traefik.http.middlewares.sec-headers.headers.contentTypeNosniff=true"
>       - "traefik.http.middlewares.sec-headers.headers.stsSeconds=31536000"
> 
>   postgres:
>     image: postgres:16-alpine
>     container_name: postgres
>     environment:
>       POSTGRES_PASSWORD: secret
>     networks: [backend_internal]                  # لا يراها Traefik ولا تحمل أي labels
> 
> networks:
>   proxy:
>     external: true
>   backend_internal:
>     internal: true                                # معزولة تماماً عن الإنترنت وعن Traefik
> ```

#### تشريح أهم السطور في `labels:`
| السطر | الوظيفة | ماذا تعدّل فيه لتطبيقك؟ |
| :--- | :--- | :--- |
| `rule=Host(...) && PathPrefix(\`/v1\`)` | يطابق الدومين **و**بداية المسار (لتقسيم دومين واحد بين Frontend و API). | احذف `&& PathPrefix(...)` لو الدومين كله لتطبيق واحد. |
| `middlewares=strip-v1,sec-headers,api-limit` | يربط الوسائط بالراوتر وتُنفَّذ بالترتيب من اليسار لليمين. | اكتب فقط أسماء الوسائط التي عرّفتها لهذا التطبيق. |
| `stripprefix.prefixes=/v1` | يحذف `/v1` قبل وصول الطلب للتطبيق (`/v1/users` ← `/users`). | **انتبه:** احذفه لو تطبيقك مبرمج أصلاً على `/v1/users` وإلا سيظهر `404`. |
| `ratelimit.average=20` / `burst=40` | متوسط 20 طلب/ثانية وذروة 40 طلب ثم `429`. | صغّرها لصفحات الدخول (`5/10`) وارفعها للـ APIs (`100/200`). |
| `headers.frameDeny` / `contentTypeNosniff` / `stsSeconds` | حماية ضد Clickjacking و MIME Sniffing وتفعيل HSTS لسنة. | اجعل `frameDeny=false` لو موقعك يُضمَّن داخل iframe؛ ولا تفعّل `stsSeconds` إلا على HTTPS حقيقي. |

---

## الدرس 0004: الـ File Provider وتوزيع الأحمال والـ Observability

### 1. متى نستخدم الـ File Provider؟
- توجيه الترافيك إلى خدمات **خارج Docker** (Proxmox، NAS، VMs، أو تطبيقات على الـ Host عبر `host.docker.internal`).
- إدارة إعدادات TLS العامة (`tls.options`) التي لا تدعمها Docker Labels.
- إعداد **Weighted Services (Canary Deployments)** مع **Active Health Checks** في ملف مركزي يدعم **Hot Reload** (`--providers.file.watch=true`).
- تعريف Middlewares مشتركة مرة واحدة واستدعائها من أي حاوية Docker باللاحقة `@file` (مثل `sec-headers@file`).

### 2. إضافات `command:` و `ports:` و `volumes:` في حاوية `traefik`

> [!example]- إضافات `command:` و `ports:` و `volumes:` لتفعيل File Provider و Prometheus
> ```yaml
>     command:
>       - "--providers.file.directory=/etc/traefik/dynamic"
>       - "--providers.file.watch=true"
>       - "--accesslog=true"
>       - "--accesslog.format=json"
>       - "--entrypoints.metrics.address=:8082"
>       - "--metrics.prometheus=true"
>       - "--metrics.prometheus.entrypoint=metrics"
>       - "--metrics.prometheus.addrouterslabels=true"
>       - "--metrics.prometheus.addserviceslabels=true"
>     ports:
>       - "127.0.0.1:8082:8082"                     # محلي فقط حتى لا تنكشف المقاييس للإنترنت
>     volumes:
>       - ./dynamic:/etc/traefik/dynamic:ro
> ```

### 3. ملف `dynamic/canary.yml` (Weighted 80/20 + Health Check + خدمة خارج Docker)

> [!example]- file code `dynamic/canary.yml`
> ```yaml
> http:
>   routers:
>     canary-router:
>       rule: "Host(`canary.localhost`)"
>       entryPoints: ["web"]
>       service: "app-weighted"
> 
>     external-app:
>       rule: "Host(`legacy.localhost`)"
>       entryPoints: ["web"]
>       service: "legacy-host-svc"
> 
>   services:
>     app-weighted:
>       weighted:
>         services:
>           - name: app-v1
>             weight: 80
>           - name: app-v2
>             weight: 20
> 
>     app-v1:
>       loadBalancer:
>         healthCheck:
>           path: /health                           # عدّله لمسار الفحص الفعلي في تطبيقك (وإلا سيحجبه Traefik!)
>           interval: 5s
>           timeout: 2s
>         servers:
>           - url: "http://whoami-v1:80"
> 
>     app-v2:
>       loadBalancer:
>         healthCheck:
>           path: /health
>           interval: 5s
>           timeout: 2s
>         servers:
>           - url: "http://whoami-v2:80"
> 
>     legacy-host-svc:
>       loadBalancer:
>         servers:
>           - url: "http://host.docker.internal:8080" # أو IP سيرفر خارج Docker مثل http://192.168.1.50:8006
> ```

> [!info] قاعدة التشخيص الذهبية في JSON Access Logs
> قارن دائماً بين `DownstreamStatus` (ما استلمه العميل) و `OriginStatus` (ما أرجعه الـ Backend):
> - إذا كان `DownstreamStatus: 403/401/429` و **`OriginStatus: 0`** ──▶ **Traefik Middleware** هو من حظر الطلب ولم يصل للـ Backend أصلاً.
> - إذا كان كلاهما `500` ──▶ الخطأ من كود التطبيق الخلفي.

---

## الدرس 0005: تأمين الإنتاج (Production Hardening) وجسر Kubernetes

### 1. عزل `docker.sock` وتأمين حاوية Traefik

> [!danger] لماذا لا يكفي `/var/run/docker.sock:ro` في الإنتاج؟
> علامة `:ro` تمنع تعديل ملف الـ Socket على مستوى نظام الملفات فقط، لكنها **لا تمنع إرسال طلبات `HTTP POST`** عبر الـ Unix Socket إلى Docker Daemon! أي ثغرة RCE داخل Traefik تعني قدرة المهاجم على إنشاء حاوية `privileged` وأخذ صلاحيات **Root** على السيرفر.
> **الحل القياسي:** استخدام `tecnativa/docker-socket-proxy` على شبكة معزولة (`internal: true`) مع `POST: 0` و `EXEC: 0`.

### 2. معمارية الإنتاج المؤمّنة (`docker-compose.prod.yml` + `dynamic/tls-security.yml`)

> [!example]- code `docker-compose.prod.yml` (مع `socket-proxy` وتشديد الحاوية)
> ```yaml
> networks:
>   proxy-net:
>     name: proxy-net
>   socket-net:
>     internal: true
> 
> services:
>   socket-proxy:
>     image: tecnativa/docker-socket-proxy:latest
>     container_name: socket-proxy
>     restart: unless-stopped
>     environment:
>       CONTAINERS: 1    # قراءة الحاويات فقط (GET)
>       NETWORKS: 1
>       POST: 0          # منع إنشاء أو تعديل أي حاوية
>       EXEC: 0          # منع تنفيذ أوامر داخل الحاويات
>       VOLUMES: 0
>       IMAGES: 0
>     volumes:
>       - /var/run/docker.sock:/var/run/docker.sock:ro
>     networks: [socket-net]
>     read_only: true
>     tmpfs:
>       - /run
> 
>   traefik:
>     image: traefik:v3.2
>     container_name: traefik
>     restart: unless-stopped
>     depends_on:
>       - socket-proxy
>     read_only: true
>     tmpfs:
>       - /tmp
>     security_opt:
>       - no-new-privileges:true
>     cap_drop: [ALL]
>     cap_add: [NET_BIND_SERVICE]
>     command:
>       - "--providers.docker=true"
>       - "--providers.docker.endpoint=tcp://socket-proxy:2375"
>       - "--providers.docker.exposedbydefault=false"
>       - "--providers.docker.network=proxy-net"
>       - "--providers.file.directory=/etc/traefik/dynamic"
>       - "--providers.file.watch=true"
>       - "--entrypoints.web.address=:80"
>       - "--entrypoints.websecure.address=:443"
>     ports: ["80:80", "443:443"]
>     volumes:
>       - ./dynamic:/etc/traefik/dynamic:ro
>       - ./letsencrypt:/letsencrypt
>     networks: [proxy-net, socket-net]
> ```

> [!example]- filefile code `dynamic/tls-security.yml` (تشديد TLS التلقائي + Security Headers)
> ```yaml
> # كلمة default تطبّق التشديد تلقائياً على كل مواقع HTTPS
> tls:
>   options:
>     default:
>       minVersion: VersionTLS12
>       sniStrict: true
>       cipherSuites:
>         - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
>         - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
>         - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
>         - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
>         - TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256
>         - TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256
> 
> http:
>   middlewares:
>     sec-headers:
>       headers:
>         stsSeconds: 31536000
>         stsIncludeSubdomains: true
>         stsPreload: true
>         contentTypeNosniff: true
>         browserXssFilter: true
>         frameDeny: true
> ```

### 3. قالب الـ 30 ثانية: إضافة أي تطبيق جديد على الـ VPS الإنتاجي
في مجلد مشروعك الجديد، لا تلمس Traefik؛ فقط استبدل **اسم التطبيق** و**الدومين** و**المنفذ الداخلي**:

> [!example]- قالب إضافة تطبيق جديد في Docker Compose
> ```yaml
> networks:
>   proxy-net:
>     external: true
> 
> services:
>   my-new-app:
>     image: your-app-image:latest
>     networks: [proxy-net]
>     labels:
>       - "traefik.enable=true"
>       - "traefik.docker.network=proxy-net"
>       - "traefik.http.routers.my-new-app.rule=Host(`app.yourdomain.com`)"
>       - "traefik.http.routers.my-new-app.entrypoints=websecure"
>       - "traefik.http.routers.my-new-app.tls.certresolver=le"
>       - "traefik.http.routers.my-new-app.middlewares=sec-headers@file"
>       - "traefik.http.services.my-new-app.loadbalancer.server.port=8000"
> ```

### 4. جسر الانتقال إلى Kubernetes (Mapping Table)

| المفهوم في Docker Compose (Traefik v3) | المقابل في Kubernetes |
| :--- | :--- |
| `EntryPoints` (`:80` / `:443`) | `Gateway Listeners` / `entryPoints` |
| `Routers` (`Host` / `PathPrefix`) | `HTTPRoute` (Gateway API) / `IngressRoute` (CRD) |
| `Middlewares` (Headers / Auth / Strip) | `HTTPRoute Filters` / `Middleware` CRD (`ExtensionRef`) |
| `weighted.services` (Canary 80/20) | `HTTPRoute` `backendRefs[].weight` / `TraefikService` CRD |
| `certificatesResolvers` (`acme.json`) | `cert-manager` (`ClusterIssuer` + K8s TLS `Secret`) |
| `Active Health Check` (`/health`) | Kubernetes `readinessProbe` |
| `internal: true` Network | Kubernetes `NetworkPolicy` + `ReferenceGrant` |

---

## الورقة المرجعية الشاملة (Docker Compose Cheat Sheet)

| المشكلة / المهمة | الحل السريع / التشخيص |
| :--- | :--- |
| **خطأ `404 Not Found`** | لا يوجد Router مطابق (تأكد من `traefik.enable=true` والـ `Host` والـ `EntryPoint`). |
| **خطأ `502 Bad Gateway`** | الحاوية الخلفية متوقفة أو المنفذ في `loadbalancer.server.port` خاطئ. |
| **خطأ `504 Gateway Timeout`** | الحاوية على شبكتين؛ أضف `traefik.docker.network=proxy-net`. |
| **فشل حفظ شهادات SSL** | نفّذ `chmod 600 letsencrypt/acme.json` وتأكد من فتح بورت 80. |
| **فشل BasicAuth** | تأكد من مضاعفة كل `$` إلى `$$` داخل `docker-compose.yml`. |
| **التحقق من Hardening** | `docker inspect traefik --format "ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{.HostConfig.CapDrop}}"` |

---

## بنك أسئلة الإنترفيو (Docker Compose — SysAdmin / DevOps)

> [!faq]- 1.لماذا لا يكفي وضع `:ro` عند ربط `/var/run/docker.sock` مع Traefik؟
> لأن `:ro` تمنع تعديل ملف الـ Socket على مستوى نظام الملفات فقط، ولا تمنع إرسال طلبات `HTTP POST` عبر الـ Unix Socket إلى Docker Daemon؛ مما يسمح بإنشاء حاوية `privileged` والسيطرة الكاملة (Root) على السيرفر. الحل هو `docker-socket-proxy` مع `POST=0`.

> [!faq]- 2.لماذا لا نعتمد على `acme.json` الخاص بـ Traefik في بيئة Kubernetes (High Availability)؟
> لأن `acme.json` ملف محلي لا يدعم File Locking بين عدة Replicas في النسخة المجانية، مما يسبب تضارب التجديد وتجاوز حدود Let's Encrypt Rate Limits. في Kubernetes نستخدم `cert-manager` لحفظ الشهادات في TLS Secrets مشتركة.

> [!faq]- 3.كيف تفرق من السجلات هل خطأ `403` أو `429` أو `500` جاء من Traefik أم من التطبيق الخلفي؟
> بمقارنة `DownstreamStatus` مع `OriginStatus` في JSON Access Logs. إذا كان `OriginStatus: 0` فهذا يثبت أن Traefik Middleware هو من حظر الطلب ولم يصل للـ Backend أصلاً.

> [!faq]- 4.ماذا تفعل خاصية `sniStrict: true` ولماذا نفعّلها؟
> تمنع Traefik من تقديم شهادة Self-Signed افتراضية عند وصول طلب TLS بدون اسم دومين مطابق (SNI) أو على IP السيرفر مباشرة، مما يغلق اتصال الماسحات العشوائية (Scanners) فوراً.

> [!faq]- 5.متى تفضل Traefik على Nginx، ومتى يكون Nginx خياراً أفضل؟
> **Traefik** يتفوق في البيئات الديناميكية (Docker/K8s) بفضل الاكتشاف التلقائي، Let's Encrypt المدمج، والـ Hot Reload. أما **Nginx** فيتفوق في تقديم الملفات الثابتة بأقصى أداء، والـ Proxy Caching المعقد، والمنطق المخصص عبر Lua/OpenResty.

> [!faq]- 6.ما الفرق بين Kubernetes `Ingress` و `IngressRoute` و `Gateway API`؟
> `Ingress` محدود ويعتمد على Annotations غير موحدة. `IngressRoute` هو CRD قوي لكنه خاص بـ Traefik فقط. أما **Gateway API** (`Gateway` + `HTTPRoute`) فهو المعيار الرسمي الحديث والموحد (Vendor-neutral) الذي يدعم Canary و Filters وفصل الأدوار أصلياً.

---

# القسم الثاني: Traefik v3 على Kubernetes (Gateway API & cert-manager)

## الدرس K8s-0001: معمارية Gateway API وتثبيت Traefik v3 عبر Helm

### 1. أين أضع كل ملف YAML في Kubernetes؟ (الجسر الذهني)

> [!info] القاعدة الذهبية: فصل المسؤوليات (Role-Oriented Design)
> 1. **ملف `traefik-values.yaml` (إعداد Helm):** يعادل `command:` في Docker Compose. يُطبَّق مرة واحدة في Namespace `traefik` لتشغيل Traefik والـ `Gateway` المركزي.
> 2. **ملف تطبيقك (`Deployment` + `Service` + `HTTPRoute`):** يعادل حاوية تطبيقك و `labels:` في Docker Compose. تضعه في الـ Namespace الخاص بتطبيقك وتطبّقه بـ `kubectl apply` بدون لمس Traefik!

| المفهوم في Docker Compose | Legacy Ingress | Gateway API (الأحدث) | المسؤول (Role) |
| :--- | :--- | :--- | :--- |
| `entryPoints` (80 / 443) | إعدادات Ingress Controller | `Gateway` (Listeners) | مشغل الكلاستر (SysAdmin / Platform) |
| `providers.docker` | `IngressClass` | `GatewayClass` (`traefik.io/gateway-controller`) | مزود البنية التحتية (Infra) |
| `routers` (Host / Path) | `Ingress` rules | `HTTPRoute` (`parentRefs`, `rules`) | مطور التطبيق (Developer) |
| Container + Port | `Service` backend | `backendRefs` (K8s `Service`) | مطور التطبيق (Developer) |

### 2. التثبيت عبر Helm (تفعيل Gateway API)

```bash
# 1. تثبيت Gateway API CRDs القياسية (v1.2.1)
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml

# 2. تثبيت Traefik v3 عبر Helm
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm upgrade --install traefik traefik/traefik \
  --namespace traefik --create-namespace \
  -f traefik-values.yaml
```

> [!tip] ملاحظة لمستخدمي k3s على VPS
> يأتي `k3s` بنسخة Traefik مدمجة؛ لتثبيته بنظافة عبر Helm، عطّل النسخة المدمجة عند التثبيت:
> `curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="--disable=traefik" sh -`

> [!example]- file code `traefik-values.yaml`
> ```yaml
> providers:
>   kubernetesGateway:
>     enabled: true
>   kubernetesIngress:
>     enabled: false
> 
> gateway:
>   enabled: true
>   name: traefik-gateway
>   listeners:
>     web:
>       port: 8000
>       protocol: HTTP
>       namespacePolicy:
>         from: All # يسمح بربط HTTPRoutes من أي Namespace
> ```

#### تشريح `traefik-values.yaml`
| السطر / البلوك | ماذا يفعل؟ | هل أعدّله لبيئتي؟ |
| :--- | :--- | :--- |
| `kubernetesGateway.enabled: true` | يفعّل قراءة موارد Gateway API داخل Traefik v3. | **ثابت دائماً** في هذا المسار. |
| `kubernetesIngress.enabled: false` | يعطّل Ingress القديم لمنع التعارض وتوفير الذاكرة. | اتركه `true` مؤقتاً فقط أثناء الهجرة (الدرس 5). |
| `gateway.name: traefik-gateway` | اسم مورد الـ `Gateway` الذي سنشير إليه في `parentRefs`. | يمكنك تغييره بشرط تطابقه في كل `HTTPRoute`. |
| `listeners.web.port: 8000` | المنفذ الداخلي داخل Traefik Pod (لأنه يعمل Non-Root)، بينما K8s Service تستقبل خارجياً على `80`. | **اتركه `8000` كما هو.** |
| `namespacePolicy.from: All` | يسمح لأي `HTTPRoute` في أي Namespace بالارتباط بالبوابة (الافتراضي `Same` يرفض المسارات الخارجية!). | في الإنتاج الكبير قيّده بـ `Selector`. |

### 3. ملف تطبيقك (`whoami-app.yaml`) وتشريحه

> [!example]- file code `whoami-app.yaml` (`Deployment` + `Service` + `HTTPRoute`)
> ```yaml
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: whoami
>   namespace: default
> spec:
>   replicas: 2
>   selector:
>     matchLabels: { app: whoami }
>   template:
>     metadata:
>       labels: { app: whoami }
>     spec:
>       containers:
>         - name: whoami
>           image: traefik/whoami:v1.10
>           ports: [{ containerPort: 80 }]
> ---
> apiVersion: v1
> kind: Service
> metadata:
>   name: whoami
>   namespace: default
> spec:
>   selector: { app: whoami }
>   ports: [{ port: 80, targetPort: 80 }]
> ---
> apiVersion: gateway.networking.k8s.io/v1
> kind: HTTPRoute
> metadata:
>   name: whoami-route
>   namespace: default
> spec:
>   parentRefs:
>     - name: traefik-gateway
>       namespace: traefik
>   hostnames: ["whoami.k8s.local"]
>   rules:
>     - matches:
>         - path: { type: PathPrefix, value: / }
>       backendRefs:
>         - name: whoami
>           port: 80
> ```

| الحقل | ماذا يفعل؟ | ماذا تعدّل فيه لتطبيقك؟ |
| :--- | :--- | :--- |
| `containerPort` و `targetPort` | المنفذ الفعلي لتطبيقك داخل الـ Container. | غيّره لمنفذ تطبيقك الحقيقي (مثلاً `5678` لـ n8n أو `8000` لـ FastAPI). |
| `Service.spec.ports[].port` | المنفذ الداخلي للـ Service داخل الكلاستر. | اجعله `80` دائماً لتوحيد كل الـ HTTPRoutes. |
| `HTTPRoute.spec.parentRefs` | يربط المسار بالـ `Gateway` في Namespace `traefik`. | ثابت — لا تنسَ `namespace: traefik` إذا كان تطبيقك في Namespace مختلف. |
| `HTTPRoute.spec.hostnames` | الدومين الذي يطابقه المسار. | **غيّره لدومين تطبيقك.** |
| `HTTPRoute.spec.rules[].backendRefs` | يشير إلى **اسم الـ Service ومنفذ `port` الخاص بها** (وليس `targetPort`!). | طابقه مع اسم ومنفذ الـ `Service` الخاصة بتطبيقك. |

---

## الدرس K8s-0002: أتمتة شهادات HTTPS عبر cert-manager مع Gateway API

### 1. لماذا `cert-manager` بدلاً من `acme.json`؟
- ملف `acme.json` في النسخة المجانية من Traefik محلي ولا يدعم File Locking بين عدة Replicas، مما يؤدي لتضارب التجديد وتجاوز حدود Let's Encrypt.
- في Kubernetes، يعمل `cert-manager` كـ Controller مركزي يدير دورة الشهادة ويحفظها في Kubernetes TLS `Secret` مشترك تقرأه كل Traefik Pods.

### 2. تثبيت `cert-manager` مع تفعيل `enableGatewayAPI`

ملف `cert-manager-values.yaml` (الطريقة الأنظف لـ GitOps):
```yaml
crds:
  enabled: true
config:
  apiVersion: controller.config.cert-manager.io/v1alpha1
  kind: ControllerConfiguration
  enableGatewayAPI: true
```

```bash
helm repo add jetstack https://charts.jetstack.io && helm repo update
helm upgrade --install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  -f cert-manager-values.yaml
```

> [!warning] الغلطة رقم 1 + قاعدة Rate Limits
> - نسيان `enableGatewayAPI: true` يجعل `cert-manager` يتجاهل موارد `Gateway` تماماً دون إنشاء أي `Certificate`!
> - اختبر دائماً بـ `letsencrypt-staging` أولاً حتى ترى `Ready: True` في `kubectl get certificate`، ثم بدّل الـ Annotation إلى `letsencrypt-prod`.

### 3. `ClusterIssuer` + `Gateway` (HTTPS) + تحويل `301` (`RequestRedirect`)

> [!example]- كود `ClusterIssuer` + `Gateway` (HTTPS) + `HTTPRoute` لتحويل `301`
> ```yaml
> apiVersion: cert-manager.io/v1
> kind: ClusterIssuer
> metadata:
>   name: letsencrypt-staging
> spec:
>   acme:
>     email: admin@example.com
>     server: https://acme-staging-v02.api.letsencrypt.org/directory
>     privateKeySecretRef:
>       name: le-staging-key
>     solvers:
>       - http01:
>           gatewayHTTPRoute:
>             parentRefs:
>               - name: traefik-gateway
>                 namespace: traefik
>                 kind: Gateway
> ---
> apiVersion: gateway.networking.k8s.io/v1
> kind: Gateway
> metadata:
>   name: traefik-gateway
>   namespace: traefik
>   annotations:
>     cert-manager.io/cluster-issuer: letsencrypt-staging
> spec:
>   gatewayClassName: traefik
>   listeners:
>     - name: web
>       port: 8000
>       protocol: HTTP
>       allowedRoutes: { namespaces: { from: All } }
>     - name: websecure
>       port: 8443
>       protocol: HTTPS
>       hostname: "app.example.com"
>       tls:
>         mode: Terminate
>         certificateRefs:
>           - name: app-tls-secret
>       allowedRoutes: { namespaces: { from: All } }
> ---
> apiVersion: gateway.networking.k8s.io/v1
> kind: HTTPRoute
> metadata:
>   name: http-to-https-redirect
>   namespace: traefik
> spec:
>   parentRefs:
>     - name: traefik-gateway
>       namespace: traefik
>       sectionName: web
>   rules:
>     - filters:
>         - type: RequestRedirect
>           requestRedirect:
>             scheme: https
>             statusCode: 301
> ```

> [!info] لماذا لا يكسر تحويل `301` تحدي HTTP-01؟
> ينشئ `cert-manager` مساراً مؤقتاً محدداً لـ `/.well-known/acme-challenge/<token>`، وبفضل أولوية المسار الأكثر تحديداً (**Path Specificity**) في Gateway API، تُوجّه طلبات Let's Encrypt للـ Solver Pod بينما تُحوّل باقي الطلبات لـ HTTPS.

#### تشريح أهم الحقول التي تعدّلها
- `ClusterIssuer`: متاح لكل الكلاستر؛ عدّل `email`، وعند الانتقال للإنتاج استبدل رابط `server` بـ `https://acme-v02.api.letsencrypt.org/directory` وغيّر الاسم إلى `letsencrypt-prod`.
- `Gateway.metadata.annotations`: الشرارة التي تجعل `cert-manager` يصدر شهادة لكل Listener من نوع HTTPS.
- `certificateRefs[].name`: اسم الـ TLS `Secret` الذي سينشئه `cert-manager` تلقائياً (لا تنشئه يدوياً).
- `sectionName: web` في `http-to-https-redirect`: **حاسم جداً!** بدونه يقع المتصفح في **Infinite Redirect Loop** لأن التحويل سيُطبَّق على `websecure` أيضاً.
- في `HTTPRoute` الخاص بتطبيقك، أضف `sectionName: websecure` تحت `parentRefs` لربطه ببوابة HTTPS.

---

## الدرس K8s-0003: توزيع الأحمال (Canary)، الفلاتر، وعزل الموارد بـ ReferenceGrant

### 1. Canary Splitting + فلاتر Gateway API + Traefik `ExtensionRef`

> [!example]- code Canary Splitting + الفلاتر + `Middleware` (`ExtensionRef`)
> ```yaml
> apiVersion: traefik.io/v1alpha1
> kind: Middleware
> metadata:
>   name: api-ratelimit
>   namespace: frontend
> spec:
>   rateLimit:
>     average: 30
>     burst: 60
> ---
> apiVersion: gateway.networking.k8s.io/v1
> kind: HTTPRoute
> metadata:
>   name: app-canary
>   namespace: frontend
> spec:
>   parentRefs:
>     - name: traefik-gateway
>       namespace: traefik
>   hostnames: ["shop.example.com"]
>   rules:
>     # القاعدة 1: Header Match + Path لتجربة النسخة التجريبية v2 بنسبة 100%
>     - matches:
>         - path: { type: PathPrefix, value: /api }
>           headers: [{ name: X-Canary, value: "true" }]
>       backendRefs: [{ name: app-v2, port: 80 }]
>     # القاعدة 2: توزيع 90/10 + URLRewrite + RequestHeaderModifier + ExtensionRef
>     - matches:
>         - path: { type: PathPrefix, value: /api }
>       filters:
>         - type: URLRewrite
>           urlRewrite:
>             path: { type: ReplacePrefixMatch, replacePrefixMatch: / }
>         - type: RequestHeaderModifier
>           requestHeaderModifier:
>             add: [{ name: X-Env, value: prod }]
>         - type: ExtensionRef
>           extensionRef:
>             group: traefik.io
>             kind: Middleware
>             name: api-ratelimit
>       backendRefs:
>         - { name: app-v1, port: 80, weight: 90 }
>         - { name: app-v2, port: 80, weight: 10 }
> ```

- `URLRewrite` (`ReplacePrefixMatch: /`): بديل `StripPrefix`؛ احذفه لو تطبيقك يتوقع `/api` في مساراته.
- `RequestHeaderModifier`: يضيف أو يعدّل هيدرز الطلب (مثل `X-Env: prod`) بشكل معياري أصلي.
- `ExtensionRef`: يستدعي `Middleware` CRD من Traefik للميزات غير القياسية بعد (مثل RateLimit أو BasicAuth)، ويجب أن يكون الـ Middleware في نفس Namespace الـ `HTTPRoute`.

### 2. عزل الـ Namespaces ومورد `ReferenceGrant`
> [!danger] القاعدة الذهبية لـ `ReferenceGrant`
> يمنع Gateway API افتراضياً أي إشارة عابرة للـ Namespaces (يرجع `ResolvedRefs: False / RefNotPermitted` وكود `500`). يُنشأ `ReferenceGrant` **دائماً داخل الـ Target Namespace** (صاحب الخدمة أو الـ Secret المحمي) تطبيقاً لمبدأ Least Privilege، وحقل `group: ""` يعني Core API Group الخاصة بـ `Service` و `Secret`.

> [!example]- كود مورد `ReferenceGrant`
> ```yaml
> apiVersion: gateway.networking.k8s.io/v1beta1
> kind: ReferenceGrant
> metadata:
>   name: allow-frontend-to-payments
>   namespace: payments     # Target Namespace دائماً!
> spec:
>   from:
>     - group: gateway.networking.k8s.io
>       kind: HTTPRoute
>       namespace: frontend
>   to:
>     - group: ""
>       kind: Service
>       name: payments-api
> ```

---

## الدرس K8s-0004: تشغيل Traefik في الإنتاج (HA، التأمين، والـ Observability)

### 1. ركائز الإنتاج
- **التوافر العالي (HA):** `replicas: 2+` + `PodDisruptionBudget (minAvailable: 1)` + `podAntiAffinity`.
- **الإغلاق الآمن (Zero-Downtime):** `preStop: sleep 10` (لمنع Race Condition مع `kube-proxy` / `EndpointSlice`) + `graceTimeOut: 15s`.
- **الحفاظ على Real Client IP:** `externalTrafficPolicy: Local` لمنع SNAT الذي يعطل `IPAllowList`.
- **تأمين الـ Pod:** تشغيل Traefik على `8000`/`8443` داخل الحاوية لتفعيل `runAsNonRoot: true` و `readOnlyRootFilesystem: true` و `drop: [ALL]`.
- **تأمين الـ Dashboard:** إبقاء `api.insecure: false` والوصول عبر `kubectl port-forward -n traefik deploy/traefik 9000:9000`.

### 2. ملف `traefik-prod-values.yaml` الكامل وتشريح كل إعداد

> [!example]- file code `traefik-prod-values.yaml` الكامل للإنتاج
> ```yaml
> deployment:
>   replicas: 2
> 
> podDisruptionBudget:
>   enabled: true
>   minAvailable: 1
> 
> affinity:
>   podAntiAffinity:
>     preferredDuringSchedulingIgnoredDuringExecution:
>       - weight: 100
>         podAffinityTerm:
>           labelSelector:
>             matchLabels:
>               app.kubernetes.io/name: traefik
>           topologyKey: kubernetes.io/hostname
> 
> terminationGracePeriodSeconds: 60
> 
> lifecycle:
>   preStop:
>     exec:
>       command: ["/bin/sh", "-c", "sleep 10"]
> 
> additionalArguments:
>   - "--entryPoints.web.transport.lifeCycle.graceTimeOut=15s"
>   - "--entryPoints.websecure.transport.lifeCycle.graceTimeOut=15s"
> 
> service:
>   spec:
>     externalTrafficPolicy: Local
> 
> ports:
>   web: { port: 8000, exposedPort: 80 }
>   websecure: { port: 8443, exposedPort: 443 }
> 
> securityContext:
>   capabilities: { drop: [ALL] }
>   readOnlyRootFilesystem: true
>   allowPrivilegeEscalation: false
> 
> podSecurityContext:
>   runAsNonRoot: true
>   runAsUser: 65532
>   runAsGroup: 65532
> 
> providers:
>   kubernetesGateway:
>     enabled: true
> 
> logs:
>   access:
>     enabled: true
>     format: json
> 
> metrics:
>   prometheus:
>     addEntryPointsLabels: true
>     addServicesLabels: true
>     serviceMonitor:
>       enabled: true # فعّله فقط إذا كان kube-prometheus-stack مثبتاً
> 
> resources:
>   requests: { cpu: "100m", memory: "128Mi" }
>   limits: { cpu: "500m", memory: "256Mi" }
> ```

| الإعداد | وظيفته | كيف أضبطه بين VPS واحد (k3s) وكلاستر متعدد العقد؟ |
| :--- | :--- | :--- |
| `deployment.replicas` + `podAntiAffinity` | منع التوقف وتوزيع النسخ على عقد مختلفة. | `1` أو `2` على VPS واحد؛ و `2–3` على كلاستر HA. |
| `podDisruptionBudget` | يمنع إيقاف كل النسخ معاً أثناء `kubectl drain`. | فعّله فقط عندما تكون `replicas >= 2`. |
| `preStop: sleep 10` + `graceTimeOut: 15s` | يمنع أخطاء `502` اللحظية أثناء التحديث بإعطاء `kube-proxy` وقتاً لإزالة الـ Pod. | **ثابت دائماً في الإنتاج.** |
| `externalTrafficPolicy: Local` | يمنع SNAT فيحفظ Real Client IP لعمل `IPAllowList` و `RateLimit`. | ممتاز على VPS واحد؛ وعلى متعدد العقد انشره كـ `DaemonSet` أو مع `healthCheckNodePort`. |
| `securityContext` + `podSecurityContext` | أقصى عزل أمني للـ Pod (ولا يحتاج `NET_BIND_SERVICE` بفضل 8000/8443). | **ثابت دائماً.** |
| `resources` (`requests`/`limits`) | يمنع استنزاف موارد العقدة ويحمي من OOMKill. | عدّله حسب حجم الترافيك الفعلي. |

### 3. استعلامات PromQL (RED Metrics)

> [!example]- استعلامات PromQL (Rate, Error Ratio, Duration P95)
> ```promql
> # 1) Rate (الطلبات في الثانية لكل Service)
> sum by (service) (rate(traefik_service_requests_total[5m]))
> 
> # 2) Error Ratio (نسبة أخطاء 5xx المئوية)
> sum(rate(traefik_service_requests_total{code=~"5.."}[5m]))
>   / sum(rate(traefik_service_requests_total[5m])) * 100
> 
> # 3) Duration P95 (أبطأ 5% من الطلبات بالثانية)
> histogram_quantile(0.95, sum by (le, service) (rate(traefik_service_request_duration_seconds_bucket[5m])))
> ```

---

## الدرس K8s-0005: استكشاف الأعطال المتقدم، الهجرة إلى Gateway API، والورقة المرجعية

### 1. مسار التشخيص ذو الطبقات الخمس (من الخارج للداخل)
```text
Layer 1: Client/DNS ──▶ Layer 2: LoadBalancer (TrafficPolicy) ──▶ Layer 3: Gateway & TLS (cert-manager) ──▶ Layer 4: HTTPRoute (ReferenceGrant) ──▶ Layer 5: Service & Pod (EndpointSlice/preStop)
```

### 2. جدول الترجمة من Nginx Ingress القديم إلى Gateway API
| في Nginx Ingress القديم | المكافئ الحديث في Gateway API | أين يوضع؟ |
| :--- | :--- | :--- |
| `spec.ingressClassName: nginx` | `parentRefs: [{ name: traefik-gateway, namespace: traefik }]` | `HTTPRoute` |
| `nginx.ingress.../rewrite-target: /` | `filters[].type: URLRewrite` + `ReplacePrefixMatch` | `HTTPRoute` |
| `nginx.ingress.../ssl-redirect: "true"` | `HTTPRoute` بفلتر `RequestRedirect` على `sectionName: web` | Namespace `traefik` |
| `nginx.ingress.../canary-weight: "20"` | `backendRefs[].weight: 20` | `HTTPRoute` |
| `cert-manager.io/cluster-issuer` + `spec.tls` | Annotation على `Gateway` + `listeners[].tls.certificateRefs` | `Gateway` |

### 3. خطة الهجرة بدون توقف (Zero-Downtime Migration Playbook — 6 خطوات)
1. [ ] تثبيت Gateway API CRDs القياسية دون لمس موارد `Ingress` الحالية.
2. [ ] توليد مسودة `Gateway` و `HTTPRoute` تلقائياً عبر أداة `ingress2gateway`:
   ```bash
   ingress2gateway print --providers=ingress-nginx --namespace=default > migrated-gateway-api.yaml
   ```
3. [ ] تشغيل Traefik v3 بتفعيل **المزودين معاً** (`kubernetesIngress` + `kubernetesGateway`).
4. [ ] اختبار المسارات الجديدة بالتوازي عبر `curl -H "Host: ..."` أو Staging.
5. [ ] تحويل DNS أو أوزان الـ LoadBalancer تدريجياً مع مراقبة `5xx` في Prometheus.
6. [ ] حذف موارد `Ingress` القديمة وتعطيل `kubernetesIngress` بعد الاستقرار.

### 4. قالب الـ 30 ثانية: إضافة أي تطبيق جديد على Kubernetes الإنتاجي
استبدل **4 قيم فقط** (`targetPort`، `namespace`، `hostnames`، واسم الـ `Service`):

> [!example]- قالب إضافة تطبيق جديد في Kubernetes (`Service` + `HTTPRoute`)
> ```yaml
> apiVersion: v1
> kind: Service
> metadata:
>   name: my-app-svc
>   namespace: my-namespace
> spec:
>   selector: { app: my-app }
>   ports:
>     - port: 80
>       targetPort: 8000             # ← 1) منفذ تطبيقك الداخلي
> ---
> apiVersion: gateway.networking.k8s.io/v1
> kind: HTTPRoute
> metadata:
>   name: my-app-route
>   namespace: my-namespace          # ← 2) Namespace تطبيقك
> spec:
>   parentRefs:
>     - name: traefik-gateway
>       namespace: traefik
>       sectionName: websecure       # ثابت: بوابة HTTPS
>   hostnames: ["app.yourdomain.com"] # ← 3) دومين تطبيقك
>   rules:
>     - matches: [{ path: { type: PathPrefix, value: / } }]
>       backendRefs:
>         - name: my-app-svc         # ← 4) يطابق اسم الـ Service
>           port: 80
> ```

---

## الورقة المرجعية الشاملة (Kubernetes Cheat Sheet)

### أهم 10 أوامر `kubectl` للتشخيص
| الغرض | الأمر | ما الذي تبحث عنه؟ |
| :--- | :--- | :--- |
| 1. فحص GatewayClass والـ Gateway | `kubectl get gatewayclass,gateway -A` | حالة `Programmed: True` |
| 2. تشخيص Listeners و TLS | `kubectl describe gateway traefik-gateway -n traefik` | عدد `attachedRoutes` ورسائل الـ TLS |
| 3. فحص كل مسارات HTTPRoute | `kubectl get httproute -A` | التأكد من وجود المسار والـ Hostname |
| 4. قراءة Conditions لـ HTTPRoute | `kubectl describe httproute <name> -n <ns>` | `Accepted: True` و `ResolvedRefs: True` (أو `RefNotPermitted`) |
| 5. فحص أذونات ReferenceGrant | `kubectl get referencegrant -A` | وجود إذن في الـ Target Namespace |
| 6. تتبع سلسلة cert-manager | `kubectl get certificate,certificaterequest,order,challenge -A` | `Ready: True` أو أين توقفت السلسلة |
| 7. تشخيص تحدي ACME عالق | `kubectl describe challenge <name> -n traefik` | سبب فشل HTTP-01 أو DNS-01 |
| 8. التأكد من Endpoints سليمة | `kubectl get endpointslices -n <ns> -l kubernetes.io/service-name=<svc>` | وجود Pod IPs جاهزة |
| 9. فحص JSON Access Logs | `kubectl logs -n traefik -l app.kubernetes.io/name=traefik --tail=50` | `DownstreamStatus` و `OriginStatus` و `RouterName` |
| 10. فتح Dashboard و `/metrics` بأمان | `kubectl port-forward -n traefik deploy/traefik 9000:9000` | وصول محلي بصفر تعرض للإنترنت |

### سلسلة تشخيص `cert-manager`
```text
Gateway (Annotation) ──▶ Certificate ──▶ CertificateRequest ──▶ Order ──▶ Challenge ──▶ TLS Secret
```

---

## بنك أسئلة الإنترفيو (Kubernetes — Senior DevOps / Platform Engineer)

> [!faq]- 1.كيف تشرح الفرق بين `Ingress` و `Gateway API` في دقيقة واحدة؟
> `Ingress` كائن واحد يخلط مسؤوليات الشبكة والأمان والتوجيه ويعتمد على Annotations غير قياسية تسبب Vendor Lock-in. أما **Gateway API** فيفصل الأدوار (`GatewayClass` للـ Infra، و`Gateway` للـ Platform، و`HTTPRoute` للمطورين)، ويوفر Canary Splitting و Filters أصلياً، مع عزل Namespaces عبر `allowedRoutes` و `ReferenceGrant`.

> [!faq]- 2.تطبيق يرجع `502` لثوانٍ أثناء الـ Rolling Update رغم نجاح `readinessProbe` — ما السبب والحل؟
> بسبب **Race Condition** بين إرسال `SIGTERM` للـ Pod وإزالة عنوانه من `EndpointSlice` / `kube-proxy`. الحل هو إضافة `lifecycle.preStop: sleep 10` ليبقى الـ Pod يستقبل الطلبات أثناء تحديث الشبكة، مع ضبط `terminationGracePeriodSeconds` و `graceTimeOut`.

> [!faq]- 3.ما الفرق بين `externalTrafficPolicy: Cluster` و `Local` وما الـ Trade-off في `Local`؟
> الوضع `Cluster` يطبق **SNAT** فيُخفي Real Client IP (مما يعطل `IPAllowList`). أما `Local` فيحافظ على Real Client IP ويلغي الـ Hop الإضافي، لكنه قد يسقط الطلبات أو يخل بالتوازن إذا لم يوجد Pod على العقدة المستقبلة؛ لذا يُقترن بـ `DaemonSet` أو `healthCheckNodePort`.

> [!faq]- 4.كيف تمنع فريق Frontend من توجيه الترافيك بالخطأ إلى Service داخل Namespace فريق Payments؟
> يمنع Gateway API ذلك افتراضياً (**Default Deny**) ويعيد `RefNotPermitted`. وللسماح بحالة محددة، ينشئ فريق `payments` نفسه (في الـ Target Namespace) مورد `ReferenceGrant` يحدد الـ `from` و `to` بدقة.

> [!faq]- 5.لماذا لا نعتمد على `acme.json` المدمج في Traefik مع عدة Replicas في Kubernetes؟
> لأن `acme.json` ملف محلي لا يدعم File Locking في النسخة المجانية، مما يسبب تضارب التجديد وتجاوز Let's Encrypt Rate Limits. نستخدم **cert-manager** كـ Controller مركزي يحفظ الشهادات في TLS `Secrets` مشتركة.

> [!faq]- 6.كيف تشخّص شهادة `cert-manager` عالقة في حالة `Pending`؟
> أتتبع السلسلة بالترتيب: `Certificate` ← `CertificateRequest` ← `Order` ← `Challenge`. غالباً السبب إما نسيان `enableGatewayAPI: true` أو إغلاق منفذ 80 أو خطأ DNS.

> [!faq]- 7.متى تختار `HTTPRoute` معياري ومتى تضطر لـ `ExtensionRef`؟
> أستخدم فلاتر `HTTPRoute` القياسية لكل ما هو مدعوم أصلاً (Redirect، URLRewrite، HeaderModifier، Traffic Splitting) للحفاظ على قابلية النقل، ولا ألجأ لـ `ExtensionRef` إلا لميزات خاصة بـ Traefik مثل RateLimit أو ForwardAuth.

---

## المصادر الرسمية

- [Traefik v3 Official Documentation](https://doc.traefik.io/traefik/)
- [Traefik v3 — Docker Provider](https://doc.traefik.io/traefik/providers/docker/)
- [Traefik v3 — File Provider](https://doc.traefik.io/traefik/providers/file/)
- [Traefik v3 — Kubernetes Gateway API](https://doc.traefik.io/traefik/routing/providers/kubernetes-gateway/)
- [Kubernetes Gateway API Official Docs](https://gateway-api.sigs.k8s.io/)
- [cert-manager — Securing Gateway API Resources](https://cert-manager.io/docs/usage/gateway/)
- [Tecnativa Docker Socket Proxy](https://github.com/Tecnativa/docker-socket-proxy)
- [Kubernetes ingress2gateway Tool (GitHub)](https://github.com/kubernetes-sigs/ingress2gateway)
- [Traefik Community Forum](https://community.traefik.io/)

## 🗺️ Map of Content (MOC)

- [[Docker]]
- [[Linux System Administration|Linux SysAdmin]]
- [[Kubernetes]]
- [[Nginx]]