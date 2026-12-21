# Pipeline Lab — Task Manager & CI/CD com GitHub Actions

[![CI/CD Pipeline](https://github.com/KoekchuchPytang/pipeline-lab/actions/workflows/pipeline.yml/badge.svg)](https://github.com/KoekchuchPytang/pipeline-lab/actions/workflows/pipeline.yml)
[![Python](https://img.shields.io/badge/Python-3.9%20|%203.10%20|%203.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0+-D71F00?logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Pytest](https://img.shields.io/badge/Pytest-23%20tests-0A9EDC?logo=pytest&logoColor=white)](https://docs.pytest.org/)
[![Docker](https://img.shields.io/badge/Docker-Multi--Arch-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Locust](https://img.shields.io/badge/Locust-Load%20Testing-65B32E?logo=locust&logoColor=white)](https://locust.io/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Last Commit](https://img.shields.io/github/last-commit/KoekchuchPytang/pipeline-lab)](https://github.com/KoekchuchPytang/pipeline-lab/commits/main)

Laboratório prático desenvolvido durante um curso de **Git, GitHub e GitHub Actions** (agosto de 2026). O repositório evoluiu de pequenos experimentos de workflows — gatilhos, jobs paralelos, matriz de testes, secrets, variáveis, environments e expressões — até uma **aplicação web de gerenciamento de tarefas (Task Manager)** com **FastAPI**, **SQLite**, frontend estático, **Docker** e uma **pipeline CI/CD completa de 9 jobs**.

---

## Sumário

- [Sobre o Projeto](#sobre-o-projeto)
- [Arquitetura da Pipeline CI/CD](#arquitetura-da-pipeline-cicd)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Endpoints da API](#endpoints-da-api)
- [Como Executar Localmente](#como-executar-localmente)
- [Diário de Estudos — Evolução dos 27 Commits](#diário-de-estudos--evolução-dos-27-commits)
- [Recursos do GitHub Configurados](#recursos-do-github-configurados)
- [Observações e Pontos de Melhoria](#observações-e-pontos-de-melhoria)

---

## Sobre o Projeto

A versão atual do repositório combina duas frentes:

1. **Aplicação Task Manager (`main.py` + `static/`)**
   - API REST construída com **FastAPI**, validação via **Pydantic** e persistência com **SQLAlchemy + SQLite** (`tasks.db`).
   - Interface web responsiva em HTML, CSS e JavaScript puro (`static/`), com painel de estatísticas, criação/edição via modal, conclusão, exclusão, filtros por status/prioridade/busca e dados de exemplo adicionados automaticamente no primeiro acesso.
   - Suíte com **23 testes automatizados** em `tests/test_main.py` cobrindo health check, CRUD, filtros, paginação, estatísticas, página inicial e validação básica.
2. **Automação CI/CD (`.github/workflows/pipeline.yml`)**
   - Pipeline de 9 jobs com análise de qualidade, testes em matriz de versões do Python, scan de segurança, build Docker multi-arquitetura, testes de integração em container, teste de carga com Locust, estágios de deploy por branch e notificação final.

---

## Arquitetura da Pipeline CI/CD

A pipeline em [`.github/workflows/pipeline.yml`](.github/workflows/pipeline.yml) é disparada em `push` (`main`, `develop`), `pull_request` (`main`) e `workflow_dispatch`:

```mermaid
flowchart LR
    lint["Lint & Code Quality"]
    test["Unit Tests (3.9 / 3.10 / 3.11)"]
    security["Security Scan (Bandit)"]
    build["Build Docker (amd64 / arm64)"]
    integration["Integration Tests (curl)"]
    perf["Performance Tests (Locust)"]
    staging["Deploy Staging (develop)"]
    prod["Deploy Production (main)"]
    notify["Notify Deployment"]

    lint --> test
    lint --> security
    test --> build
    security --> build
    build --> integration
    integration --> perf
    perf --> staging
    perf --> prod
    staging --> notify
    prod --> notify
```

| Job | Responsabilidade | Principais Ferramentas / Condições |
| :--- | :--- | :--- |
| **1. `lint`** | Formatação, ordenação de imports e análise sintática | `black`, `isort --profile black`, `flake8` (`E9,F63,F7,F82`) + cache `pip` |
| **2. `test`** | Testes unitários e cobertura em matriz | `pytest`, `pytest-cov` em Python `3.9`, `3.10` e `3.11`; envio ao Codecov na `3.11` |
| **3. `security`** | Análise estática de segurança | `bandit` gerando `bandit-report.json` salvo como artefato (`actions/upload-artifact@v4`) |
| **4. `build`** | Build (e push fora de PR) de imagem multi-arch | Docker Buildx (`linux/amd64`, `linux/arm64`), `docker/metadata-action`, cache `type=gha`, Docker Hub |
| **5. `integration-test`** | Smoke/CRUD test no container real | Sobe a imagem na porta `8000`, valida `/api/health`, CRUD, `/api/stats`, HTML e estáticos via `curl` |
| **6. `performance-test`** | Teste de carga headless | **Locust** (`.github/workflows/locustfile.py`): `50` usuários, spawn rate `5`, duração `2m` |
| **7. `deploy-staging`** | Deploy simulado em `staging` | Somente `push` na branch `develop`; usa `environment: staging` |
| **8. `deploy-production`** | Deploy simulado em `production` | Somente `push` na branch `main`; usa `environment: production` |
| **9. `notify`** | Status final do deploy | Executa com `if: always()` quando staging ou production não foi ignorado |

> **Nota:** Os jobs `integration-test` e `performance-test` não rodam em eventos de `pull_request`.

---

## Estrutura do Repositório

```text
.
├── .github/
│   └── workflows/
│       ├── locustfile.py   # Cenários de teste de carga com Locust
│       └── pipeline.yml    # Pipeline CI/CD completa (9 jobs)
├── static/
│   ├── index.html          # Interface web do Task Manager
│   ├── script.js           # Consumo da API REST e interatividade
│   └── style.css           # Estilização responsiva
├── tests/
│   ├── __init__.py
│   └── test_main.py        # 23 testes automatizados (pytest + TestClient)
├── Dockerfile              # Imagem python:3.11-slim com usuário não-root (appuser)
├── main.py                 # API FastAPI + modelos SQLAlchemy/Pydantic
├── pytest.ini              # Configuração e markers do pytest
├── requirements.txt        # Dependências Python
└── README.md
```

---

## Endpoints da API

| Método | Rota | Descrição |
| :---: | :--- | :--- |
| `GET` | `/` | Entrega a interface web (`static/index.html`) |
| `GET` | `/api/health` | Verifica status da API (`healthy` + timestamp UTC) |
| `GET` | `/api/tasks` | Lista tarefas com suporte a `skip`, `limit`, `completed` e `priority` |
| `POST` | `/api/tasks` | Cria uma nova tarefa (`title` obrigatório, `description`, `priority`, `completed`) |
| `GET` | `/api/tasks/{task_id}` | Retorna uma tarefa específica (`404` se não encontrada) |
| `PUT` | `/api/tasks/{task_id}` | Atualiza uma tarefa parcial ou totalmente (`404` se não encontrada) |
| `DELETE` | `/api/tasks/{task_id}` | Remove uma tarefa (`404` se não encontrada) |
| `GET` | `/api/stats` | Retorna totais: `total`, `completed`, `pending` e `high_priority` |

Documentação interativa disponível automaticamente em `/docs` (Swagger UI) e `/redoc` com a aplicação em execução.

---

## Como Executar Localmente

### 1. Instalar dependências e iniciar a API

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Acesse `http://localhost:8000` (interface web) ou `http://localhost:8000/docs` (Swagger UI).

### 2. Executar testes e verificações de qualidade

```bash
# Testes automatizados com cobertura
pytest --cov=. --cov-report=term

# Qualidade de código (mesmos comandos do job lint)
black --check --diff .
isort --profile black --check-only --diff .
flake8 . --count --select=E9,F63,F7,F82 --show-source --statistics
```

### 3. Executar com Docker

```bash
docker build -t task-manager:local .
docker run --rm -p 8000:8000 task-manager:local
```

### 4. Executar teste de carga (Locust)

Com a aplicação rodando em `http://localhost:8000`:

```bash
pip install locust
locust -f .github/workflows/locustfile.py \
  --host http://localhost:8000 \
  --users 50 --spawn-rate 5 --run-time 2m --headless --only-summary
```

---

## Diário de Estudos — Evolução dos 27 Commits

Ao longo do curso, o mesmo arquivo `.github/workflows/pipeline.yml` foi reescrito em sequência para praticar cada conceito de Git, GitHub e GitHub Actions. A tabela abaixo resume **todos os 27 commits** em ordem cronológica:

| Etapa / Lab | Data | Commits | O que foi feito e estudado |
| :--- | :---: | :--- | :--- |
| **Setup inicial** | 20/08/2026 | `f7a7290` | Criação inicial do `README.md` (vazio) para testar o envio ao repositório. |
| **Lab 01 — Estrutura básica, `env` e contextos** | 20–22/08/2026 | `4f1d9e6`, `ad92ae5`, `bede661`, `52d70f3`, `9a81ffc`, `11ff0f7` | Primeiro workflow (*Estrutura de Diretorios e Arquivos*) com `name`, `on`, `jobs`, `runs-on` e `steps`. Depuração prática da sintaxe YAML/shell: bloco multilinhas `run: \|`, interpolação `${{ env.NODE_VERSION }}`, command substitution `$(...)` e exibição de `github.repository`, `github.ref_name` e `github.actor`. |
| **Lab 02 — Agendamento (`schedule` / cron)** | 22/08/2026 | `3eb0655` | Gatilho `cron: '55 00 * * *'` (comentado como 21:55 BRT / UTC) gerando relatório diário do repositório com `git rev-list`, `git shortlog` e `git log`. |
| **Lab 03 — Gatilho `push` com filtros de branch e `paths`** | 22/08/2026 | `720c78a`, `e0e1293`, `7a5a7a7`, `cd5ca60`, `884c5b3`, `1838fb4` | Filtro de execução por branches (`main`, `develop`) e caminhos (`src/**`, `README.md`). Correção de indentação YAML, adição temporária de `workflow_dispatch`, criação de `teste.txt` fora de `src/` para validar que não dispara, e edição de `src/app.js` para validar o disparo. |
| **Lab 04 — Gatilho de `issues` e automação** | 23/08/2026 | `bd8b3fc` | Permissão `issues: write`, gatilho `issues` (`opened`, `edited`, `closed`, `labeled`) e `actions/github-script@v7` comentando automaticamente ao abrir a **Issue #1** (*"Teste de lab de issues"*). |
| **Lab 05 — Jobs paralelos e artefatos** | 23/08/2026 | `bc5c4fc` | Três jobs simultâneos (`code-analysis`, `unit-tests`, `build`) com geração e upload de artefato (`build/app.jar`) via `actions/upload-artifact@v4`. |
| **Lab 06 — Matrix Strategy** | 23/08/2026 | `8085071`, `c820775` | Matriz multi-SO (`ubuntu-latest`, `windows-latest`, `macos-latest`) × Node.js (`16`, `18`, `20`), `fail-fast: false`, `include` (`experimental: true`), `exclude` e job dependente `collect-results` (`needs: test-matrix`). |
| **Lab 07 — Steps condicionais e inputs** | 23/08/2026 | `1aae3e1` | `workflow_dispatch` com inputs tipados (`boolean` e `choice`), expressões `if:` por evento/branch/input e funções de status `success()`, `failure()` e `always()`. |
| **Lab 08 — Fluxo de Branch e Pull Request** | 23/08/2026 | `f9a39e8`, `d25da59` | Criação da branch `feature/teste_PR`, alteração no `README.md`, abertura e merge do **PR #2** na `main`. |
| **Lab 09 — Escopos de variáveis de ambiente (`env`)** | 23/08/2026 | `dd84425` | Demonstração e combinação de `env` nos três escopos: workflow, job e step. |
| **Lab 10 — GitHub Secrets** | 23/08/2026 | `43a9bd2` | Leitura de `${{ secrets.* }}` em variáveis de ambiente demonstrando o mascaramento automático (`***`) nos logs do Actions. |
| **Lab 11 — Environments e Variables (`vars`)** | 23/08/2026 | `f8e72d5` | Deploy encadeado entre os environments `dev` → `staging` → `production` combinando `vars` de repositório e de ambiente. |
| **Lab 12 — Contextos, Outputs e Expressões** | 23/08/2026 | `bafda2b` | Contextos `github`, `runner`, `job` e `needs`, `toJSON()`, passagem de dados via `$GITHUB_OUTPUT` entre steps e jobs, funções `contains()`, `startsWith()`, `endsWith()`, `format()` e upload de artefato com nome dinâmico (`retention-days: 5`). |
| **Lab 13 — Projeto Final: Task Manager + CI/CD** | 25/08/2026 | `f26df36`, `febd632` | Remoção dos arquivos temporários (`src/app.js`, `teste.txt`) e entrada da aplicação Task Manager (`main.py`, `static/`, `tests/`, `Dockerfile`, `pytest.ini`, `requirements.txt`, `locustfile.py`) com a pipeline de 9 jobs. No commit `febd632`, o step `safety check` foi removido do job `security` (adicionando `setuptools`) para estabilizar a execução — a última run na `main` finalizou com sucesso. |

---

## Recursos do GitHub Configurados

Além do código, o repositório utiliza recursos diretamente na interface do GitHub:

- **Branch extra:** `feature/teste_PR` (usada no **PR #2**, mergeado em `main`).
- **Issue #1 (fechada):** *"Teste de lab de issues"* — recebeu comentário automático do bot `github-actions` no Lab 04.
- **Environments:** `dev`, `staging` e `production`.
- **Repository Variables (`vars`):** `APP_NAME`, `DEFAULT_REGION`, `DEFAULT_TIMEOUT`, `NODE_VERSION`.
- **Repository Secrets (`secrets` — apenas nomes):** `API_KEY`, `API_URL`, `DB_HOST`, `DB_PASSWORD`, `DB_PORT`, `DB_USERNAME`, `DEPLOY_TOKEN`, `DOCKERHUB_TOKEN`, `DOCKERHUB_USERNAME`.

---

## Observações e Pontos de Melhoria

Detalhes identificados na revisão do código que valem ser lembrados caso o projeto volte a ser evoluído:

- **Deploy simulado:** Os jobs `deploy-staging` e `deploy-production` executam apenas comandos `echo` como placeholder.
- **Job `security`:** O pacote `safety` ainda é instalado, mas o step `safety check` foi removido no commit `febd632`; apenas o `bandit` roda (com `|| true`, sem quebrar o build).
- **`HEALTHCHECK` no `Dockerfile`:** O comando usa `import requests`, porém `requests` não está listado em `requirements.txt` (o cliente HTTP instalado é `httpx`).
- **Validação de prioridade:** O teste `test_create_task_with_invalid_priority` em `tests/test_main.py` espera HTTP `200` justamente por não haver validação de valores permitidos (`low`, `medium`, `high`) em `main.py`.
- **Localização do `locustfile.py`:** O arquivo de teste de carga está em `.github/workflows/locustfile.py`, junto com os workflows (um local mais convencional seria `tests/locustfile.py` ou `loadtests/`).
- **Branches antigas:** A branch `feature/teste_PR` já foi mergeada no PR #2 e pode ser removida se não for mais necessária; e a pipeline referencia a branch `develop` (para `staging`), que não existe atualmente no remoto.
- **Cobertura de `static/` e limpeza de `test.db`:** A aplicação cria `tasks.db` (e os testes criam `test.db`) na raiz; adicionar um `.gitignore` evita versionar bancos locais, caches e relatórios de cobertura.
