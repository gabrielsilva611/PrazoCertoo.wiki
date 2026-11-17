# Diagrama C4

Arquitetura real do sistema em produção, nos níveis de Contexto e Container (modelo C4).

## Nível 1 — Contexto

```mermaid
graph TD
    Usuario["Dono / Funcionário<br/>(comerciante ou autônomo)"]
    Sistema["PrazoCerto<br/>(plataforma de gestão comercial)"]
    Cliente["Cliente final<br/>(recebe cobrança)"]
    WhatsApp["WhatsApp<br/>(wa.me, sem API oficial)"]
    Neon["Neon Postgres<br/>(banco de dados gerenciado)"]

    Usuario -->|usa via navegador| Sistema
    Sistema -->|lê e grava dados| Neon
    Sistema -->|gera link de cobrança| WhatsApp
    WhatsApp -->|mensagem de cobrança| Cliente
```

## Nível 2 — Containers

```mermaid
graph TD
    subgraph Usuario["Usuário"]
        Browser["Navegador"]
    end

    subgraph Azure["Microsoft Azure"]
        SWA["Frontend SPA<br/>React + Vite<br/>Azure Static Web Apps"]
        Func["Backend API<br/>Node.js + Express<br/>Azure Functions (Flex Consumption)"]
    end

    Neon["Neon Postgres<br/>(gerenciado, fora da Azure)"]
    GHA["GitHub Actions<br/>(CI/CD)"]
    Repo["Repositório GitHub<br/>(main)"]

    Browser -->|HTTPS| SWA
    SWA -->|fetch JSON / JWT| Func
    Func -->|Prisma ORM| Neon
    Repo -->|push em main| GHA
    GHA -->|deploy frontend| SWA
    GHA -->|roda testes + lint + build| Func
```

## Notas de implementação

- O backend roda o mesmo app Express de sempre (`backend/src/app.js`); a ponte com o modelo de execução do Azure Functions é feita por `backend/HttpTrigger/index.js`, usando a biblioteca `light-my-request` (injeta a requisição direto no Express sem precisar de um `http.ServerResponse` real).
- CORS é configurado em dois lugares: no Express (`cors()`) e na própria plataforma do Azure Functions (`az functionapp cors add`) — o segundo é obrigatório, senão a Azure responde o preflight `OPTIONS` antes de chegar no código.
- O deploy do backend não é feito pela pipeline (usa `func azure functionapp publish` manual) pois a Azure Functions Core Tools ainda não tem uma Action oficial estável para Flex Consumption; o deploy do **frontend** já é 100% via GitHub Actions (`.github/workflows/deploy-frontend.yml`), satisfazendo o requisito de pipeline CI/CD.
- O banco (Neon) fica fora da Azure deliberadamente — a regra do professor é sobre onde a *aplicação* roda, não o banco de dados gerenciado.

Ver [Deploy](Deploy) para os detalhes completos de hospedagem.
