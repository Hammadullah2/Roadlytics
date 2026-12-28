# Production deployment (VPS / AWS EC2)

Docker and a cloud VM are complementary: Docker packages the app; the VM is where you run it. This guide covers provisioning a server, installing Docker, deploying the stack, and putting it behind Nginx with HTTPS.

> For local-only Docker runs, see [`first-run.md`](./first-run.md) and the main [README](../../README.md).

## 1. Provision a server

| Provider | Recommended spec |
|---|---|
| AWS EC2 | `t3.medium` (2 vCPU, 4 GB) for backend + frontend; `t3.large` (8 GB) for the full inference stack |
| DigitalOcean | 4 GB Droplet (basic) / 8 GB for inference |
| Hetzner | CX21 is cost-effective for backend + frontend |

For GPU inference, use an AWS `g4dn.xlarge` (NVIDIA T4) or equivalent and set `INFERENCE_DEVICE=cuda`.

## 2. Install Docker on the server

```bash
# Ubuntu / Debian
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# log out and back in
docker --version
```

## 3. Deploy the application

```bash
# On the server — clone the repo
git clone https://github.com/Hammadullah2/Roadlytics.git
cd Roadlytics

# Copy your .env (never commit the real one). You can scp it from your machine:
#   scp .env user@your-server-ip:~/Roadlytics/.env

# Place model weights in weights/ (scp or download from your storage)

# Start the full stack in the background
docker compose --profile inference up --build -d
```

Check logs with:

```bash
docker compose --profile inference logs -f
```

## 4. Point a domain at the server

1. Buy a domain and add an **A record** pointing to your server's IP.
2. Install Nginx as a reverse proxy:

   ```bash
   sudo apt install nginx certbot python3-certbot-nginx -y
   ```

3. Create `/etc/nginx/sites-available/roadlytics`:

   ```nginx
   server {
       server_name yourdomain.com;

       location /api/ {
           proxy_pass http://127.0.0.1:8080;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
       }

       location /ws/ {
           proxy_pass http://127.0.0.1:8080;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection "upgrade";
       }

       location / {
           proxy_pass http://127.0.0.1:5173;
           proxy_set_header Host $host;
       }
   }
   ```

4. Enable the site and get an SSL certificate:

   ```bash
   sudo ln -s /etc/nginx/sites-available/roadlytics /etc/nginx/sites-enabled/
   sudo certbot --nginx -d yourdomain.com
   sudo systemctl reload nginx
   ```

5. Update your `.env` for production:

   ```env
   SERVER_ENV=production
   FRONTEND_URL=https://yourdomain.com
   NEXT_PUBLIC_API_URL=https://yourdomain.com/api/v1
   NEXT_PUBLIC_WS_URL=wss://yourdomain.com/ws
   ```

   Rebuild the frontend container after changing any `NEXT_PUBLIC_*` value:

   ```bash
   docker compose up --build frontend -d
   ```

## 5. Keep it running after reboots

```bash
# Enable Docker to start on boot
sudo systemctl enable docker
```

Containers already carry `restart: unless-stopped` in `docker-compose.yml`, so they auto-restart after a reboot.

## Database migrations

Whenever you pull changes that add new SQL files under `database/schemas/`, run them in the Supabase SQL Editor in ascending numerical order.
