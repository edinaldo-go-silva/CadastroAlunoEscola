# CadastroAlunoEscola — CRUD de Escolas e Alunos

> Aplicação **fullstack** de cadastro de escolas e alunos: front-end em Angular 9 e back-end em ASP.NET Web API.

![Angular](https://img.shields.io/badge/Angular%209-DD0031?logo=angular&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET%20Web%20API-512BD4?logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

## 📌 Sobre o projeto

Sistema de cadastro (**CRUD**) de **Escolas** e **Alunos**, com listagem em grid e navegação entre páginas. O front-end consome uma **API REST em ASP.NET Web API**; há também a opção de rodar sem back-end, usando `localStorage` / JSON Server (versão publicada no GitHub Pages).

### Funcionalidades

- CRUD de **Escolas** (código, descrição)
- CRUD de **Alunos** (código, nome, nascimento, CPF, endereço, celular, escola vinculada)
- Listagem de escolas e alunos em **grid**
- Rotas ligando as páginas de cadastro e de listagem
- Consumo de API via endpoints de **listagem** e **cadastro**

## 🛠️ Tecnologias

- **Front-end:** Angular CLI 9, TypeScript, Bootstrap, HTML/CSS
- **Back-end:** ASP.NET Web API (C#)
- **Alternativa sem back-end:** JSON Server / localStorage

## 📂 Estrutura

```
CadastroAlunoEscola
├── NETAngularFrontEnd   # Aplicação Angular 9
└── NETAngularWebAPI     # API em ASP.NET Web API (C#)
```

## 🚀 Como executar

### Front-end

```bash
cd NETAngularFrontEnd
npm install
npm start
# Acesse http://localhost:4200
```

Para usar a versão com dados em memória:

```bash
npm run json-server   # API em http://localhost:44373
```

### Back-end (ASP.NET Web API)

Abra o projeto `NETAngularWebAPI` no **Visual Studio 2022+** e execute (F5).

## 👤 Autor

**Edinaldo Silva** — Analista de Sistemas e Desenvolvedor .NET / Angular
[GitHub](https://github.com/edinaldo-go-silva) · Dúvidas? Abra uma *issue* no repositório.
