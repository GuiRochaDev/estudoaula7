# API Finanças (Django + DRF + PostgreSQL + Docker)

* **Aluno:** Guilherme Santos Rocha
* **Matrícula:** 202421329

## Links do Projeto

* **Repositório GitHub:** https://github.com/GuiRochaDev/estudoaula7
* **Imagem no Docker Hub:** https://hub.docker.com/r/guirochadev10/financas-web

## Como Rodar o Projeto

### 1. Clonar o repositório
```bash
git clone [https://github.com/GuiRochaDev/estudoaula7.git](https://github.com/GuiRochaDev/estudoaula7.git)
cd estudoaula7
```

### 2. Criar o arquivo `.env`
Crie o arquivo `.env` na raiz do projeto a partir do modelo `.env.example` e preencha as variáveis de ambiente (banco de dados e `SECRET_KEY`):

```powershell
copy .env.example .env
```

### 3. Subir os contêineres com Docker Compose
```bash
docker compose up --build
```

### 4. Acessar a API
Com os contêineres em execução, a API ficará disponível em `http://localhost:8000/`:

* **Categorias:** `http://localhost:8000/api/categorias/`
* **Usuários:** `http://localhost:8000/api/usuarios/`
* **Transações:** `http://localhost:8000/api/transacoes/`
* **Transações Pendentes:** `http://localhost:8000/api/transacoes/pendentes/`
* **Painel Admin:** `http://localhost:8000/admin/`

## Baixar a Imagem no Docker Hub

```bash
docker pull guirochadev10/financas-web:v1
```
   