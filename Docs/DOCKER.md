# Ambiente de desenvolvimento com Docker

Sobe backend, site e app JomeFit isolados, com hot reload. O código fica na sua
máquina (pastas montadas); dependências e processos ficam dentro dos containers.

## Primeira vez

```bash
mkdir -p site/node_modules app/node_modules   # pastas ficam no seu usuário, não em root
docker compose up --build
```

| Serviço | URL |
|---|---|
| Site (Next.js) | http://localhost:3000 |
| App JomeFit (Vite) | http://localhost:5173 |
| API (FastAPI) | http://localhost:8000/docs |

`.env` na raiz é opcional (veja `.env.example`): só para UID/GID diferentes de 1000
ou para ligar `POLLING` se o hot reload não funcionar.

## Dia a dia

| Comando | O que faz |
|---|---|
| `docker compose up -d` | sobe tudo em segundo plano |
| `docker compose logs -f backend` | acompanha os logs de um serviço |
| `docker compose restart backend` | reinicia (necessário após editar o `produtos.csv`: `lru_cache`) |
| `docker compose exec site npm install <pacote>` | instala pacote dentro do container |
| `docker compose build backend` | reconstrói após mudar o `requirements.txt` |
| `docker compose down` | para e remove os containers (seu código não é afetado) |
| `docker compose down -v` | idem, e apaga as dependências do Node (use se algo corromper) |

## Por que é seguro

- Containers rodam como usuário comum, sem privilégios extras (`cap_drop: ALL`, `no-new-privileges`).
- Portas publicadas só em `127.0.0.1` (nada exposto à rede local).
- Só `site/`, `app/` e `backend/` são visíveis aos containers (nunca a home, chaves SSH ou `.env` reais).
- O backend roda com os padrões do `config.py` + `produtos.csv`: **não coloque a `SUPABASE_SERVICE_KEY` real aqui.**

## Notas

- O site chama a API pelo servidor do Next, por isso o compose define
  `NEXT_PUBLIC_API_URL=http://backend:8000` só para o container do site. O JomeFit
  (navegador) continua usando `localhost:8000`.
- No Windows, deixe o projeto dentro do WSL2 (ex.: `~/projetos`), não em `C:\`.
