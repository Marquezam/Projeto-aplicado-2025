# 1) Preparação de sistema
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl ufw nginx certbot python3-certbot-nginx
sudo ufw enable
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# 2) Docker (instalação limpa)
sudo systemctl stop docker docker.socket || true
sudo apt-get purge -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin || true
sudo apt-get purge -y docker docker-engine docker.io containerd runc || true
sudo rm -f /usr/local/bin/docker-compose
sudo rm -rf /var/lib/docker /var/lib/containerd
sudo apt-get autoremove --purge -y && sudo apt-get autoclean
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
# Faça logout/login para aplicar grupo docker

# 3) UV (ambiente Python)
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.profile || true
source ~/.bashrc || true
uv --version

# 4) Clonar projeto backend e preparar ambiente
mkdir -p ~/projetos && cd ~/projetos
git clone https://github.com/bentoluizv/projeto_aplicado_foodtruck.git
cd projeto_aplicado_foodtruck
uv venv --python 3.13
source .venv/bin/activate
uv sync --group dev --group test
uv pip install -e .

# 5) Banco Postgres via Docker (ajuste credenciais via .env)
docker run -d --name foodtruck-postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=CHANGE_ME \
  -e POSTGRES_DB=foodtruck \
  -p 5432:5432 postgres:16
docker ps

# 6) Configuração .env (exemplo; não versionar segredos)
cat > .env << 'EOF'
DATABASE_URL=postgresql+psycopg://postgres:CHANGE_ME@localhost:5432/foodtruck
SECRET_KEY=CHANGE_ME
ENV=production
EOF

# 7) Inicialização de banco e migrações
uv run alembic upgrade head
# Se houver CLI de init:
uv run python -m projeto_aplicado.cli database init

# 8) Systemd service para backend (ajuste ExecStart e User)
sudo tee /etc/systemd/system/foodtruck.service > /dev/null << 'EOF'
[Unit]
Description=Foodtruck API service
After=network.target

[Service]
Type=simple
User=marquezam
WorkingDirectory=/home/marquezam/projetos/projeto_aplicado_foodtruck
Environment="ENV=production"
EnvironmentFile=/home/marquezam/projetos/projeto_aplicado_foodtruck/.env
ExecStart=/home/marquezam/projetos/projeto_aplicado_foodtruck/.venv/bin/uv run task dev
Restart=always

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now foodtruck.service
sudo systemctl status foodtruck.service
ss -ltnp | grep 8000 || true

# 9) Nginx (proxy + TLS)
sudo mkdir -p /etc/nginx/sites-available /etc/nginx/sites-enabled /var/www/letsencrypt
sudo tee /etc/nginx/sites-available/foodtruck.xmti.com.br > /dev/null << 'EOF'
server {
    listen 80;
    server_name foodtruck.xmti.com.br;

    location /.well-known/acme-challenge/ {
        root /var/www/letsencrypt;
    }

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

sudo ln -sf /etc/nginx/sites-available/foodtruck.xmti.com.br /etc/nginx/sites-enabled/foodtruck.xmti.com.br
sudo nginx -t && sudo systemctl reload nginx

sudo certbot --nginx -d foodtruck.xmti.com.br
# (Opcional) Headers de segurança
sudo sed -i '/server_name/a \
    add_header X-Frame-Options "DENY" always; \
    add_header X-Content-Type-Options "nosniff" always; \
    add_header Referrer-Policy "no-referrer" always; \
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;' \
/etc/nginx/sites-available/foodtruck.xmti.com.br
sudo nginx -t && sudo systemctl reload nginx

# 10) Frontend estático (se aplicável)
cd ~
git clone https