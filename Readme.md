完美 👍 那我們就來做一個：

> **支援 HTTPS、可上傳 / 下載、有 Web UI 與登入帳號的 File Server**
> 使用 Docker + [FileBrowser](https://filebrowser.org)
> 適合部署在 VPS（例如 Ubuntu / Debian / CentOS）

---

## 🧭 方案概要

| 功能               | 實作                               |
| ---------------- | -------------------------------- |
| Web File Manager | `filebrowser/filebrowser`        |
| HTTPS 支援         | Nginx reverse proxy + SSL        |
| 認證               | FileBrowser 內建帳號密碼               |
| 憑證來源             | 自簽 或 Let's Encrypt（推薦）           |
| 架構               | Nginx (443) → FileBrowser (8080) |

---

## 🧩 目錄結構

在 VPS 上建立專案：

```bash
mkdir -p ~/https-file-server/{data,certs,config}
cd ~/https-file-server
```

結構如下：

```
https-file-server/
 ├─ data/       ← 放共享檔案
 ├─ certs/      ← SSL 憑證
 ├─ config/     ← filebrowser 設定
 ├─ docker-compose.yml
 └─ nginx.conf
```

---

## 🧩 Step 1：建立 SSL 憑證

### (A) 自簽憑證

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/server.key -out certs/server.crt \
  -subj "/C=TW/ST=Taiwan/L=Taipei/O=MyServer/OU=Dev/CN=your-domain-or-ip"
```

### (B) 若有正式網域，可改用 Let's Encrypt：

（例如你的 VPS 有 `files.example.com`）
可後續再裝 `certbot` 自動簽發。

---

## 🧩 Step 2：建立 `nginx.conf`

```nginx
server {
    listen 443 ssl;
    server_name _;

    ssl_certificate     /etc/nginx/certs/server.crt;
    ssl_certificate_key /etc/nginx/certs/server.key;

    location / {
        proxy_pass         http://filebrowser:8080;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

---

## 🧩 Step 3：建立 `docker-compose.yml`

```yaml
version: "3.8"

services:
  filebrowser:
    image: filebrowser/filebrowser
    container_name: filebrowser
    volumes:
      - ./data:/srv
      - ./config:/config
    environment:
      - FB_BASEURL=/
    ports:
      - "8080:8080"
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    container_name: nginx-proxy
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf
      - ./certs:/etc/nginx/certs
    ports:
      - "443:443"
    depends_on:
      - filebrowser
    restart: unless-stopped
```

---

## 🧩 Step 4：啟動服務

```bash
docker compose up -d
```

查看運行狀態：

```bash
docker ps
```

---

## 🧩 Step 5：第一次登入設定

開啟瀏覽器：

```
https://<你的VPS IP或網域>
```

預設帳號密碼：

```
帳號：admin
密碼：admin
```

登入後可：

* 更改密碼
* 建立使用者
* 設定上傳 / 下載 權限
* 設定顯示語言（支援中文）

---

## 🧩 Step 6（可選）：使用 Let's Encrypt 自動憑證

若你的 VPS 綁定網域（如 `files.example.com`），可使用 dockerized certbot：

```bash
sudo apt install certbot
sudo certbot certonly --standalone -d files.example.com
```

然後修改 `docker-compose.yml` 讓 nginx 掛載：

```yaml
      - /etc/letsencrypt/live/files.example.com/fullchain.pem:/etc/nginx/certs/server.crt:ro
      - /etc/letsencrypt/live/files.example.com/privkey.pem:/etc/nginx/certs/server.key:ro
```

重啟：

```bash
docker compose restart nginx
```

---

## ✅ 測試

訪問：

```
https://你的網域 或 https://你的VPS-IP
```

你會看到 FileBrowser Web UI。
可以：

* 拖曳檔案上傳
* 下載、刪除、建立資料夾
* 管理使用者
* 調整主題、語言

---

## 💡 建議安全設定

1. 在 FileBrowser 建立非 admin 使用者給一般人用
2. 使用強密碼（可關閉 guest 存取）
3. 若要對外開放，建議搭配 Fail2Ban 或 Cloudflare Proxy

---

要不要我幫你改成一個「完整的可部署 docker-compose 專案包」？
（包含：

* 自動建立自簽憑證
* 預設 admin 帳號設定
* 一鍵啟動 script
  讓你直接 `./run.sh` 就完成）
