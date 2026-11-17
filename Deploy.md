# Deploy

Como o PrazoCerto está hospedado em produção, e como reproduzir o processo.

## Frontend — Azure Static Web Apps (via CI/CD)

Automatizado por `.github/workflows/deploy-frontend.yml`: todo push em `main` que altera `frontend/**` builda e publica automaticamente, usando a Action oficial `Azure/static-web-apps-deploy@v1`.

Para recriar do zero:

```powershell
az staticwebapp create --name prazocerto-frontend --resource-group <rg> --location "East US 2" --sku Free
az staticwebapp secrets list --name prazocerto-frontend --query "properties.apiKey" -o tsv
# cola o token como secret do GitHub:
gh secret set AZURE_STATIC_WEB_APPS_API_TOKEN --body "<token>"
```

A variável `VITE_API_URL` (em `frontend/.env.production`, versionada) aponta pra URL do backend; em dev local, o frontend usa o proxy relativo `/api` em vez dessa variável.

## Backend — Azure Functions (Flex Consumption)

**Hospedagem real em nuvem:** sim. **Automatizado via pipeline CI/CD:** ainda não — hoje o deploy é manual, via Azure Functions Core Tools, rodado localmente:

```powershell
func azure functionapp publish prazocerto-backend-flex --javascript
```

Isso ainda é compatível com a regra "proibido SSH/FTP" (não é nenhum dos dois), mas não atende literalmente "precisa ser via pipeline CI/CD" — é uma pendência real, não só de documentação. Falta um workflow de GitHub Actions equivalente ao do frontend (hoje não existe uma Action oficial estável pra Flex Consumption especificamente, mas dá pra montar uma chamando o Azure Functions Core Tools dentro do workflow).

Detalhes de infraestrutura:

- App: `prazocerto-backend-flex` (Node.js, plano **Flex Consumption** — não o Consumption clássico Y1, que falhou nesta subscription com erro de plataforma)
- O app Express de sempre (`backend/src/app.js`) roda por trás de `backend/HttpTrigger/index.js`, que usa `light-my-request` pra injetar a requisição HTTP direto no Express.
- CORS precisa ser liberado em dois níveis — no Express (`FRONTEND_URL`) e na própria plataforma do Azure Functions:
  ```powershell
  az functionapp cors add --name prazocerto-backend-flex --resource-group <rg> --allowed-origins "<url do frontend>"
  ```
  Sem isso, a Azure responde o preflight `OPTIONS` sozinha, com um 204 sem headers, antes de chegar no código.

## Banco de dados — Neon Postgres

Gerenciado, fora da Azure (a regra do professor é sobre onde a aplicação roda, não o banco). A `DATABASE_URL` de produção fica só nas configurações do Function App (`az functionapp config appsettings set`), nunca commitada.

## Pipeline de qualidade (CI, todo PR)

`.github/workflows/ci.yml` roda em toda PR: lint + testes + cobertura (backend: Jest/Supertest; frontend: Vitest + React Testing Library) e análise do SonarCloud.
