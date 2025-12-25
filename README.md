# Angular + .NET Gateway + Nginx Proxy (Local Development)

This project demonstrates a **local development setup** where an **Angular frontend** and a **.NET Core API Gateway** are served on the **same port** via an **Nginx proxy** running in Docker. This avoids CORS issues and simulates a production-like environment.

---

## 🏗 Architecture
```
     ┌─────────────────┐
     │   Browser       │
     │ http://localhost:8020 │
     └───────┬─────────┘
             │
             ▼
     ┌───────────────┐
     │   Nginx Proxy │
     │   (Docker)    │
     └───────┬───────┘
      /                \
     /                  \
    ▼                    ▼

┌──────────────┐ ┌───────────────┐

│ Angular App │ │ .NET Gateway │

    │ 4200 │        | 5000 │

└──────────────┘ └───────────────┘
```
- Angular UI: `http://localhost:8020/`
- Gateway API: `http://localhost:8020/api/`

---

## 📁 Folder Structure
```
src/
│
├── angular-app/ # Angular project
│ ├── angular.json
│ └── package.json
│
├── services/ProductApi # .NET Core API Gateway project
│ ├── Controllers/
│ ├── Program.cs
│ └── appsettings.json
|
├── gateway/ApiGateway # .NET Core API Gateway project
│ ├── Controllers/
│ ├── Program.cs
│ └── appsettings.json
│
├── infrastructure/nginx/
│ └── nginx.conf # Nginx configuration file
│
│── infrastructure/
│ └── docker-compose.yml # Docker Compose file for Nginx
```


---

## ⚡ Angular Configuration

Angular is configured to proxy API calls to `/api`:

- In `environment.ts`:

```ts
export const environment = {
  apiBaseUrl: '/api'
};
```
### Angular Dev Server must be started with:
```
ng serve --host 0.0.0.0 --port 4200
```
This allows Docker container to access Angular running on the host.

## 🐳 Nginx Configuration

nginx.conf:
```
upstream angular_app {
    server host.docker.internal:4200;
}

upstream gateway_api {
    server host.docker.internal:5000;
}

server {
    listen 80;

    location / {
        proxy_pass http://angular_app;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
    }

    location /api/ {
        proxy_pass http://gateway_api;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
### Nginx runs in Docker and maps host port 8020:
```
ports:
  - "8020:80"
```
## 🚀 How to Run the System
### 1️⃣ Start Angular
```
cd angular-app
npm install
ng serve --host 0.0.0.0 --port 4200
```
### 2️⃣ Start .NET Service and Gateway
```
cd services/ProductApi
dotnet run --urls=http://localhost:5001

cd gateway
dotnet run --urls=http://localhost:5000
```
### 3️⃣ Start Nginx Proxy
```
cd infrastructure
docker-compose up -d
```

## ✅ Test URLs
| Service      | URL                                                                      |
| ------------ | ------------------------------------------------------------------------ |
| Angular UI   | [http://localhost:8020](http://localhost:8020)                           |
| Gateway API  | [http://localhost:8020/api/products](http://localhost:8020/api/products) |
| Health Check | [http://localhost:8020/api/health](http://localhost:8020/api/health)     |

## 💡 Notes

#### No CORS issues since Angular and Gateway are served from Nginx on the same port.
#### Angular must be started with --host 0.0.0.0 for Docker to access it.
#### For production, build Angular and serve static files via Nginx instead of ng serve.
#### Gateway routes must include /api prefix to match the Nginx routing.