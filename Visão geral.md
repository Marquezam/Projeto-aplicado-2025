Visão geral
Fizemos muita coisa aqui — instalou, removeu, inicializou, configurou serviços, subiu frontend, ajustou Nginx e validou segurança. 
Vou te explicar cada comando que aparece de forma única (ignorando repetições), com detalhes e contexto. No fim, deixo um “Git‑ready” com um roteiro limpo em blocos para você subir como README.md no seu repositório.

Gerenciamento do sistema e navegação
• 	sudo apt update: Atualiza o índice de pacotes do APT para obter a lista mais recente dos repositórios.
• 	su -: Inicia uma sessão de superusuário com shell de login (carrega o ambiente de root).
• 	login: Comando usado em TTYs para iniciar uma sessão — normalmente não é utilizado dentro de uma sessão já logada.
• 	reboot now / sudo reboot now: Reinicia imediatamente o sistema. Com sudo, garante permissão.
• 	ip a / ip address show: Mostra interfaces e endereços IP. Útil para verificar conectividade.
• 	pwd: Exibe o diretório atual.
• 	ls / ls -lah / ls -l: Lista arquivos e diretórios; flags mostram detalhes (tamanhos legíveis, ocultos).
• 	mkdir projetos / sudo mkdir nginx / sudo mkdir -p /var/www/letsencrypt: Cria diretórios. O -p cria toda a árvore necessária.
• 	cd projetos / cd /etc/ / cd nginx/ / cd ~ / cd ..: Navegação entre diretórios.
• 	ls -ld /caminho: Mostra metadados do diretório em si (permissões, dono), não seu conteúdo.
• 	touch /caminho/arquivo: Cria arquivo vazio ou atualiza timestamp.
• 	exit: Sai da sessão atual (por exemplo, sai do shell root).
• 	history: Lista histórico de comandos do shell.

Remoção e instalação do Docker
• 	sudo systemctl stop docker / docker.socket: Para o serviço do Docker e o socket do daemon.
• 	sudo apt-get purge -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin: Remove completamente pacotes do Docker instalados via repos oficiais Docker.
• 	sudo apt-get purge -y docker docker-engine docker.io containerd runc: Remove versões do Docker do repositório da distro e runtime containerd/runc.
• 	sudo rm -f /usr/local/bin/docker-compose: Apaga binário do docker-compose instalado manualmente.
• 	sudo pip uninstall docker-compose: Desinstala docker-compose instalado via pip (se existir).
• 	sudo rm -rf /var/lib/docker /var/lib/containerd: Remove dados, imagens, volumes e estado do daemon — operação destrutiva.
• 	sudo find / -name 'docker': Busca qualquer arquivo contendo “docker” no nome — para auditoria do que ficou.
• 	sudo apt-get autoremove --purge -y / sudo apt-get autoclean: Limpa dependências órfãs e índices antigos.
• 	dpkg -l  grep -i docker: Lista pacotes instalados relacionados ao Docker.
• 	curl -fsSL https://get.docker.com -o get-docker.sh / sudo sh get-docker.sh: Baixa e executa instalador oficial do Docker (conveniência script).
• 	docker --version: Verifica versão instalada.
• 	sudo apt install -y docker.io: Instala Docker do repositório da distro (Ubuntu/Debian) — versão pode ser mais antiga.
• 	sudo systemctl enable --now docker: Habilita Docker para iniciar com o sistema e inicia agora.
• 	sudo apt install -y docker.io docker-compose: Instala Docker e docker-compose (v1, dependendo da distro).
• 	sudo usermod -aG docker marquezam: Adiciona o usuário “marquezam” ao grupo docker (permite rodar docker sem sudo). É necessário logout/login para surtir efeito.
• 	sudo echo ok: Grava “ok” com privilégios; na prática, só ecoa — não muda nada no sistema.

Instalação e uso do UV (gestor de ambientes Python)
• 	curl -LsSf https://astral.sh/uv/install.sh  sh: Instala o UV (ferramenta de ambientes e dependências Python).
• 	source ~/.profile / source ~/.bashrc: Recarrega configuração de shell para incluir UV no PATH.
• 	uv --version: Verifica instalação.
• 	uv venv --python 3.13: Cria um ambiente virtual (.venv) usando Python 3.13.
• 	sudo uv venv --python 3.13: Faz o mesmo com sudo (não recomendado; ambiente deve ser do usuário).
• 	source .venv/bin/activate: Ativa o ambiente virtual.
• 	uv sync --group dev --group test: Instala dependências a partir do arquivo de projeto (por exemplo, pyproject.toml) incluindo grupos “dev” e “test”.
• 	uv pip install -e .: Instala o projeto em modo editável (editable) no venv — útil para desenvolvimento.
• 	uv run python -m ... / uv run alembic upgrade head / uv run task dev: Executa comandos dentro do ambiente UV. “alembic upgrade head” aplica migrações ao DB. “task dev” sugere uso de tasks definidas (p.ex. em uv.lock ou tasks.toml) para rodar serviço em modo dev.

