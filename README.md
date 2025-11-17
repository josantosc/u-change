# 🔄 Como o Sistema U-Change Funciona

## 📋 Visão Geral

O U-Change é uma plataforma de câmbio P2P (peer-to-peer) que conecta pessoas do Brasil e EUA para trocar BRL (Reais) e USD (Dólares) diretamente, sem intermediários tradicionais.

## 🎯 Fluxos Principais

### 1. Cadastro e Verificação (KYC)

#### Passo a Passo:

1. **Cadastro Inicial**
   - Usuário se registra com: nome, email, telefone, país (BR ou US)
   - Sistema cria automaticamente:
     - Registro na tabela `users` com status `pending`
     - Duas carteiras digitais (BRL e USD) com saldo zero

2. **Verificação KYC (Know Your Customer)**
   - Usuário faz upload de:
     - Foto do documento (frente e verso)
     - Selfie
     - Comprovante de endereço (se exigido pelo parceiro bancário)
   - Status muda para `under_review`
   - Administrador revisa e aprova/rejeita
   - Se aprovado: `kyc_status = 'approved'` e `status = 'active'`
   - Se rejeitado: `kyc_status = 'rejected'` com motivo

3. **Ativação da Conta**
   - Apenas usuários com KYC aprovado podem:
     - Criar pedidos P2P
     - Fazer depósitos
     - Realizar operações de câmbio

---

### 2. Carteira Digital

Cada usuário possui **duas carteiras**:

- **Carteira BRL**: Saldo em Reais (R$)
- **Carteira USD**: Saldo em Dólares (US$)

#### Características:

- **Saldo Total** (`balance`): Dinheiro disponível + congelado
- **Saldo Congelado** (`frozen_balance`): Valores bloqueados em operações P2P
- **Saldo Disponível**: `balance - frozen_balance`

#### Onde está o dinheiro?

- O dinheiro **não fica na conta pessoal** da U-Change
- Fica em **contas de custódia** de parceiros bancários:
  - BRL → Conta no Brasil (parceiro bancário BR)
  - USD → Conta nos EUA (parceiro bancário US)

---

### 3. Operação P2P - Fluxo Completo

#### Exemplo: Maria (BR) quer comprar US$ 500

**Cenário:**
- Maria tem R$ 2.500 na carteira BRL
- Taxa de câmbio: R$ 5,00 = US$ 1,00
- Spread: 2,5%
- Taxa efetiva: R$ 5,125 = US$ 1,00
- Total necessário: R$ 2.562,50

#### Passo 1: Maria cria um pedido de COMPRA

```json
{
  "order_type": "buy",
  "from_currency": "BRL",
  "to_currency": "USD",
  "amount": 500.00
}
```

**O que acontece:**
- Sistema busca taxa de câmbio atual
- Calcula total em BRL: R$ 2.562,50
- Verifica se Maria tem saldo suficiente
- Cria pedido com status `pending`
- Define tempo de expiração (ex: 24 horas)

#### Passo 2: Sistema encontra John (EUA) que quer VENDER

John tem US$ 500 e quer vender por R$.

**O que acontece:**
- Sistema mostra para John: "Maria quer comprar US$ 500"
- John aceita o pedido
- Status muda para `matched`

#### Passo 3: Congelamento de Valores

**Para Maria (compradora):**
- Sistema congela R$ 2.562,50 da carteira BRL
- Cria registro em `frozen_balances`
- Status do pedido: `frozen`

**Para John (vendedor):**
- Sistema congela US$ 500 da carteira USD
- Cria registro em `frozen_balances`
- Status do pedido: `frozen`

#### Passo 4: Pagamento

**Maria (Brasil):**
- Recebe dados bancários do parceiro no Brasil
- Faz transferência de R$ 2.562,50 para a conta indicada
- Faz upload do comprovante de pagamento
- Status: `payment_pending`

**John (EUA):**
- Recebe dados bancários do parceiro nos EUA
- Faz transferência de US$ 500 para a conta indicada
- Faz upload do comprovante de pagamento
- Status: `payment_pending`

#### Passo 5: Confirmação de Pagamento

**Sistema confirma os pagamentos:**
- Verifica comprovantes
- Confirma com parceiros bancários
- Status: `payment_confirmed`

#### Passo 6: Liberação dos Valores

**Quando ambos os pagamentos são confirmados:**

**Para Maria:**
- Desbloqueia R$ 2.562,50 (remove do frozen_balance)
- Adiciona US$ 500 na carteira USD
- Cria transação tipo `p2p_transfer`
- Status do pedido: `completed`

