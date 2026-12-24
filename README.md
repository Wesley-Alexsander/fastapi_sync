# API de tarefas com FastAPI

API de lista de tarefas com cadastro de usuários e login por token. Cada pessoa só vê e altera as próprias tarefas.

Projeto de estudo de back-end em Python.

## O que ela faz

- **Usuários:** cadastro, consulta, alteração e exclusão. Só o dono da conta pode alterar ou excluir.
- **Login:** token JWT com prazo de validade e renovação. As senhas são guardadas com hash Argon2.
- **Tarefas:** criação, edição, exclusão e listagem, com filtro por título, descrição e situação, e paginação.
- **Banco:** SQLAlchemy 2, com a estrutura versionada por migrações do Alembic.

## Testes

São 34 testes, com 100% das linhas do pacote cobertas. Eles incluem token inválido, token vencido e tentativa de mexer na conta de outra pessoa.

## Como rodar

Precisa do Python 3.13 e do [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Wesley-Alexsander/fastapi_sync.git
cd fastapi_sync
uv sync
```

Crie um arquivo `.env` na raiz:

```env
DATABASE_URL=sqlite:///database.db
SECRET_KEY=troque-por-uma-chave-longa-e-aleatoria
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Depois, crie as tabelas e suba a API:

```bash
uv run alembic upgrade head
uv run task run
```

A documentação interativa abre em `http://127.0.0.1:8000/docs`. Para rodar os testes, use `uv run pytest`.

## Limitações

A listagem de usuários é aberta e mostra o e-mail de quem se cadastrou. Em um sistema real, ela exigiria login.

## Licença

GPL-3.0