Clonagem e organização do projeto
• 	sudo git clone https://github.com/bentoluizv/projeto_aplicado_foodtruck.git / git clone ...: Clona o repositório. Ideal evitar sudo para manter permissões do usuário.
• 	cd projeto_aplicado_foodtruck: Entra no projeto backend.
• 	ls projeto_aplicado / ls projeto_aplicado/cli / ls projeto_aplicado/resources: Lista estrutura do módulo Python “projeto_aplicado”.
• 	ls -lah projeto_aplicado: Lista detalhada com tamanhos e permissões.
• 	cat projeto_aplicado/settings.py  head -n 20 / cat .env: Visualiza início de settings e conteúdo do .env — cuidado para não versionar segredos.
• 	nano .env / nano projeto_aplicado/settings.py / nano create_admin.py: Edita configs (.env), settings, script de criação de admin.
• 	cp projeto_aplicado/settings.py projeto_aplicado/settings.py.old / cp ...old ...: Cria backup de settings e restaura se necessário.
• 	rm -r projeto_aplicado/settings.py: Remove settings.py (atenção: remover arquivo de configuração pode quebrar o app).
• 	ls projeto_aplicado/:** Inspeciona estrutura após mudanças.
• 	Observações de erro:
• 	rm -rm / rm -mr: Flags inválidas; “rm -r” é a forma correta.
• 	v venv --python 3.13: Provável typo; deveria ser “uv venv ...”.
• 	cd home/marquezam/...: Faltou barra inicial; correto seria “cd /home/...”.
• 	la: Alias comum para “ls -la”, pode não existir se não configurado no shell.

Banco de dados Postgres com Docker
• 	docker run -d --name foodtruck-postgres -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=password -e POSTGRES_DB=foodtruck -p 5432:5432 postgres:16: Sobe um contêiner Postgres 16 detacheado, expondo porta 5432, com DB inicial “foodtruck”. A senha “password” é padrão fraca (use secreto via .env/secret).
• 	docker ps / sudo docker ps: Lista contêineres em execução.
• 	sudo lsof -i :3000 / ss -ltnp  grep 8000: Verifica processos escutando nas portas 3000 (frontend?) e 8000 (backend?).

Inicialização de banco, migrações e CLI do app
• 	uv run python -m projeto_aplicado.cli.app database init / uv run python -m projeto_aplicado.cli database init: Roda o módulo CLI do projeto para inicializar a base (criação de tabelas, seed inicial). A variação do caminho do módulo indica ajustes até acertar o entrypoint correto.
• 	uv run python -m projeto_aplicado.app database init: Tenta rodar via “app” — possivelmente incorreto se o CLI está em “projeto_aplicado.cli”.
• 	uv run alembic upgrade head: Executa migrações Alembic até a cabeça — garante esquema atualizado.
• 	uv run python create_admin.py: Executa script para criar usuário admin no sistema.

Nginx, TLS e proxy reverso
• 	sudo apt install nginx -y: Instala Nginx.
• 	sudo nano /etc/nginx/nginx.conf: Edita configuração principal (normalmente não precisa mudanças grandes; use sites-available).
• 	mkdir sites-available / sudo mkdir /etc/nginx/sites-enabled: Cria diretórios de vhosts se não existirem (em algumas distros já existem).
• 	sudo nano /etc/nginx/sites-available/foodtruck.xmti.com.br: Cria/edita server block para o domínio.
• 	sudo ln -s /etc/nginx/sites-available/foodtruck.xmti.com.br /etc/nginx/sites-enabled/foodtruck.xmti.com.br: Habilita o site via symlink.
• 	sudo rm /etc/nginx/sites-enabled/foodtruck.xmti.com.br: Remove symlink (para reconfigurar).
• 	sudo nginx -t: Valida sintaxe de configuração.
• 	sudo systemctl restart nginx / reload nginx: Reinicia ou recarrega Nginx para aplicar mudanças.
• 	sudo apt install certbot python3-certbot-nginx -y: Instala Certbot e plugin Nginx.
• 	sudo certbot --nginx -d foodtruck.xmti.com.br: Emite e configura certificado TLS para o domínio via desafio HTTP. Requer DNS apontando para o servidor e porta 80 acessível.
• 	curl -I https://foodtruck.xmti.com.br / ping domínio / curl -I /docs / /api/v1/token / /openapi.json: Testa cabeçalhos HTTP e endpoints da aplicação por trás do Nginx.
• 	sudo cat /etc/nginx/sites-enabled/foodtruck.xmti.com.br: Visualiza a conf habilitada.
• 	sudo nginx -T  grep -n ...: Mostra a configuração carregada completa e filtra por diretivas como server_name e add_header — útil para validar HSTS, CSP e outras proteções.

