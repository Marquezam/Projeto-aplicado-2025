\# Projeto Aplicado Foodtruck 🍔🚚



Este repositório documenta os passos realizados para configurar, instalar e implantar o projeto \*\*Foodtruck\*\* em um servidor Linux.  

O objetivo é registrar cada comando utilizado, com explicações detalhadas, para servir como guia de referência.



---



\## 📦 Gerenciamento de Pacotes e Sistema



\- `sudo apt update` → Atualiza a lista de pacotes disponíveis.

\- `sudo apt upgrade -y` → Atualiza pacotes já instalados.

\- `sudo apt install -y git curl ufw nginx certbot python3-certbot-nginx` → Instala ferramentas essenciais.

\- `sudo ufw enable` → Ativa firewall UFW.

\- `sudo ufw allow 22/tcp` → Libera acesso SSH.

\- `sudo ufw allow 80/tcp` → Libera HTTP.

\- `sudo ufw allow 443/tcp` → Libera HTTPS.



---



\## 🐳 Docker



\### Remoção de versões antigas

\- `sudo systemctl stop docker docker.socket` → Para o serviço Docker.

\- `sudo apt-get purge -y docker\* containerd\* runc` → Remove pacotes relacionados ao Docker.

\- `sudo rm -rf /var/lib/docker /var/lib/containerd` → Remove dados e imagens.

\- `sudo apt-get autoremove --purge -y \&\& sudo apt-get autoclean` → Limpeza de dependências.



\### Instalação

\- `curl -fsSL https://get.docker.com -o get-docker.sh \&\& sudo sh get-docker.sh` → Instala Docker via script oficial.

\- `sudo systemctl enable --now docker` → Habilita e inicia Docker.

\- `sudo usermod -aG docker $USER` → Adiciona usuário ao grupo Docker (permite rodar sem sudo).



---



\## 🐍 UV (Ambiente Python)



\- `curl -LsSf https://astral.sh/uv/install.sh | sh` → Instala UV.

\- `uv venv --python 3.13` → Cria ambiente virtual com Python 3.13.

\- `source .venv/bin/activate` → Ativa ambiente virtual.

\- `uv sync --group dev --group test` → Instala dependências do projeto.

\- `uv pip install -e .` → Instala projeto em modo editável.



---



\## 📂 Projeto Backend



\- `git clone https://github.com/bentoluizv/projeto\_aplicado\_foodtruck.git` → Clona repositório.

\- `uv run alembic upgrade head` → Aplica migrações no banco.

\- `uv run python -m projeto\_aplicado.cli database init` → Inicializa banco de dados.

\- `uv run task dev` → Executa aplicação em modo desenvolvimento.



---



\## 🗄️ Banco de Dados Postgres



\- `docker run -d --name foodtruck-postgres -e POSTGRES\_USER=postgres -e POSTGRES\_PASSWORD=CHANGE\_ME -e POSTGRES\_DB=foodtruck -p 5432:5432 postgres:16`  

&nbsp; Cria container Postgres 16 com banco inicial `foodtruck`.



---



\## ⚙️ Systemd Service



Arquivo `/etc/systemd/system/foodtruck.service`:



```ini

\[Unit]

Description=Foodtruck API service

After=network.target



\[Service]

Type=simple

User=marquezam

WorkingDirectory=/home/marquezam/projetos/projeto\_aplicado\_foodtruck

EnvironmentFile=/home/marquezam/projetos/projeto\_aplicado\_foodtruck/.env

ExecStart=/home/marquezam/projetos/projeto\_aplicado\_foodtruck/.venv/bin/uv run task dev

Restart=always



\[Install]

WantedBy=multi-user.target





Headers de Segurança

Adicionados no bloco :



sudo systemctl daemon-reload

sudo systemctl enable --now foodtruck.service

sudo systemctl status foodtruck.service





**🎨 Frontend**

**• 	 → Instala dependências e gera build.**

**• 	 → Cria diretório web.**

**• 	 → Copia arquivos estáticos.**

**• 	 → Recarrega Nginx para servir frontend.**





**🔒 Segurança**

**SAST (Bandit)**

**• 	 → Análise estática de código Python.**

**DAST (OWASP ZAP)**

**• 	 → Varredura dinâmica de segurança.**



**📑 Backup**

**• 	 → Backup do frontend.**

**• 	 → Backup da configuração Nginx.**



**✅ Checklist Final**

**• 	\[x] Docker instalado e rodando**

**• 	\[x] Banco Postgres em container**

**• 	\[x] Backend configurado com UV**

**• 	\[x] Serviço systemd ativo**

**• 	\[x] Nginx configurado com TLS**

**• 	\[x] Frontend servido em** 

**• 	\[x] Segurança validada com Bandit e ZAP**

**• 	\[x] Backups criados**



**📌 Observações**

**• 	Nunca versionar  com credenciais reais.**

**• 	Sempre usar senhas fortes no Postgres e na aplicação.**

**• 	Reaplicar  periodicamente para manter certificados válidos.**

**• 	Usar  e  em pipelines CI/CD para segurança contínua.**





**---**



**👉 Esse README.md já está pronto para você subir no seu GitHub. Quer que eu também prepare um \*\*roteiro de comandos simplificado\*\* (um `setup.sh`) para automatizar toda a instalação?**



