# PrazoCerto

Plataforma web de gestão comercial para pequenos comerciantes e trabalhadores autônomos brasileiros: cadastro de clientes, vendas a prazo, cobrança via WhatsApp e gestão de estoque em um único sistema.

Projeto de Portfólio — Engenharia de Software, Católica SC.

## Páginas desta Wiki

- [Requisitos Funcionais](Requisitos-Funcionais) — módulos e requisitos implementados, com as regras de negócio associadas
- [Casos de Uso](Casos-de-Uso) — principais fluxos do sistema, por perfil de usuário
- [Diagrama C4](Diagrama-C4) — arquitetura de contexto e containers
- [Deploy](Deploy) — como o sistema está hospedado e como reproduzir o deploy

## Stack

- **Backend:** Node.js + Express, Prisma ORM, PostgreSQL (Neon)
- **Frontend:** React + TypeScript + Vite, Tailwind CSS
- **Infraestrutura:** Azure Functions (Flex Consumption) + Azure Static Web Apps, GitHub Actions (CI/CD)
- **Qualidade:** Jest/Supertest (backend), Vitest + React Testing Library (frontend), SonarCloud

## Repositório

Código-fonte, README de setup local e histórico de PRs: [github.com/gabrielsilva611/PrazoCertoo](https://github.com/gabrielsilva611/PrazoCertoo)
