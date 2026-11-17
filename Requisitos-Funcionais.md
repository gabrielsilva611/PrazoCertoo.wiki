# Requisitos Funcionais

Lista dos requisitos funcionais (RF) e regras de negócio (RN) efetivamente implementados no backend, organizados por módulo. Os números seguem a numeração do RFC do projeto; os trechos entre aspas são extraídos dos comentários do próprio código, que referenciam o RF correspondente.

## Autenticação (RF01–RF03)

| RF | Descrição | Onde |
|----|-----------|------|
| RF01 | Login com e-mail/senha; credenciais inválidas sempre retornam a mesma mensagem genérica (evita enumerar e-mails cadastrados) | `authService.js`, `authMiddleware.js` |
| RF02 | Registro de uma nova conta (perfil Dono, cria seu próprio "negócio") | `authController.registrar` |
| RF03 | Controle de acesso por perfil — rotas sensíveis (ex: dashboard gerencial) são restritas ao Dono | `rbacMiddleware.js` |

**Regras de negócio:** senha com hash bcrypt custo 12 (RNF06); `negocioId` do próprio usuário aponta pra ele mesmo, raiz do isolamento multi-tenant (RN08, RN15).

## Clientes (RF04–RF07)

| RF | Descrição |
|----|-----------|
| RF04 | Cadastro de cliente (nome, telefone, e-mail, CPF, observações) |
| RF05 | Edição e desativação (soft delete — histórico de acordos e cobranças nunca é apagado) |
| RF06 | Detalhe do cliente: score de pagamento, acordos (vendas com parcelas) e cobranças enviadas |
| RF07 | Listagem de clientes ativos do negócio, com score calculado em tempo real |

**Regras de negócio:** desativação é a única forma de remoção, reservada ao Dono (RN04); todo acesso é escopado por `negocioId` (RN08, RN15).

## Vendas e Parcelas (RF08–RF12)

| RF | Descrição |
|----|-----------|
| RF08 | Registro de venda a prazo, com produto opcional vinculado |
| RF09 | Cálculo automático de valor e data de cada parcela (trabalha em centavos pra evitar erro de arredondamento; a última parcela absorve o resto da divisão) |
| RF10 | Integração com o estoque: venda com produto gera movimentação de saída |
| RF11 | Registro de pagamento individual de parcela |
| RF12 | Status da parcela é **derivado**, nunca armazenado (PAGO se paga, ATRASADO se vencida e não paga, senão PENDENTE) — evita ficar desatualizado (RN01) |

**Regras de negócio:** venda só pode ser registrada para cliente já cadastrado no negócio (RN05); saldo de estoque insuficiente não bloqueia a venda, mas exige justificativa (RN10).

## Cobrança via WhatsApp (RF13–RF15)

| RF | Descrição |
|----|-----------|
| RF13 | Geração de mensagem padronizada de cobrança (nome do cliente, valor da parcela, vencimento) |
| RF14 | Link `wa.me` com a mensagem pré-preenchida — sem precisar da API oficial do WhatsApp Business |
| RF15 | Histórico de cobranças enviadas, imutável (RN07) |

## Dashboard (RF16)

| RF | Descrição |
|----|-----------|
| RF16 | Dashboard unificado com indicadores de recebimento do negócio (ex: recebido no mês) |

**Regra de negócio:** apenas o perfil Dono pode visualizar o dashboard gerencial (RN03).

## Estoque (RF20–RF28)

| RF | Descrição |
|----|-----------|
| RF20 | Categorias — agrupamento de produtos por tipo |
| RF21 | Catálogo de produtos, com saldo e capital imobilizado |
| RF22 | Fornecedores — cadastro opcional, vinculado às entradas de estoque |
| RF23–RF25 | Movimentações de estoque: entrada soma ao saldo; saída e ajuste negativo subtraem |
| RF26 | Histórico de movimentações do produto, imutável |
| RF27 | Capital imobilizado (preço de custo × saldo), calculado em tempo real, não persistido |
| RF28 | Inventário físico: abertura, contagem (com divergências) e conclusão — cada divergência gera uma movimentação de ajuste |

**Regras de negócio:** inventário físico só pode ser realizado pelo perfil Dono (RN13); cada divergência de inventário se torna uma movimentação de estoque ao concluir (RN12); desativação de produto/categoria/fornecedor é reservada ao Dono (RN04); todo acesso é escopado por `negocioId` (RN08, RN15).

## Configurações

Personalização da cor de destaque do tema pelo Dono — item fora da numeração original do RFC, adicionado a pedido de um cliente real durante uma sessão de validação (evidência de extensão/PAC VIII).

## Ainda não implementado

O RFC também prevê um módulo de **Relatórios** exportáveis — hoje existe apenas como exemplo de rota comentado em `rbacMiddleware.js`, sem controller, service ou rota real. Fica como próximo módulo a desenvolver.

## Requisitos não-funcionais relevantes

- **RNF02** — suportar 50 usuários concorrentes.
- **RNF06** — senhas com hash bcrypt (custo 12).
- Banco de dados gerenciado (não pode ser arquivo local/SQLite) — usa Postgres gerenciado (Neon).
