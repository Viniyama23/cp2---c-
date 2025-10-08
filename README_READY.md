# Projeto pronto para rodar (SQLite)

Este pacote foi preparado para rodar localmente usando SQLite para facilitar execução imediata.

Passos para rodar:
1. Descompacte ou abra este diretório.
2. Restore dos pacotes:
   dotnet restore Candidatos.sln
3. Rodar a API:
   cd Candidatos/CandidatosApi
   dotnet run
A API usará um arquivo SQLite chamado `app.db` criado automaticamente na pasta do projeto.

Endpoints principais:
- GET/POST/PUT/DELETE /api/clientes
- GET/POST/PUT/DELETE /api/produtos
