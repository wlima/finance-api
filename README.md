Finance Saas
Repositório monorepo estruturado para uma aplicação completa contendo API backend, aplicação web, aplicativo mobile, infraestrutura e documentação.

📂 Estrutura do Projeto
Plaintext
├── backend/                  # FastAPI + SQLAlchemy + Alembic
├── frontend-web/             # Aplicação Web (React / Next.js)
├── mobile-app/               # Aplicação Mobile (React Native / Flutter)
├── infra/                    # Infraestrutura, Docker, K8s e Nginx
└── docs/                     # Documentação técnica e de arquitetura
🚀 Tecnologias Utilizadas
Backend: Python, FastAPI, SQLAlchemy, Alembic

Frontend Web: React / Next.js, TypeScript

Mobile: React Native / Flutter

Infraestrutura: Docker, Docker Compose, Kubernetes, Nginx

⚙️ Pré-requisitos
Docker e Docker Compose instalados na máquina.

Git para controle de versão.

🛠️ Como Executar o Projeto Localmente
Clone o repositório:

Bash
git clone <url-do-repositorio>
cd <nome-do-diretorio>
Configure as variáveis de ambiente na raiz do projeto (crie e ajuste o arquivo .env a partir das configurações necessárias).

Suba os serviços utilizando o Docker Compose localizado na pasta de infraestrutura:

Bash
docker compose -f infra/docker-compose.yml up --build
📄 Documentação
Consulte a pasta docs/ para acessar os diagramas de arquitetura, especificações da API e diretrizes de segurança do projeto.