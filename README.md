# Livraria API

API REST em **ASP.NET Core** para cadastro de livros, com autenticação **JWT**, perfis de acesso e **Entity Framework Core** com migrações. Trabalho da disciplina de Arquitetura de Desenvolvimento de APIs do curso de Análise e Desenvolvimento de Sistemas (UNINTER, 2025).

## O que tem

- **CRUD de livros:** título, autor, ano, editora e cidade.
- **Contas de usuário:** cadastro e login com senha guardada como hash HMAC-SHA512 com salt, e token JWT na resposta.
- **Perfis:** rotas protegidas com `[Authorize]` e uma rota só para administradores (`[Authorize(Roles = "admin")]`).
- **EF Core:** migrações versionadas no repositório, com SQLite por padrão; o pacote do SQL Server já está no projeto para trocar o provedor.
- **Swagger** com botão de autorização por token.

## Endpoints

| Método e rota | Acesso | O que faz |
|---|---|---|
| `GET /api/Livros` | público | lista os livros |
| `POST /api/Livros` | público | cadastra um livro |
| `PUT /api/Livros` | público | atualiza um livro |
| `DELETE /api/Livros/{id}` | público | remove um livro |
| `POST /api/Auth/registrar` | público | cria uma conta |
| `POST /api/Auth/login` | público | devolve o token JWT |
| `GET /api/Auth/perfil` | logado | dados da conta atual |
| `GET /api/Auth/{id}` | logado | busca uma conta |
| `DELETE /api/Auth/deletar-conta` | logado | apaga a própria conta |
| `GET /api/Auth/usuarios` | admin | lista as contas |
| `/api/MeusDados` | público | CRUD de exemplo pedido no enunciado do trabalho |

## Como rodar

Pré-requisito: [.NET SDK](https://dotnet.microsoft.com/download) e a ferramenta `dotnet-ef`.

```bash
git clone https://github.com/lucasmsorrentino/LivrariaApi.git
cd LivrariaApi
dotnet ef database update
dotnet run
```

O Swagger abre em `/swagger`. Em desenvolvimento, a chave do JWT vem de `appsettings.Development.json`. Em produção, defina a sua com 32 caracteres ou mais:

```bash
dotnet user-secrets set "JwtSettings:SecretKey" "<sua-chave-longa>"
# ou a variável de ambiente JwtSettings__SecretKey
```

## Estrutura

```
Controllers/   LivrosController, AuthController, MeusDadosController
Services/      AuthService (hash de senha e geração do token)
Models/        Usuario e DTOs, MeusDados
Data/          DataContext (EF Core)
Migrations/    histórico do banco
Livro.cs       entidade principal
```

O código é comentado linha a linha, como pedia a disciplina; o resumo está em [DOCUMENTACAO_COMPLETA.md](DOCUMENTACAO_COMPLETA.md).
