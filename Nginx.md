---
title: الدليل الشامل لإتقان NGINX (Linux VPS, Docker & Kubernetes)
date: 2026-12-06
tags:
  - nginx/core
  - nginx/reverse-proxy
  - nginx/security
  - nginx/performance
  - nginx/kubernetes
  - devops/sysadmin
aliases:
  - مسار Nginx العملي
  - مرجع Nginx الشامل
status: completed
---

# الدليل الشامل لإتقان NGINX — من `nginx.conf` إلى Kubernetes Gateway API

> [!abstract] نظرة عامة والهدف من الدليل (MISSION)
> يجمع هذا المرجع الكامل كافة نقاط وأكواد الدروس العشرة (`0001`–`0010`) للانتقال من استخدام Nginx عبر واجهات رسومية (GUI Reverse Proxy) إلى كتابة وإدارة وتشخيص `nginx.conf` يدوياً في بيئات الإنتاج (**Linux VPS** + **Docker / Docker Compose** + **Kubernetes**).
> - **خارج النطاق حالياً:** برمجة وحدات مخصصة بـ Lua / OpenResty.

## 📑 فهرس المحتويات (التنقل السريع)
1. [[#الدرس 0001: تشريح Nginx — المعمارية وهيكل ملفات الإعداد]]
2. [[#الدرس 0002: Server Blocks & Location Matching]]
3. [[#الدرس 0003: Reverse Proxy و Upstreams وموازنة الأحمال]]
4. [[#الدرس 0004: تشفير HTTPS وإنهاء TLS وتحصين الإنتاج]]
5. [[#الدرس 0005: FastCGI و PHP-FPM واستضافة WordPress]]
6. [[#الدرس 0006: التخزين المؤقت، الضغط، وتحديد المعدل]]
7. [[#الدرس 0007: السجلات، المراقبة الحية، وتشخيص أعطال الإنتاج]]
8. [[#الدرس 0008: Nginx Ingress Controller في Kubernetes]]
9. [[#الدرس 0009: تمرير WebSockets و gRPC عبر Nginx]]
10. [[#الدرس 0010: NGINX Gateway Fabric و Kubernetes Gateway API]]

---

## الدرس 0001: تشريح Nginx — المعمارية وهيكل ملفات الإعداد

### 1. المعمارية: `master process` مقابل `worker processes`
يعمل Nginx بنموذج **Event-Driven, Asynchronous** بدلاً من إنشاء Thread لكل اتصال:
- **العملية الرئيسية (`master process`):** تعمل بصلاحيات `root` لحجز المنافذ المميزة (`80`، `443`). مهمتها فقط: قراءة وفحص الإعدادات، فتح المنافذ، وإدارة العمال. *لا تعالج أي طلبات HTTP.*
- **عمليات العمال (`worker processes`):** تعمل بصلاحيات مستخدم محدود (`www-data` على Ubuntu/Debian أو `nginx` على Docker/RHEL). كل Worker هو **Single-Threaded Event Loop** يستخدم `epoll` في نواة Linux لمعالجة آلاف الاتصالات المتزامنة باستهلاك ضئيل للذاكرة.

> [!tip] الفرق الحرج: `nginx -s reload` مقابل `systemctl restart nginx`
> - **`restart`:** يقتل العمليات فوراً ويُسقط الاتصالات النشطة (Downtime)، وإذا كان هناك خطأ في الملف يتوقف السيرفر تماماً.
> - **`reload` (Zero-Downtime):** يتحقق الـ Master من الإعدادات الجديدة، ينشئ Workers جديدة تستقبل الطلبات فوراً، ويمهل Workers القديمة لإنهاء طلباتها الجارية بسلام (Graceful Shutdown) دون تغيير PID للـ Master.

### 2. تشريح ملف `/etc/nginx/nginx.conf` والسياقات الخمسة (Contexts)

```nginx
# 1. main context (المستوى الجذري)
user www-data;
worker_processes auto;
error_log /var/log/nginx/error.log warn;
pid /run/nginx.pid;

# 2. events context (إدارة الاتصالات — لا يتكرر أكثر من مرة)
events {
    worker_connections 1024;
}

# 3. http context (إعدادات بروتوكول HTTP العامة)
http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;
    sendfile      on;
    access_log    /var/log/nginx/access.log;

    # 4. server context (موقع افتراضي / Virtual Host)
    server {
        listen 80;
        server_name example.com;

        # 5. location context (توجيه المسارات URI)
        location / {
            root  /var/www/html;
            index index.html;
        }

        location /api/ {
            proxy_pass http://127.0.0.1:3000;
        }
    }
}
```

> [!warning] القاعدتان الذهبيتان لتجنب أخطاء الصياغة والهرمية
> 1. **الفاصلة المنقوطة والأقواس:** كل توجيه بسيط ينتهي بـ `;`، بينما الكتل تستخدم `{ }` بدون `;` بعدها.
> 2. **الوراثة للأسفل فقط (Downward Inheritance):** التوجيهات في `http` تُورّث إلى `server` ثم `location`، لكن لا يمكن وضع توجيه خاص بـ `server` (مثل `listen`) داخل `http` مباشرة، ولا `worker_connections` خارج `events`.

### 3. الفرق العملي بين Linux VPS و Docker

| وجه المقارنة | Linux VPS (Ubuntu / Debian) | Docker (`nginx:alpine` / `nginx:stable`) |
| --- | --- | --- |
| **هيكل الإعدادات** | `/etc/nginx/sites-available/` و `sites-enabled/` (عبر Symlinks) + `conf.d/`. | لا يوجد `sites-available`؛ يعتمد مباشرة على `/etc/nginx/conf.d/*.conf`. |
| **التشغيل** | يديره `systemd` كـ Daemon في الخلفية (`systemctl reload nginx`). | **إجباري** تشغيله في الواجهة بـ `nginx -g "daemon off;"` وإلا تغلق الحاوية فوراً (Exit 0). |
| **السجلات (Logs)** | ملفات فعلية في `/var/log/nginx/access.log` و `error.log`. | مربوطة كـ Symlinks إلى `/dev/stdout` و `/dev/stderr` لتظهر في `docker logs`. |

> [!example]- أوامر CLI الأساسية والمعمل العملي (اضغط للفتح)
> ```bash
> # أوامر الغش السريعة
> nginx -t                    # فحص صحة الصياغة فقط
> nginx -T                    # فحص الصياغة + طباعة الملف الكامل المدمج مع كل include
> nginx -s reload             # إعادة تحميل بدون انقطاع
> nginx -V                    # عرض الإصدار والـ Modules ومسار الإعداد الافتراضي (--conf-path)
> nginx -g "daemon off;"      # التشغيل في الواجهة لحاويات Docker
>
> # معمل VPS
> ps aux | grep nginx
> sudo nginx -s reload && ps aux | grep nginx
>
> # معمل Docker
> docker run -d --name lab-nginx -p 8080:80 nginx:alpine
> docker exec lab-nginx ps aux
> docker exec lab-nginx nginx -t && docker exec lab-nginx nginx -s reload
> docker rm -f lab-nginx
> ```

---

## الدرس 0002: Server Blocks & Location Matching

### 1. كيف يختار Nginx الـ Server Block المناسب؟
1. **المرحلة الأولى (`listen`):** حصر كل كتل `server` المطابقة للـ IP والـ Port. يمكن تعيين `default_server` كـ Fallback، وإلا يختار أول كتلة `server` للمنفذ.
2. **المرحلة الثانية (`server_name` ضد `Host` Header) حسب الأولوية الرسمية:**

| الأولوية | نوع المطابقة | مثال | قاعدة الترجيح |
| :---: | --- | --- | --- |
| **1** | تطابق حرفي (Exact Name) | `app.example.com` | يفوز فوراً ويتوقف البحث. |
| **2** | نجمة أمامية (Leading Wildcard) | `*.example.com` | يفوز **أطول** نطاق مطابق. |
| **3** | نجمة خلفية (Trailing Wildcard) | `mail.*` | يفوز **أطول** نطاق مطابق. |
| **4** | تعبير نمطي (Regex) | `~^www\d+\.example\.com$` | يفوز **أول** تعبير مطابق حسب الترتيب في الملف. |
| **5** | الافتراضي (Default Fallback) | `default_server` | أو أول `server` block للمنفذ. |

> [!tip] نمط أمان الإنتاج: الـ Catch-All Block مع `return 444;`
> يغلق اتصال TCP فوراً بدون إرسال أي HTTP Response لصد الـ Bots التي تفحص الـ IP مباشرة:
> ```nginx
> server {
>     listen 80 default_server;
>     server_name _;
>     return 444;
> }
> ```

### 2. خوارزمية مطابقة الـ `location` (الأولوية وليست الترتيب!)

| الرمز | النوع | مثال | السلوك |
| :---: | --- | --- | --- |
| `=` | تطابق حرفي (Exact) | `location = /` | أعلى أولوية؛ يتوقف البحث فوراً عند التطابق. |
| `^~` | بادئة مفضلة (Preferential Prefix) | `location ^~ /images/` | إذا كانت **أطول بادئة** مطابقة، يتوقف البحث و**يتجاهل كل الـ Regex**. |
| `~` / `~*` | تعبير نمطي (Regex) | `location ~* \.(png\|css)$` | `~` حساس لحالة الأحرف و`~*` غير حساس؛ تُفحص بالترتيب وأول تطابق يفوز. |
| *بدون رمز* | بادئة قياسية (Standard Prefix) | `location /api/` | يحفظ **أطول بادئة** مطابقة جانباً؛ إن لم يطابق أي Regex يرجع لها. |

**ملخص الخطوات الأربع:** `1. فحص =` ⬅️ `2. إيجاد أطول بادئة (عادية أو ^~)` ⬅️ `3. إن كانت ^~ توقف فوراً` ⬅️ `4. فحص Regex بالترتيب، وإن لم يطابق شيء ارجع لأطول بادئة`.

### 3. فخ `root` مقابل `alias`
- **`root /var/www/site;`** داخل `location /static/`: يلحق الـ URI كاملاً ⬅️ `/static/logo.png` يصبح `/var/www/site/static/logo.png`.
- **`alias /var/www/assets/;`** داخل `location /static/`: يستبدل جزء الـ `location` ⬅️ `/static/logo.png` يصبح `/var/www/assets/logo.png`.

> [!danger] قاعدة الـ Trailing Slash الحرجة مع `alias`
> إذا انتهى `location /static/` بـ `/` فيجب أن ينتهي `alias /var/www/assets/;` بـ `/` أيضاً، وإلا يحدث خطأ `404` أو ثغرة أمنية خطيرة (**Off-by-Slash Path Traversal**).

> [!example]- معمل Virtual Host واختبار `curl` بدون تعديل DNS (اضغط للفتح)
> ```bash
> # اختبار Host Header محلياً
> curl -i -H "Host: app.lab.local" http://127.0.0.1/images/test.png
> # اختبار Catch-All 444 (Empty reply from server)
> curl -i http://127.0.0.1/
> ```
> ```yaml
> # docker-compose.yml (ربط الإعداد كـ Read-Only)
> services:
>   nginx:
>     image: nginx:alpine
>     ports: ["8080:80"]
>     volumes:
>       - ./conf.d/lab.conf:/etc/nginx/conf.d/default.conf:ro
> ```

---

## الدرس 0003: Reverse Proxy و Upstreams وموازنة الأحمال

### 1. فخ الشرطة المائلة في `proxy_pass` (The Trailing Slash Trap)

| التوجيه داخل `location /api/` | الطلب الوارد | الطلب الواصل للـ Backend | القاعدة |
| --- | --- | --- | --- |
| `proxy_pass http://127.0.0.1:8080;` | `/api/users` | `http://127.0.0.1:8080/api/users` | **بدون URI:** يمرر المسار الأصلي كاملاً كما هو. |
| `proxy_pass http://127.0.0.1:8080/;` | `/api/users` | `http://127.0.0.1:8080/users` | **مع `/`:** يحذف بادئة `/api/` ويستبدلها بـ `/`. |
| `proxy_pass http://127.0.0.1:8080/v2/;` | `/api/users` | `http://127.0.0.1:8080/v2/users` | **مع مسار:** يستبدل `/api/` بـ `/v2/`. |

### 2. الترويسات الذهبية الأساسية (Essential Proxy Headers)

```nginx
location / {
    proxy_pass http://app_backend;
    proxy_http_version 1.1;                                         # الافتراضي 1.0؛ 1.1 ضروري لـ keepalive و WebSockets
    proxy_set_header Host $host;                                    # تمرير الدومين الأصلي
    proxy_set_header X-Real-IP $remote_addr;                        # IP العميل المباشر بدل 127.0.0.1
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;    # سلسلة الـ IPs خلف Cloudflare/LB
    proxy_set_header X-Forwarded-Proto $scheme;                     # https أم http (يمنع Redirect Loops)
    proxy_set_header Connection "";                                 # لتفعيل upstream keepalive
}
```

### 3. كتل `upstream` وموازنة الأحمال (تُكتب داخل `http {}`)

```nginx
upstream app_pool {
    least_conn;                                                     # أو الافتراضي Round Robin أو ip_hash
    server 10.0.1.11:8000 weight=2 max_fails=3 fail_timeout=30s;
    server 10.0.1.12:8000 weight=1 max_fails=3 fail_timeout=30s;
    server 10.0.1.13:8000 backup;                                   # لا يستقبل طلبات إلا عند سقوط الأساسيين
    keepalive 32;
}
```

- **الخوارزميات:** `Round Robin` (مع `weight`)، `least_conn` (الأقل اتصالات نشطة — ممتاز لتفاوت مدة الطلبات)، `ip_hash` (تثبيت IP العميل على نفس السيرفر).
- **Passive Health Checks:** `max_fails=3 fail_timeout=30s` يضع السيرفر كـ `DOWN` لمدة 30 ثانية بعد 3 إخفاقات.

### 4. التشخيص الفوري: `502 Bad Gateway` مقابل `504 Gateway Timeout`
- **🔴 `502 Bad Gateway`:** فشل الاتصال بالـ Backend (تطبيق متوقف، منفذ خطأ، Firewall، أو شبكة Docker خاطئة). في `error.log`: `connect() failed (111: Connection refused)`.
- **🟠 `504 Gateway Timeout`:** الـ Backend حي لكنه تأخر في الرد وتجاوز `proxy_read_timeout` (الافتراضي **60 ثانية**). في `error.log`: `upstream timed out (110: Connection timed out)`.

---

## الدرس 0004: تشفير HTTPS وإنهاء TLS وتحصين الإنتاج

### 1. معمارية TLS Termination و SNI والتحويل 301
- **TLS Termination:** يفك Nginx التشفير على المنفذ `443` ويمرر HTTP سريع للـ Backend عبر الشبكة الخاصة.
- **SNI (Server Name Indication):** يرسل العميل اسم الدومين أثناء مصافحة TLS لاستضافة عدة شهادات على نفس الـ IP والمنفذ `443`.
- **التحويل الآمن:** استخدم `return 301 https://$host$request_uri;` بدل `rewrite`/`if` لأنه أسرع ويحافظ على المسار والـ Query String.

### 2. فخ سلسلة الشهادات (Certificate Chain Trap)

| الملف | المحتوى | النتيجة |
| --- | --- | --- |
| `fullchain.pem` | Leaf + Intermediate CA | **الصحيح** لتوجيه `ssl_certificate`. يعمل بثقة على كل الأجهزة و`curl` وAndroid. |
| `cert.pem` | Leaf فقط | **فخ!** يفشل في `curl` وAndroid بخطأ `unable to verify the first certificate`. |
| `privkey.pem` | المفتاح الخاص | يوضع في `ssl_certificate_key` بصلاحيات `600`. |

### 3. إعدادات التحصين الحديثة (تقييم A+ — Mozilla Intermediate)

```nginx
server {
    listen 80;
    server_name app.example.com;

    # استثناء مسار التحقق لتجديد Let's Encrypt تلقائياً (ACME HTTP-01)
    location ^~ /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    http2 on;                                                       # الصيغة الحديثة (Nginx 1.25.1+) بدل listen 443 ssl http2;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_session_cache   shared:SSL:10m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;                                        # حماية Forward Secrecy

    add_header Strict-Transport-Security "max-age=31536000" always; # احذر من includeSubDomains إذا وجد Subdomain بدون HTTPS
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> [!danger] فخ توارث `add_header` الشهير + كلمة `always`
> 1. **التوارث:** وجود أي `add_header` واحد داخل `location {}` **يمسح تلقائياً** كل ترويسات `add_header` الموروثة من مستوى `server {}` (بما فيها HSTS)!
> 2. **كلمة `always`:** بدون `always` لا يرسل Nginx ترويسات الأمان في ردود الأخطاء (`4xx` / `5xx`).

> [!example]- أوامر التحقق وشهادات الاختبار و Docker Certbot (اضغط للفتح)
> ```bash
> # إنشاء شهادة Self-Signed للمعمل
> sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
>   -keyout /etc/nginx/ssl/privkey.pem -out /etc/nginx/ssl/fullchain.pem -subj "/CN=app.example.com"
> sudo chmod 600 /etc/nginx/ssl/privkey.pem
>
> # الفحص بـ curl و openssl
> curl -vkI --resolve app.example.com:443:127.0.0.1 https://app.example.com
> openssl s_client -connect 127.0.0.1:443 -servername app.example.com -brief </dev/null
> openssl x509 -in fullchain.pem -enddate -noout
> ```

---

## الدرس 0005: FastCGI و PHP-FPM واستضافة WordPress

### 1. لماذا FastCGI + PHP-FPM؟ (الفرق عن Apache)
- يرفض Nginx تنفيذ PHP داخله (على عكس `mod_php`)، فيقدّم الملفات الثابتة بنفسه ويمرر `.php` فقط عبر **FastCGI** إلى **PHP-FPM**.
- **يتجاهل Nginx ملفات `.htaccess` تماماً**؛ كل قواعد الروابط الدائمة والحماية تُكتب في `nginx.conf`.

> [!warning] القاعدة الذهبية في Docker Compose (`SCRIPT_FILENAME`)
> Nginx لا يرسل كود PHP عبر الشبكة، بل يرسل **مسار الملف النصي فقط** في `SCRIPT_FILENAME`. لذلك يجب ربط المجلد المشترك **بنفس المسار بالضبط** (مثل `/var/www/html`) في كل من حاوية `nginx` وحاوية `php-fpm`.

### 2. إعدادات WordPress الإنتاجية المحصّنة

```nginx
server {
    listen 80;
    server_name wp.example.com;
    root /var/www/wordpress;
    index index.php index.html;
    client_max_body_size 64M;                                       # زامنه مع upload_max_filesize و post_max_size

    # 1. الروابط الدائمة (Pretty Permalinks)
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # 2. قواعد التحصين الأمني
    location ~* /(?:uploads|files)/.*\.php$ { deny all; }           # منع تنفيذ Web Shell في uploads
    location ~ /\. { deny all; }                                    # حجب .git و .env و .htaccess
    location = /wp-config.php { deny all; }
    location = /xmlrpc.php { deny all; access_log off; log_not_found off; }

    # 3. معالج PHP عبر FastCGI
    location ~ \.php$ {
        try_files $uri =404;                                        # يمنع ثغرة cgi.fix_pathinfo=1 (/pic.jpg/fake.php)
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;                 # على VPS: Unix Socket | على Docker: php:9000
    }
}
```

### 3. مصفوفة تشخيص أعطال PHP-FPM الخمسة في الإنتاج

| العطل | السبب الجذري | الحل الفوري |
| --- | --- | --- |
| `"File not found."` (404 من FPM) | عدم تطابق `SCRIPT_FILENAME` أو مسار الـ Volume في Docker. | توحيد `/var/www/html` في الحاويتين وضبط `SCRIPT_FILENAME`. |
| `502 Bad Gateway` | PHP-FPM متوقف أو خطأ صلاحيات `13: Permission denied` على `.sock`. | تشغيل الخدمة ومطابقة `listen.owner`/`listen.group` مع مستخدم Nginx. |
| `504 Gateway Timeout` | تجاوز `fastcgi_read_timeout` (60s) أو امتلاء `pm.max_children`. | رفع المهلة ومراجعة ضبط `pm.max_children`. |
| `413 Request Entity Too Large` | تجاوز `client_max_body_size` (الافتراضي `1M` فقط!). | رفعه إلى `64M` ومزامنته مع `php.ini`. |
| المتصفح يحمّل ملف `.php` الخام | غياب `location ~ \.php$` أو حجبه ببلوك `^~`. | إضافة معالج `.php` والتأكد من عدم حجبه ثم مسح كاش المتصفح. |

---

## الدرس 0006: التخزين المؤقت، الضغط، وتحديد المعدل

### 1. التخزين المؤقت (`proxy_cache` / `fastcgi_cache`)

```nginx
# داخل http {}
proxy_cache_path /var/cache/nginx/app_cache
                 levels=1:2
                 keys_zone=my_cache:10m    # RAM: كل 1MB يخزن ~8,000 مفتاح
                 max_size=1g               # Disk: أقصى حجم على القرص
                 inactive=60m              # حذف العناصر غير المطلوبة خلال 60 دقيقة
                 use_temp_path=off;        # منع النسخ المزدوج

# داخل location {}
proxy_cache my_cache;
proxy_cache_valid 200 302 10m;
proxy_cache_valid 404 1m;
proxy_cache_use_stale error timeout updating http_500 http_502 http_503 http_504;
proxy_cache_lock on;                       # يمنع Cache Stampede (طلب واحد فقط يحدث الكاش)
add_header X-Cache-Status $upstream_cache_status always;
```

- **قيم `X-Cache-Status` السبع:** `MISS`، `HIT`، `EXPIRED`، `STALE` (إنقاذ عند سقوط الـ Backend)، `UPDATING`، `BYPASS`، `REVALIDATED`.

> [!danger] حماية جلسات WordPress في الكاش
> يجب دائماً وضع التوجيهين معاً: `fastcgi_cache_bypass $skip_cache;` (عدم القراءة) و `fastcgi_no_cache $skip_cache;` (عدم التخزين) عند وجود `POST` أو `/wp-admin/` أو كوكي `wordpress_logged_in`. نسيان `fastcgi_no_cache` يسرّب لوحة الأدمن للزوار!

### 2. ضغط الاستجابات (`gzip` و `brotli`)

```nginx
gzip on;
gzip_comp_level 5;                         # 5-6 الأفضل؛ 9 يحرق CPU بدون فائدة حقيقية
gzip_min_length 1024;                      # لا تضغط أصغر من 1KB
gzip_vary on;                              # يرسل Vary: Accept-Encoding للـ CDN
gzip_proxied any;
gzip_types text/plain text/css application/json application/javascript text/xml application/xml image/svg+xml;
# text/html مضغوط افتراضياً. لا تضف jpg/png/mp4/zip لأنها مضغوطة أصلاً!
```
- **ملاحظة:** تجنب ضغط استجابات حساسة تحتوي أسراراً منعكسة (ثغرة **BREACH**). أما **Brotli** فيتطلب وحدة `ngx_brotli` ويعمل عبر HTTPS فقط.

### 3. تحديد المعدل (`limit_req` — خوارزمية Leaky Bucket)

```nginx
# داخل http {} — $binary_remote_addr يستهلك 64 بايت فقط (~160,000 IP في 10MB)
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

# داخل location /api/
limit_req zone=api_limit burst=20 nodelay;
limit_req_status 429;                      # الافتراضي 503؛ التغيير إلى 429 أفضل ممارسة
limit_conn conn_limit 10;
```

- **أنماط `burst`:** بدون `burst` (رفض فوري) | `burst=5` (طابور مع تأخير) | `burst=5 nodelay` (خدمة فورية للـ 5 طلبات — الأفضل لصفحات الويب) | `burst=5 delay=2` (هجين).

> [!warning] الفخ #1 خلف Cloudflare أو AWS ALB
> بدون وحدة `ngx_http_realip_module` (`set_real_ip_from` + `real_ip_header X-Forwarded-For;` أو `CF-Connecting-IP`)، يصبح `$binary_remote_addr` هو IP البروكسي للجميع فيُحظر كل زوار موقعك بـ `429`!

---

## الدرس 0007: السجلات، المراقبة الحية، وتشخيص أعطال الإنتاج

### 1. السجلات المهيكلة (JSON) وتشريح الزمن (Latency Anatomy)

```nginx
map $request_uri $loggable { ~^/healthz 0; default 1; }

log_format json_analytics escape=json '{'
    '"time":"$time_iso8601","remote_addr":"$remote_addr","method":"$request_method",'
    '"uri":"$request_uri","status":$status,"request_time":$request_time,'
    '"upstream_addr":"$upstream_addr","upstream_status":"$upstream_status",'
    '"upstream_connect_time":"$upstream_connect_time","upstream_header_time":"$upstream_header_time",'
    '"upstream_response_time":"$upstream_response_time","cache_status":"$upstream_cache_status"'
'}';

access_log /var/log/nginx/access.log json_analytics buffer=32k flush=5s if=$loggable;
```

> [!tip] القاعدة التشخيصية الذهبية للزمن
> - `$request_time = 5.2s` و `$upstream_response_time = 0.03s` ⬅️ **العميل/شبكته بطيئة**.
> - `$request_time = 5.2s` و `$upstream_response_time = 5.18s` ⬅️ **الـ Backend هو سبب البطء**.

### 2. مستويات `error_log`، فخ `debug`، وسر `rm access.log`
- **المستويات الـ 8:** `debug` → `info` → `notice` → `warn` → `error` → `crit` → `alert` → `emerg` (في الإنتاج: `warn` أو `error`).
- **تتبع IP واحد بأمان:** داخل `events { debug_connection 192.168.1.50; }`.
- **فخ حذف السجلات:** حذف `access.log` بـ `rm` لا يحرر مساحة القرص لأن العمال يحتفظون بـ Open File Descriptor (Inode). الحل: `mv` ثم `nginx -s reopen` (يرسل `SIGUSR1` كما يفعل `logrotate`).
- **فخ Docker:** لا تكتب السجلات في ملف محلي مخصص داخل الحاوية؛ اتركها تذهب لـ `/dev/stdout` و `/dev/stderr`.

### 3. المراقبة الحية (`stub_status` و Prometheus)

```nginx
location = /nginx_status {
    stub_status;
    access_log off;
    allow 127.0.0.1;
    deny all;
}
```
- `Active connections = Reading + Writing + Waiting` (ارتفاع `Waiting` طبيعي وصحي للـ Keep-Alive).
- إذا كان `accepts > handled` ⬅️ **سقوط اتصالات** بسبب نفاد `worker_connections` أو `worker_rlimit_nofile`.
- كفاءة Keep-Alive = `requests / handled`. للربط بـ Prometheus نستخدم `nginx/nginx-prometheus-exporter`.

> [!example]- مصفوفة الأعطال وأهم 6 أوامر تشخيصية (اضغط للفتح)
> - **`499 Client Closed Request`:** العميل (أو LB أمامك) أغلق الاتصال قبل أن يرد الـ Backend.
> - **`Too many open files (24)`:** نفاد File Descriptors ⬅️ ارفع `worker_rlimit_nofile` و `LimitNOFILE` في systemd.
> ```bash
> nginx -T                                              # طباعة الإعدادات المدمجة كاملة
> nginx -s reopen                                       # إرسال SIGUSR1 لإعادة فتح السجلات
> tail -f /var/log/nginx/access.log | jq 'select((.upstream_response_time | tonumber? // 0) > 1)'
> lsof +L1 | grep nginx                                 # كشف السجلات المحذوفة التي تحجز مساحة
> ss -s                                                 # ملخص اتصالات TCP بالنواة
> curl -w "total:%{time_total}\n" -o /dev/null -s URL   # قياس زمن الاستجابة
> ```

---

## الدرس 0008: Nginx Ingress Controller في Kubernetes

### 1. التمييز بين المنظومات الثلاث في Kubernetes
1. **Community `kubernetes/ingress-nginx`:** بادئة `nginx.ingress.kubernetes.io/*`، يعتمد على OpenResty/Lua لتحديث الـ Endpoints بدون Reload.
2. **F5 Official `nginxinc/kubernetes-ingress`:** بادئة `nginx.org/*` + CRDs (`VirtualServer`).
3. **Gateway API (`NGINX Gateway Fabric`):** الخليفة الحديث القياسي (`GatewayClass`, `Gateway`, `HTTPRoute`).

### 2. المعمارية الداخلية (لماذا يتجاوز `ClusterIP`؟)
- يعمل الـ Controller كـ Pod يحتوي **Go Controller Loop** (يراقب `Ingress`، `EndpointSlice`، `Secret`) + **Nginx**.
- يرسل الطلبات **مباشرة إلى Pod IPs** متجاوزاً `kube-proxy` و `ClusterIP` لتحقيق موازنة أحمال L7 ذكية (EWMA) وتحديث الـ Endpoints ديناميكياً عبر Lua **بدون Reload** (لا يحدث Reload إلا عند تعديل هيكل Ingress أو ConfigMap أو TLS).

### 3. خريطة الترجمة من `nginx.conf` إلى `ingress-nginx`

| توجيه Nginx التقليدي | المقابل في `ingress-nginx` |
| --- | --- |
| `server_name` | `spec.rules[].host` |
| `location` | `spec.rules[].http.paths[]` (`Prefix` مقطعي لا يطابق `/apiv2` لـ `/api`، `Exact`، `ImplementationSpecific` للـ Regex) |
| `ssl_certificate` | `spec.tls[].secretName` (يديره `cert-manager`) |
| `client_max_body_size` | `nginx.ingress.kubernetes.io/proxy-body-size: "50m"` (الافتراضي `1m` ⬅️ خطأ `413`!) |
| `limit_req` | `nginx.ingress.kubernetes.io/limit-rps: "10"` |
| `rewrite` / حذف البادئة | `rewrite-target: /$2` + `use-regex: "true"` + `path: /app(/\|$)(.*)` |
| إعدادات `http {}` العامة | `ConfigMap` (`ingress-nginx-controller`) |

- **أولوية Canary:** `canary-by-header` > `canary-by-cookie` > `canary-weight`.
- **تحذير أمني:** تعطيل `server-snippet` و `configuration-snippet` في الكلاسترات متعددة المستأجرين عبر `allow-snippet-annotations: "false"`.
- **ملاحظة k3s:** عطّل Traefik المدمج عند التثبيت بـ `--disable=traefik`.

> [!example]- دليل تشخيص Ingress في Kubernetes (اضغط للفتح)
> ```bash
> kubectl get ingress,ingressclass -A                                             # تأكد من وجود CLASS و ADDRESS
> kubectl describe ingress <name>                                                 # فحص الأحداث وتطابق المنافذ
> kubectl get endpointslices -l kubernetes.io/service-name=<svc>                  # التأكد من وجود Pod IPs جاهزة (حل 503)
> kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller --tail=100
> kubectl exec -n ingress-nginx deploy/ingress-nginx-controller -- nginx -T       # طباعة nginx.conf المولّد
> ```

---

## الدرس 0009: تمرير WebSockets و gRPC عبر Nginx

### 1. WebSockets خلف Nginx (الـ Hop-by-Hop وفخ الـ 60 ثانية)
يتطلب WebSocket (RFC 6455) تفعيل `proxy_http_version 1.1;` وتمرير ترويستي `Upgrade` و `Connection` عبر `map` (لعدم كسر Keep-Alive للطلبات العادية)، ورفع مهلة القراءة لتجنب القطع الصامت بعد 60 ثانية (`1006 Abnormal Closure`):

```nginx
# داخل http {}
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl;
    http2 on;
    server_name n8n.example.com;

    location / {
        proxy_pass http://127.0.0.1:5678;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

### 2. gRPC خلف Nginx (HTTP/2 وفخ موازنة L4 مقابل L7)
- يعمل gRPC فوق **HTTP/2** + **Protobuf** + **HTTP/2 Trailers** (`grpc-status`). لذلك نستخدم `http2 on;` و `grpc_pass`.
- **فخ L4 مقابل L7:** لأن HTTP/2 يرسل كل طلبات gRPC عبر **اتصال TCP واحد**، يثبّت موازن الطبقة الرابعة (مثل `ClusterIP`) 100% من الترافيك على Pod واحد! الحل هو موازنة **الطبقة السابعة (L7)** عبر Nginx `grpc_pass`.
- **فخ `HTTP 200 OK` في السجلات:** قد يفشل gRPC ويسجل Nginx `status=200`؛ لذا يجب تسجيل `$upstream_trailer_grpc_status` (حيث `0` = OK و `14` = UNAVAILABLE).

```nginx
log_format grpc_json escape=json '{"uri":"$request_uri","http_status":$status,"grpc_status":"$upstream_trailer_grpc_status","upstream":"$upstream_addr"}';

upstream backend_grpc {
    server 10.244.1.10:50051;
    server 10.244.2.11:50051;
}

server {
    listen 443 ssl;
    http2 on;
    server_name grpc.example.com;
    access_log /var/log/nginx/grpc_access.log grpc_json;

    location / {
        grpc_pass grpc://backend_grpc;
        grpc_set_header X-Real-IP $remote_addr;
        grpc_read_timeout 300s;
        error_page 502 = /error502grpc;
    }

    location = /error502grpc {
        internal;
        default_type application/grpc;
        add_header grpc-status 14;
        add_header grpc-message "Unavailable";
        return 204;
    }
}
```

> [!example]- مقارنة سريعة وأوامر اختبار WebSocket و gRPC (اضغط للفتح)
> | وجه المقارنة | HTTP Proxy | WebSocket Proxy | gRPC Proxy |
> | --- | --- | --- | --- |
> | **التمرير** | `proxy_pass` | `proxy_pass` + `Upgrade`/`Connection` | `grpc_pass` (`grpc://` أو `grpcs://`) |
> | **HTTP** | `proxy_http_version 1.1;` | `proxy_http_version 1.1;` (إجباري) | `http2 on;` (إجباري) |
> | **المهلة** | `proxy_read_timeout 60s;` | `proxy_read_timeout 3600s;` | `grpc_read_timeout 300s;` |
>
> ```bash
> # اختبار مصافحة WebSocket (النتيجة المتوقعة: 101 Switching Protocols)
> curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" \
>   -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: SGVsbG8sIHdvcmxkIQ==" https://domain/ws
>
> # التحقق من وحدات HTTP/2 و gRPC واختبار gRPC
> nginx -V 2>&1 | tr ' ' '\n' | grep -E 'http_v2|grpc'
> grpcurl grpc.example.com:443 list
> ```

---

## الدرس 0010: NGINX Gateway Fabric و Kubernetes Gateway API

### 1. لماذا Gateway API؟ (نموذج فصل الأدوار الثلاثة)
يحل Gateway API مشاكل `Ingress` (انفجار الـ Annotations، خلط الصلاحيات، وضعف دعم gRPC) عبر فصل واضح للمسؤوليات:
1. **مزود البنية (`GatewayClass`):** يحدد المحرك (مثل `name: nginx` لـ **NGINX Gateway Fabric**).
2. **مشغّل الكلاستر (`Gateway`):** يدير المنافذ (`80`/`443`)، شهادات TLS (`certificateRefs`)، وسياسة `allowedRoutes`.
3. **مطوّر التطبيق (`HTTPRoute` / `GRPCRoute`):** يكتب المسارات والأوزان والفلاتر فقط.
4. **جسر الأمان (`ReferenceGrant`):** يُنشأ داخل الـ **Namespace الهدف** لتفويض `HTTPRoute` من Namespace آخر بالوصول إلى Service محدد.

### 2. خريطة التحويل من `Ingress` إلى `Gateway API`

| الميزة | في `Ingress` التقليدي | في `Gateway API` (المعيار الحديث) |
| --- | --- | --- |
| **المحرك** | `ingressClassName` | `GatewayClass` / `gatewayClassName` |
| **TLS** | `spec.tls[].secretName` | `Gateway` Listener `tls.certificateRefs` |
| **Canary** | `canary-weight` Annotation | `backendRefs[].weight` (أصيل) |
| **إعادة كتابة المسار** | `rewrite-target` Annotation | فلتر `URLRewrite` (`ReplacePrefixMatch`) |
| **تحويل HTTPS** | `ssl-redirect` Annotation | فلتر `RequestRedirect` (`scheme: https`) |
| **التوجيه بالـ Header** | `canary-by-header` / Snippets | `rules[].matches[].headers` |
| **عبر Namespaces** | غير معياري | `ReferenceGrant` + `allowedRoutes` |
| **gRPC** | `backend-protocol: GRPC` | كائن `GRPCRoute` المستقل (يطابق `service` و `method`) |

### 3. تشخيص حالات `status.conditions` في `kubectl describe`
- **`Accepted: False`:** أشهر سبب `NotAllowedByListeners` (سياسة `allowedRoutes.namespaces.from` في الـ Gateway لا تسمح بـ Namespace المطور؛ الافتراضي `Same`).
- **`Programmed: False`:** الـ Controller قَبِل الكائن لكنه فشل في تطبيقه على NGINX (تعارض منفذ أو خطأ شهادة).
- **`ResolvedRefs: False`:** الـ Service غير موجود أو المنفذ خاطئ أو `RefNotPermitted` (غياب `ReferenceGrant` في الـ Namespace الهدف ⬅️ يرجع `HTTP 500`).

> [!example]- خطوات تثبيت NGINX Gateway Fabric (CRDs أولاً ثم Helm) (اضغط للفتح)
> ```bash
> # 1. تثبيت Gateway API Standard CRDs أولاً (إلزامي قبل Helm)
> kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml
>
> # 2. تثبيت NGINX Gateway Fabric عبر Helm OCI Registry
> helm install ngf oci://ghcr.io/nginx/charts/nginx-gateway-fabric \
>   --create-namespace -n nginx-gateway
>
> # 3. التحقق والتشخيص
> kubectl get gatewayclass,gateway,httproute -A
> kubectl describe httproute coffee-route
> ```


## 🗺️ Map of Content (MOC)

- [[Docker]]
- [[Linux System Administration|Linux SysAdmin]]
- [[Kubernetes]]
- [[Traefik v3 docker & kubernetes|Traefik v3 Complete Guide]]