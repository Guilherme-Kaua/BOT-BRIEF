# BOT-BRIEF (Vida Organizer)

Aplicação desktop em Python para organizar arquivos no Windows. O programa varre pastas, classifica arquivos por regras, encontra duplicados e guarda o histórico das ações para poder desfazer.

## Screenshots

<img src="docs/screenshots/bot-brief-dashboard.jpg" alt="Dashboard do BOT-BRIEF com fila de organização, regras visuais e histórico" width="900">

*Dashboard com fila de organização, regras visuais e histórico de ações.*

![Antes e depois da organização de uma pasta de exemplo pelo BOT-BRIEF](docs/screenshots/bot-brief-antes-depois.jpg)

*Antes e depois: classificação reversível em pasta de exemplo.*

## O que o projeto faz

- Varredura de pastas e classificação de arquivos por regras configuráveis
- Detecção de arquivos duplicados
- Busca de arquivos e uso de tags
- Histórico de ações com opção de desfazer
- Painel web local e janela desktop
- Ícone na bandeja do sistema e integração com o menu do Explorer
- Monitoramento de espaço em disco

## Tecnologias

- Python
- FastAPI e Uvicorn para a API local (34 rotas)
- SQLite para guardar regras, tags e histórico
- HTML, CSS e JavaScript no painel web
- PySide6 e CustomTkinter na interface desktop
- Pytest nos testes (38 testes)

## Estrutura

```
app/
  api/       rotas da API
  engine/    regras, varredura, duplicados e execução
  static/    painel web
  tray/      ícone na bandeja
  main.py    ponto de entrada
  db.py      acesso ao SQLite
tests/       testes automatizados
```

## Como rodar

Requer Python instalado. No Windows:

```bash
pip install -r requirements.txt
python -m app.main --open
```

O painel abre no navegador, na porta 18420. Para rodar sem o ícone na bandeja, use `python -m app.main --no-tray`.

## Testes

```bash
pytest
```
