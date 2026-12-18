# API Testing Portfolio — Python + Pytest + Requests

[![API Tests](https://github.com/Andre-ognibene/API-Testing-Portfolio/actions/workflows/tests.yml/badge.svg)](https://github.com/Andre-ognibene/API-Testing-Portfolio/actions/workflows/tests.yml)

Portfólio prático de testes automatizados de API REST com **Python**, **Requests** e **Pytest**, usando a API pública [JSONPlaceholder](https://jsonplaceholder.typicode.com) como alvo.

## O que é testado

| Arquivo | Cenários |
|---|---|
| `Tests/test_gets.py` | GET /users retorna 200 e corpo não vazio; campos obrigatórios (id, name, username, email) presentes; tipos de dados corretos; IDs únicos; e-mails únicos; usernames únicos |
| `Tests/test_post.py` | POST /posts retorna 201; título, corpo e userId enviados são ecoados na resposta |

Total: 7 testes automatizados cobrindo validação de status code, corpo da resposta, campos obrigatórios, tipos de dados e unicidade de identificadores.

## Tecnologias

- Python 3.10+
- Pytest
- Requests
- JSON / REST

## Estrutura

```
├── Tests/
│   ├── test_gets.py   # Testes GET /users
│   └── test_post.py   # Teste POST /posts
├── requirements.txt
└── .github/workflows/tests.yml  # CI no GitHub Actions
```

## Instalação e execução

```bash
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
pytest -v
```

Os testes precisam de acesso à internet, pois chamam a API pública JSONPlaceholder.

## Integração contínua

O workflow em `.github/workflows/tests.yml` roda a suíte a cada push e pull request para `main`.

## Próximos passos

- Cenários negativos (404, payload inválido, campos faltando)
- PUT, PATCH e DELETE
- Parametrização e fixtures reutilizáveis (mover a chamada GET para uma fixture)
- Validação de schema da resposta
- Relatório HTML com pytest-html

## Autor

**André Gustavo Ognibene** — Analista de QA Júnior (Runtec Brasil), formado em Análise e Desenvolvimento de Sistemas pela Fatec Jundiaí (2026). Experiência com Playwright, Pytest, Python, TypeScript, SQL e testes de API REST (Postman).