Deploy do frontend estático
• 	npm install / npm run build: Instala dependências e constrói o frontend (ex.: Vite, React, etc.).
• 	sudo apt install npm: Instala npm (melhor instalar Node via nvm para versões atualizadas).
• 	sudo mkdir -p /var/www/foodtruck / sudo chown -R marquezam:marquezam /var/www/foodtruck: Prepara diretório web e ajusta dono para o usuário.
• 	cp -R ~/projeto_aplicado_foodtruck_frontend/public/ /var/www/foodtruck/ / cp -R ~/projeto_aplicado_foodtruck_frontend/assets/ /var/www/foodtruck/:* Copia artefatos do build para o diretório servido pelo Nginx.
• 	ls -lah /var/www/foodtruck/: Confere arquivos no destino.
• 	sudo systemctl reload nginx: Aplica a configuração (por exemplo, novo root, headers, cache).

Rede e DNS
• 	ping 8.8.8.8 -c 4: Testa latência conectando ao IP do Google DNS (sem depender de DNS local).
• 	ping google.com -c 4 / ping foodtruck.xmti.com.br: Testa DNS e conectividade até hosts.
• 	cat /etc/resolv.conf / sudo nano /etc/resolv.conf: Vê/edita os servidores DNS — em sistemas gerenciados por systemd-resolved ou DHCP, edições manuais podem ser sobrescritas.
• 	sudo ls -lah /etc/dhcp/: Inspeciona config do DHCP client (impacta resolv.conf em algumas distros).
• 	Observação:
• 	ip addrlabel: Subcomando pouco usado (gerencia rótulos de endereço IP). Provável engano — “ip address show” já cobre o diagnóstico.

Segurança: SAST com Bandit e DAST com OWASP ZAP
• 	bandit -r . -f json -o resultado_sast.json / -f html -o relatorio_sast.html /  tee resultado_sast.txt: Executa SAST (análise estática de código Python), recursivo no projeto. Exporta relatório em JSON/HTML e espelha saída em arquivo com tee.
• 	zap-cli --verbose active-scan https://foodtruck.xmti.com.br: Dispara varredura ativa OWASP ZAP via CLI (precisa de ZAP rodando em background ou modo daemon).
• 	pip3 install zap-cli / sudo apt install python3-pip git: Prepara ambiente para CLI do ZAP.
• 	sudo apt install openjdk-17-jdk / sudo apt install openjdk-21-jdk-headless / java -version: Instala Java para rodar ZAP (requisito).
• 	wget ... ZAP_2.16.1_Linux.tar.gz / tar -xvzf ... / cd ~/ZAP_2.16.1 / ./zap.sh -cmd -quickurl ... -quickout ... -quickprogress: Baixa ZAP release, extrai e roda scanner rápido em modo headless, gerando relatórios HTML em diversos caminhos (zaps de verificação final).
• 	Observações:
• 	Relatórios “FINALZAP”, “final_final”, “final26” indicam iterações — bom para histórico, mas escolha um nome consistente e versionável (por data).

Backups, auditoria de headers e utilidades
• 	sudo cp /etc/nginx/sites-available/foodtruck.xmti.com.br /etc/nginx/sites-available/foodtruck.xmti.com.br.bak.$(date +%F_%T): Cria backup versionado com timestamp da conf Nginx — excelente prática.
• 	sudo tar -czf /tmp/foodtruck_www_backup_$(date +%F).tgz /var/www/foodtruck / tar -tf /tmp/foodtruck_www_backup_*.tgz  head / ls -lh /tmp  grep foodtruck: Cria e verifica backup do conteúdo web estático.
• 	curl -I https://foodtruck.xmti.com.br  egrep -i "content-security-policyx-frame-optionsstrict-transport-securitycache-control": Audita rapidamente segurança via headers: CSP, clickjacking (X-Frame-Options), HSTS, controle de cache.
• 	curl -I ...  grep -i strict: Foca em HSTS (Strict-Transport-Security) especificamente.
• 	grep -R "foodtruck.xmti.com.br" -n /etc/nginx: Localiza todas as referências ao domínio na config — útil para evitar duplicidades.

Itens problemáticos ou erros de digitação
• 	rm -rm / rm -mr: Flags inválidas; use “rm -r”.
• 	v venv --python 3.13: Deve ser “uv venv --python 3.13”.
• 	cd home/...: Faltou “/”; o caminho absoluto começa com “/home/...”.
• 	la: Alias não padrão; substitua por “ls -la”.
• 	linha “338 ls -l /etc/nginx/sites-enabled/sudo nginx -T ...”:* Comando corrompido — parece que uniu dois comandos; separe: “ls -l /etc/nginx/sites-enabled/” e “sudo nginx -T  grep -n 'server_name'”.

###########################################################################################################################################################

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

