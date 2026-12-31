<div align="center">

# 🗂️ BOT-BRIEF — Vida Organizer

**Organizador inteligente de arquivos para Windows com API local em FastAPI (34 rotas), painel web e desktop, bandeja do sistema, integração com o Explorer e ações 100% reversíveis em SQLite.**

[![Python 3.12+](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](requirements.txt)
[![FastAPI 34 Rotas](https://img.shields.io/badge/FastAPI-34_Rotas-009688?style=for-the-badge&logo=fastapi&logoColor=white)](#-stack-api-local-e-estrutura)
[![SQLite](https://img.shields.io/badge/SQLite-Hist%C3%B3rico_%26_Regras-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](app/db.py)
[![Windows Desktop](https://img.shields.io/badge/Windows-Tray_%26_Explorer-0078D6?style=for-the-badge&logo=windows&logoColor=white)](app/tray/tray_agent.py)
[![Licença MIT](https://img.shields.io/github/license/Guilherme-Kaua/BOT-BRIEF?style=for-the-badge&label=Licen%C3%A7a&color=6e7681)](LICENSE)

<br />

[![Tests](https://github.com/Guilherme-Kaua/BOT-BRIEF/actions/workflows/tests.yml/badge.svg)](https://github.com/Guilherme-Kaua/BOT-BRIEF/actions/workflows/tests.yml)
[![Pytest](https://img.shields.io/badge/Pytest-38%20testes-0A9EDC?logo=pytest&logoColor=white)](tests/)

<br />

[📊 Painel Ao Vivo](#-painel-ao-vivo-do-projeto) ·
[🔄 Arquitetura](#-fluxo-operacional-e-arquitetura) ·
[📸 Interface](#-interface-e-demonstração) ·
[🔒 Pilares de Segurança](#-pilares-de-segurança-e-operação) ·
[🧱 Stack & 34 Rotas](#-stack-api-local-e-estrutura) ·
[📐 Design Doc](docs/superpowers/specs/2026-11-09-pc-file-organizer-design.md) ·
[🚀 Como Executar](#-como-executar-e-testar)

</div>

---

## 📊 Painel Ao Vivo do Projeto

> 🔄 **Autoatualização contínua (zero manutenção manual):** todos os indicadores abaixo consultam diretamente o **GitHub Actions** e os metadados públicos do **GitHub**, refletindo automaticamente cada commit, PR e execução da suíte de testes.

| Dimensão | Indicadores em Tempo Real |
| :--- | :--- |
| **🚀 Pipeline & Atividade** | [![Tests](https://github.com/Guilherme-Kaua/BOT-BRIEF/actions/workflows/tests.yml/badge.svg)](https://github.com/Guilherme-Kaua/BOT-BRIEF/actions/workflows/tests.yml) [![Último Commit](https://img.shields.io/github/last-commit/Guilherme-Kaua/BOT-BRIEF?label=%C3%BAltimo%20commit&color=1f6feb)](https://github.com/Guilherme-Kaua/BOT-BRIEF/commits/main) [![Atividade](https://img.shields.io/github/commit-activity/m/Guilherme-Kaua/BOT-BRIEF?label=commits&color=8957e5)](https://github.com/Guilherme-Kaua/BOT-BRIEF/graphs/commit-activity) |
| **📋 Issues & Pull Requests** | [![Issues Fechadas](https://img.shields.io/github/issues-closed/Guilherme-Kaua/BOT-BRIEF?label=fechadas&color=2ea043)](https://github.com/Guilherme-Kaua/BOT-BRIEF/issues?q=is%3Aissue+is%3Aclosed) [![Issues Abertas](https://img.shields.io/github/issues/Guilherme-Kaua/BOT-BRIEF?label=abertas&color=d29922)](https://github.com/Guilherme-Kaua/BOT-BRIEF/issues?q=is%3Aissue+is%3Aopen) [![PRs Abertos](https://img.shields.io/github/issues-pr/Guilherme-Kaua/BOT-BRIEF?label=PRs%20abertos&color=8957e5)](https://github.com/Guilherme-Kaua/BOT-BRIEF/pulls) |
| **🧱 Código & Distribuição** | [![Linguagem Principal](https://img.shields.io/github/languages/top/Guilherme-Kaua/BOT-BRIEF?color=3776AB)](https://github.com/Guilherme-Kaua/BOT-BRIEF) [![Tamanho do Código](https://img.shields.io/github/languages/code-size/Guilherme-Kaua/BOT-BRIEF?label=c%C3%B3digo&color=2ea043)](https://github.com/Guilherme-Kaua/BOT-BRIEF) [![Licença](https://img.shields.io/github/license/Guilherme-Kaua/BOT-BRIEF?label=licen%C3%A7a&color=6e7681)](LICENSE) |

---

## 🔄 Fluxo Operacional e Arquitetura

> **Regra central: nenhuma automação destrutiva.** Toda movimentação passa por proteção de diretórios sensíveis, registra lote transacional no SQLite e pode ser desfeita a qualquer momento.

```mermaid
flowchart LR
    SRC["📁 Pastas Monitoradas<br/>Downloads, Desktop, Documents e F:\Vida"] --> ENG["⚙️ Engine de Organização<br/>Scanner, Regras, Protector, Duplicados,<br/>Busca Semântica e Ícones Folcolor"]
    WIN["🖱️ Bandeja & Menu Explorer<br/>pystray + ações de contexto Windows"] --> UI["🖥️ Painel Web & GUI Desktop<br/>127.0.0.1:18420 · PySide6 / CustomTkinter"]
    UI <--> API["⚡ API Local FastAPI<br/>34 endpoints REST + Uvicorn"]
    API <--> ENG
    ENG <--> DB[("🗄️ SQLite Local<br/>Regras, Lotes Undo, Memória,<br/>Tags, Workspaces e Feedback")]
```

---

## 📸 Interface e Demonstração

<p align="center">
  <img src="docs/screenshots/bot-brief-dashboard.jpg" alt="Dashboard do BOT-BRIEF com fila de organização, regras visuais e histórico" width="880" />
</p>

<p align="center"><em>Dashboard com fila de organização, regras configuráveis e histórico de ações reversíveis.</em></p>

<p align="center">
  <img src="docs/screenshots/bot-brief-antes-de-pois.jpg" alt="Antes e depois da organização reversível de uma pasta pelo BOT-BRIEF" width="880" />
</p>

<p align="center"><em>Antes e depois: classificação automática e reversível aplicada em pasta de exemplo.</em></p>

---

## 🔒 Pilares de Segurança e Operação

| Domínio | Regra Aplicada |
| :--- | :--- |
| **Reversibilidade em lote (`Undo`)** | Toda movimentação, renomeação, arquivamento ou troca de ícone grava `action_batches` + `action_items` no SQLite para reversão segura em um clique. |
| **Proteção de projetos (`protector`)** | Bloqueio contra movimentação acidental de repositórios Git, ambientes virtuais e pastas de código ativas, além de caminhos fixados pelo usuário (`ignored_paths`). |
| **Descarte recuperável** | Duplicados e arquivos limpos são arquivados ou enviados para a Lixeira do Windows via `Send2Trash` — nunca removidos permanentemente de forma silenciosa. |
| **Memória & Aprendizado** | Rastreamento completo da trajetória de cada arquivo (`file_memory` + `file_memory_events`) e sugestões automáticas de novas regras a partir de decisões recorrentes (`decision_feedback`). |
| **Triagem & Contextos** | Quadro Inbox Zero (`inbox_triage_states`), perfis de Workspace (*Faculdade, Desenvolvimento, Pessoal, Entretenimento*), ícones coloridos `Folcolor` e backup/restauração via cofre ZIP (`vault`). |

---

## 🧱 Stack, API Local e Estrutura

| Camada | Tecnologias | Responsabilidade |
| :--- | :--- | :--- |
| **API & Servidor** (`app/api/`) | Python 3.12+, FastAPI, Uvicorn, Pydantic | API REST local (`127.0.0.1:18420`) com 34 rotas para fila, regras, duplicados, busca, tags, cofre e integração Windows |
| **Engine de Arquivos** (`app/engine/`) | Watchdog, Send2Trash, `pathlib`, `hashlib` | Varredura de pastas, classificação por prioridade, proteção de projetos, detecção de duplicados, busca semântica, monitoramento de disco e ícones `Folcolor` |
| **Interfaces & Bandeja** (`app/static/`, `app/tray/`) | HTML/CSS/JS, PySide6, CustomTkinter, `pystray`, Pillow | Painel web responsivo, janela desktop nativa, agente na bandeja do sistema e menu de contexto no Windows Explorer |
| **Persistência** (`app/db.py`) | SQLite 3 | Regras, lotes de `Undo`, snapshots de armazenamento, tags, memória de arquivos, triagem, workspaces e feedback |
| **Qualidade & CI** (`tests/`, `.github/`) | Pytest, HTTPX, GitHub Actions (`windows-latest`) | 38 testes automatizados cobrindo API, motor de regras, duplicados, busca semântica, executor, proteção e banco |

### Grupos de rotas da API (34 endpoints)

| Grupo | Rotas principais |
| :--- | :--- |
| **Organização & Fila** | `GET /api/scan`, `POST /api/execute`, `POST /api/undo`, `PATCH /api/queue/{item_id}`, `POST /api/move-to-folder` |
| **Regras & Aprendizado** | `GET /api/rules`, `POST /api/rules`, `DELETE /api/rules/{rule_id}`, `GET /api/learning/suggestions`, `POST /api/learning/accept`, `POST /api/learning/dismiss` |
| **Duplicados, Busca & Tags** | `GET /api/duplicates`, `POST /api/duplicates/archive`, `GET /api/search`, `GET/POST/DELETE /api/tags`, `GET /api/file-memory` |
| **Workspaces, Cofre & Relatórios** | `GET/POST /api/workspaces`, `POST /api/workspaces/activate`, `POST /api/vault/export`, `POST /api/vault/import`, `GET /api/report`, `GET /api/history`, `GET /api/storage` |
| **Integração Windows** | `GET /api/explorer/status`, `POST /api/explorer/install`, `POST /api/explorer/uninstall`, `GET /api/apps`, `POST /api/toggle-watch`, `POST /api/open-folder`, `POST /api/inbox-zero/state` |

```text
BOT-BRIEF/
├── .github/workflows/
│   └── tests.yml          # CI no Windows (Python 3.12 + Pytest)
├── app/
│   ├── api/               # Rotas FastAPI (34 endpoints)
│   ├── engine/            # Scanner, regras, protector, duplicados, busca, vault e Explorer
│   ├── static/            # Painel web local (HTML, CSS, JS e ícones)
│   ├── tray/              # Agente de bandeja do sistema (pystray)
│   ├── config.py          # Caminhos, cooldowns e paleta Folcolor
│   ├── db.py              # Camada SQLite (regras, lotes Undo, memória e workspaces)
│   ├── desktop_gui.py     # Interface desktop nativa (PySide6 / CustomTkinter)
│   └── main.py            # CLI, argumentos de menu de contexto e bootstrap Uvicorn
├── docs/
│   ├── screenshots/       # Capturas do dashboard e antes/depois
│   └── superpowers/       # Especificação de design e plano arquitetural
├── tests/                 # 9 módulos de testes automatizados (38 testes)
├── requirements.txt       # Dependências Python
└── start_bot.bat          # Atalho Windows sem janela de console (pythonw)
```

---

## 🚀 Como Executar e Testar

Requer **Python 3.12+** no **Windows**:

```powershell
pip install -r requirements.txt

python -m app.main --open          # sobe a API em http://127.0.0.1:18420, abre o painel e ativa a bandeja
python -m app.main --no-tray       # roda apenas o servidor web local sem ícone na bandeja
python -m app.main --desktop-only  # abre diretamente a janela Desktop nativa
```

- **Atalho sem console no Windows:** execute [`start_bot.bat`](start_bot.bat) (inicia via `pythonw`).
- **Executar a suíte automatizada (38 testes):**

```powershell
python -m pytest -q
```

---

## 📄 Licença

Distribuído sob a licença **MIT**. Consulte [LICENSE](LICENSE) para mais detalhes.
