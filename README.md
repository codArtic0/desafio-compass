# CloudOps API: pipeline CI/CD com GitHub Actions

Solução do desafio de CI/CD para uma API REST pequena em Python. O projeto demonstra um fluxo GitFlow com testes automatizados, análise SAST usando Semgrep, criação de imagem Docker e publicação no Docker Hub.

[![CI Pipeline](https://github.com/codArtic0/desafio-compass/actions/workflows/ci.yml/badge.svg)](https://github.com/codArtic0/desafio-compass/actions/workflows/ci.yml)
[![CD Pipeline](https://github.com/codArtic0/desafio-compass/actions/workflows/cd.yml/badge.svg)](https://github.com/codArtic0/desafio-compass/actions/workflows/cd.yml)

## Objetivos atendidos

- API FastAPI com os endpoints `GET /` e `GET /health`.
- Testes de status HTTP e conteúdo das respostas usando `pytest` e `TestClient`.
- CI executado em Pull Requests para `develop` e `main`.
- Semgrep com o ruleset `p/python`; os findings ficam visíveis nos logs do workflow.
- Imagem Docker baseada em `python:3.11-slim`.
- CD executado em pushes para `main`, incluindo merges de Pull Requests.
- Publicação no Docker Hub com as tags `latest` e o SHA curto do commit.
- Segredos mantidos no GitHub Actions, sem credenciais no código.

## Tecnologias

| Categoria | Tecnologia |
| --- | --- |
| API | Python 3.11, FastAPI, Uvicorn |
| Testes | Pytest, HTTPX, FastAPI TestClient |
| SAST | Semgrep (`p/python`) |
| Container | Docker, `python:3.11-slim` |
| CI/CD | GitHub Actions |
| Registry | Docker Hub |

## Estrutura

```text
.
├── .github/
│   └── workflows/
│       ├── ci.yml       # Testes e SAST em PRs e branches de trabalho
│       └── cd.yml       # Build e push para o Docker Hub em main
├── app/
│   ├── __init__.py
│   └── main.py
├── tests/
│   └── test_main.py
├── Dockerfile
├── requirements.txt
└── README.md
```

## Pipeline

```mermaid
flowchart LR
    F[feature/*] -->|Pull Request| D[develop]
    D -->|Pull Request| M[main]
    P[Pull Request para develop ou main] --> C[CI]
    C --> T[Testes pytest]
    T --> S[Semgrep p/python]
    M --> CD[CD]
    CD --> B[Build da imagem]
    B --> H[Push Docker Hub]
    H --> L[latest + SHA curto]
```

### CI: `.github/workflows/ci.yml`

O workflow é disparado por Pull Requests direcionados a `develop` ou `main`, pushes para `develop`, `feature/*`, `docs/*` e `ci/*`, e execução manual.

As etapas são checkout, configuração do Python 3.11 com cache do `pip`, instalação de `requirements.txt`, execução de `python -m pytest tests/ -v` com `PYTHONPATH=.`, e análise SAST com `semgrep/semgrep-action@v1` usando `p/python`.

Se os testes falharem, o job falha e o pipeline não é considerado aprovado. O Semgrep reporta os resultados no log da execução.

### CD: `.github/workflows/cd.yml`

O workflow é disparado por pushes na branch `main`, o que inclui o commit criado após um merge. Também pode ser executado manualmente.

O job faz checkout, configura o Buildx, autentica no Docker Hub e usa `docker/metadata-action@v5` para gerar `latest` e a tag SHA curta do commit (`type=sha,format=short`). Por fim, `docker/build-push-action@v5` constrói e publica as duas tags. O nome da imagem é formado pelo secret `DOCKERHUB_USERNAME` seguido de `/apimage`.

## GitFlow

- `main`: código de produção; deve ser protegida no GitHub.
- `develop`: integração das funcionalidades aprovadas.
- `feature/*`: desenvolvimento de cada funcionalidade.
- `docs/*`: alterações de documentação, quando necessário.

Fluxo recomendado:

```bash
git switch develop
git pull origin develop
git switch -c feature/nova-funcionalidade

# desenvolver, testar e versionar
python -m pytest tests/ -v
git add .
git commit -m "feat: adiciona nova funcionalidade"
git push -u origin feature/nova-funcionalidade
```

Depois, abra um Pull Request `feature/* -> develop`. Após a validação da integração, abra outro Pull Request `develop -> main`. O merge em `main` inicia o CD e publica a imagem.

## Executar localmente

### Pré-requisitos

- Python 3.11 ou superior;
- Git;
- Docker, apenas para executar a aplicação em container.

Na raiz do repositório, onde está a pasta `app/`:

```bash
python -m venv .venv
```

No Linux/macOS:

```bash
source .venv/bin/activate
```

No Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instale as dependências e inicie a API:

```bash
python -m pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

Endpoints disponíveis: `http://localhost:8000/`, `http://localhost:8000/health` e `http://localhost:8000/docs` (documentação interativa do FastAPI).

Execute os testes com:

```bash
python -m pytest tests/ -v
```

## Executar com Docker

Construir e iniciar a imagem local:

```bash
docker build -t cloudops-api:local .
docker run --rm -p 8000:8000 --name cloudops-api cloudops-api:local
```

Validar os endpoints:

```bash
curl http://localhost:8000/
curl http://localhost:8000/health
```

Para executar a imagem publicada pelo autor através do CD:

```bash
docker pull raulsousadev/apimage:latest
docker run --rm -p 8000:8000 raulsousadev/apimage:latest
```

## Configuração dos secrets

O CD utiliza os seguintes GitHub Actions Secrets para autenticar no Docker Hub:

| Secret | Valor |
| --- | --- |
| `DOCKERHUB_USERNAME` | Usuário do Docker Hub |
| `DOCKERHUB_TOKEN` | Personal Access Token do Docker Hub com permissão de leitura e escrita |

Os valores são consumidos diretamente por `docker/login-action@v3`. Não coloque usuário, token ou qualquer outra credencial em arquivos do projeto, commits ou comandos exibidos nos logs.