**Para John:**
- Desbloqueia US$ 500 (remove do frozen_balance)
- Adiciona R$ 2.562,50 na carteira BRL (ou credita para saque)
- Cria transação tipo `p2p_transfer`
- Status do pedido: `completed`

---

### 4. Tipos de Transações

#### Depósito
- Usuário envia dinheiro para conta do parceiro bancário
- Após confirmação, saldo é creditado na carteira

#### Saque
- Usuário solicita saque
- Sistema transfere da carteira para conta bancária do usuário

#### Transferência P2P
- Resultado de uma operação de câmbio P2P
- Valores são transferidos entre carteiras

#### Taxa (Fee)
- Taxas cobradas pelo sistema
- Deduzidas do saldo

#### Reembolso (Refund)
- Em caso de cancelamento
- Valores são devolvidos

---

### 5. Taxas de Câmbio

#### Como funciona:

1. **Taxa Base** (`rate`): Taxa de mercado (ex: R$ 5,00 = US$ 1,00)
2. **Spread** (`spread_percentage`): Margem da plataforma (ex: 2,5%)
3. **Taxa Fixa** (`fixed_fee`): Taxa fixa adicional (ex: R$ 0,00)
4. **Taxa Efetiva** (`effective_rate`): Taxa final aplicada

#### Cálculo:

```
Taxa Efetiva = Taxa Base × (1 + Spread%) + Taxa Fixa
```

**Exemplo:**
- Taxa Base: R$ 5,00
- Spread: 2,5%
- Taxa Efetiva: R$ 5,00 × 1,025 = R$ 5,125

---

### 6. Matching de Pedidos

#### Como o sistema encontra matches:

1. **Busca por tipo oposto:**
   - Pedido de COMPRA busca pedidos de VENDA
   - Pedido de VENDA busca pedidos de COMPRA

2. **Critérios de matching:**
   - Mesmas moedas (BRL ↔ USD)
   - Valores compatíveis
   - Status `pending`
   - Não expirado
   - Usuários com KYC aprovado

3. **Priorização:**
   - Melhor taxa de câmbio
   - Maior valor
   - Mais antigo (FIFO)

---

### 7. Estados de um Pedido P2P

```
pending → matched → frozen → payment_pending → payment_confirmed → completed
   ↓
cancelled (a qualquer momento)
   ↓
expired (se passar do tempo limite)
```

- **pending**: Aguardando match
- **matched**: Encontrou parceiro
- **frozen**: Valores congelados
- **payment_pending**: Aguardando pagamento
- **payment_confirmed**: Pagamento confirmado
- **completed**: Operação concluída
- **cancelled**: Cancelado pelo usuário
- **expired**: Expirado (tempo limite)

---

### 8. Segurança e Validações

#### Validações Automáticas:

1. **Ao criar pedido:**
   - ✅ KYC aprovado
   - ✅ Conta ativa
   - ✅ Saldo suficiente

2. **Ao congelar saldo:**
   - ✅ Saldo disponível >= valor necessário
   - ✅ Não permite saldo negativo

3. **Ao completar transação:**
   - ✅ Ambos os pagamentos confirmados
   - ✅ Valores corretos
   - ✅ Transações registradas

#### Row Level Security (RLS):

- Usuários só veem seus próprios dados
- Usuários podem ver pedidos disponíveis para matching
- Tabelas administrativas protegidas

---

## 🔄 Resumo do Fluxo Completo

```
1. Cadastro → 2. KYC → 3. Ativação
                    ↓
4. Depósito → 5. Criar Pedido P2P
                    ↓
6. Matching → 7. Congelar Valores
                    ↓
8. Pagamentos → 9. Confirmação → 10. Liberação → 11. Concluído
```

---

## 📊 Exemplo Prático Completo

### Maria (Brasil) compra US$ 500 de John (EUA)

**Dados:**
- Taxa: R$ 5,125 = US$ 1,00
- Valor: US$ 500
- Total: R$ 2.562,50

**Antes:**
- Maria: BRL R$ 3.000,00 | USD US$ 0,00
- John: BRL R$ 0,00 | USD US$ 1.000,00

**Durante (congelado):**
- Maria: BRL R$ 437,50 disponível | R$ 2.562,50 congelado
- John: USD US$ 500,00 disponível | US$ 500,00 congelado

**Depois:**
- Maria: BRL R$ 437,50 | USD US$ 500,00
- John: BRL R$ 2.562,50 | USD US$ 500,00

---

## 🎯 Próximos Passos para Implementação

1. **Backend/API**: Criar endpoints REST
2. **Matching Engine**: Algoritmo de matching automático
3. **Webhooks**: Integração com parceiros bancários
4. **Notificações**: Alertas em tempo real
5. **Dashboard Admin**: Painel de controle

