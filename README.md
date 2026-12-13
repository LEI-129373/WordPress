# Projeto WordPress - CV

Aplicação multi-contentor configurada com Docker Compose (WordPress, MySQL e phpMyAdmin) para alojamento de um site pessoal (Curriculum Vitae).

## Informação de Acesso

* **URL / Porta:** `http://localhost` (Porta `80`)
* **Consola de Administração:** `http://localhost/wp-admin/`
* **Utilizador (`wp-admin`):** `aloisio`
* **Password (`wp-admin`):** `5oVpxzR7W0VDtNICVs`
* **E-mail:** `dummyemailfortesting@testingdummy.com`

## Como Executar

1. Certifique-se de que tem o Docker Desktop em execução.
2. Crie um ficheiro `.env` na raiz do projeto com as variáveis `MYSQL_ROOT_PASSWORD`, `MYSQL_USER` e `MYSQL_PASSWORD`.
3. Execute o comando na raiz do repositório:

   ```bash
   docker-compose up -d
   ```
4. Aceda a `http://localhost` no navegador.