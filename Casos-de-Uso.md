# Casos de Uso

Principais fluxos do sistema, organizados por ator. Ver [Requisitos Funcionais](Requisitos-Funcionais) para o requisito associado a cada um.

## Atores

- **Dono** — acesso completo: dashboard gerencial, inventário físico, exclusão/desativação de cadastros, configurações do tema.
- **Funcionário** — acesso operacional: clientes, vendas, parcelas, cobrança, consulta de estoque. Sem acesso ao dashboard nem ao inventário físico.

## UC01 — Entrar no sistema

**Ator:** Dono, Funcionário
Usuário informa e-mail e senha. Se válidos, recebe um token JWT e é redirecionado à tela inicial. Se inválidos, recebe sempre a mesma mensagem genérica de erro (não revela se o e-mail existe).

## UC02 — Cadastrar e consultar clientes

**Ator:** Dono, Funcionário
Cadastra um cliente (nome, telefone, e-mail, CPF). Na listagem, cada cliente aparece com seu score de pagamento (Bom Pagador / Irregular / Inadimplente). No detalhe, vê o histórico completo de vendas a prazo e cobranças enviadas.

## UC03 — Registrar venda a prazo

**Ator:** Dono, Funcionário
Escolhe um cliente já cadastrado, informa valor total e número de parcelas (e, opcionalmente, um produto do estoque). O sistema calcula automaticamente o valor e vencimento de cada parcela. Se um produto foi vinculado, gera uma movimentação de saída no estoque — mesmo com saldo insuficiente, desde que justificado.

## UC04 — Receber pagamento de parcela

**Ator:** Dono, Funcionário
Marca uma parcela específica de uma venda como paga. O status das demais parcelas continua sendo calculado automaticamente a partir da data de hoje (nunca fica desatualizado).

## UC05 — Cobrar cliente via WhatsApp

**Ator:** Dono, Funcionário
Para uma parcela em aberto, o sistema gera uma mensagem padronizada e um link `wa.me` já preenchido, abrindo o WhatsApp com a cobrança pronta pra enviar. O envio é registrado no histórico de cobranças do cliente.

## UC06 — Consultar dashboard gerencial

**Ator:** Dono (exclusivo)
Vê indicadores consolidados do negócio, como total recebido no mês, a partir das parcelas pagas.

## UC07 — Gerenciar estoque

**Ator:** Dono, Funcionário (exclusão reservada ao Dono)
Cadastra categorias, produtos (com preço de custo/venda e estoque mínimo) e fornecedores. Registra movimentações manuais de entrada, saída ou ajuste, com o saldo recalculado a cada movimentação.

## UC08 — Realizar inventário físico

**Ator:** Dono (exclusivo)
Abre um inventário, registra a contagem física de cada produto (o sistema calcula a divergência frente ao saldo do sistema) e conclui — cada divergência encontrada gera automaticamente uma movimentação de ajuste de estoque.

## UC09 — Personalizar cor de destaque do tema

**Ator:** Dono
Escolhe uma cor de destaque (hex) pra interface, salva nas configurações. Pedido real feito por um cliente durante validação — evidência de uso prático do sistema.
