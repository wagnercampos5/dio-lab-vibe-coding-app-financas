# FinPilot AI — Organização de Finanças Pessoais com Vibe Coding

Projeto desenvolvido para o desafio **Criando um APP de Organização de Finanças Pessoais com Vibe Coding** do bootcamp **Santander - Construa seu primeiro App com IA** (DIO). O objetivo é estruturar o conceito de produto, o **PRD (Product Requirement Document)**, a arquitetura de agentes inteligentes e os fluxos de interface por meio de engenharia de prompts colaborativa com IA.

---

## 1. Resumo do Conceito do App

* **Nome do Produto:** FinPilot AI
* **Proposta de Valor:** Colocar a organização financeira pessoal no "piloto automático inteligente" por meio de um assistente conversacional que entende linguagem natural e atua proativamente na economia de dinheiro.
* **Problema Resolvido:** A maioria das pessoas abandona planilhas e aplicativos financeiros tradicionais porque o registro manual de transações é repetitivo e os gráficos estáticos apenas mostram o passado, sem orientar *o que fazer* para atingir objetivos financeiros.
* **Público-Alvo:** Profissionais e estudantes que buscam clareza financeira rápida no dia a dia sem precisar preencher formulários extensos.

### Pilares Funcionais do MVP
1. **Registro Conversacional (*Chat-to-Ledger*):** O usuário digita frases naturais (ex: *"Gastei 85 reais no mercado hoje no débito"*) e o agente extrai automaticamente valor, tipo (Receita/Despesa), categoria, data e método de pagamento em um cartão editável de confirmação.
2. **Dashboard de Clareza Financeira:** Visão consolidada com Saldo Atual, Receitas, Despesas, Taxa de Economia (%), gráfico por categoria e histórico filtrável.
3. **Agente Consultor de Economia (*AI Insights*):** Analisa o comportamento recente de gastos e entrega até 3 recomendações práticas e numéricas para cortar excessos.
4. **Planejador de Metas Financeiras:** Cálculo determinístico de aporte semanal necessário para atingir objetivos (ex: Reserva de Emergência), com avaliação de viabilidade feita pela IA com base na sobra média mensal.

---

## 2. Prompt Final (PRD) Utilizado com a IA

Abaixo está o **Product Requirement Document (PRD)** estruturado utilizado no **Modo Plan** do **Lovable** para conceber o escopo, o fluxo de navegação, o design system e a arquitetura multi-agentes da aplicação:

```markdown
Atue como um Product Manager Sênior e Arquiteto de Software especializado em Vibe Coding. Crie o plano estrutural completo (PRD, arquitetura de agentes de IA e fluxo de telas) para o MVP do **FinPilot AI**, um aplicativo web de organização de finanças pessoais guiado por Inteligência Artificial.

### 1. Visão Geral do Produto
- **Problema:** Pessoas comuns abandonam planilhas e apps financeiros tradicionais porque o registro manual de cada gasto é cansativo e os gráficos estáticos não dizem *o que fazer* para economizar dinheiro.
- **Solução:** Um assistente financeiro conversacional que permite registrar receitas e despesas em linguagem natural (ex: *"Gastei 85 reais no mercado hoje no débito"*), categoriza automaticamente os lançamentos e utiliza agentes de IA para criar planos personalizados de economia.

### 2. Funcionalidades Principais do MVP
1. **Registro Conversacional (Chat-to-Ledger):** Campo de texto inteligente onde o usuário digita frases soltas e a IA extrai valor, data, categoria (Alimentação, Moradia, Lazer, Transporte, Saúde) e tipo (Receita/Despesa).
2. **Dashboard de Clareza Financeira:**
   - Cards superiores com Saldo Atual, Total de Receitas, Total de Despesas e Taxa de Economia (%).
   - Gráfico de distribuição de gastos por categoria.
   - Lista de transações recentes com filtros rápidos.
3. **Agente Consultor de Economia (AI Insights):**
   - Um painel lateral ou card interativo que analisa o padrão de gastos do mês e sugere cortes práticos (ex: *"Você gastou 30% a mais com delivery esta semana; reduzir 2 pedidos gera R$ 180/mês para sua meta"*).
4. **Metas Financeiras Inteligentes:** Criação de objetivos (ex: Reserva de Emergência) com barra de progresso visual e cálculo automático de quanto poupar por semana.

### 3. Requisitos de Interface e Stack
- **Design System:** `shadcn/ui` com Tailwind CSS, paleta limpa e confiável (Fundo Slate 50, destaques em Emerald para receitas/metas e Rose/Amber para alertas de orçamento).
- **Entregável esperado nesta etapa:** Apresente o **Plano de MVP**, o **Fluxo de Telas** (Onboarding → Dashboard → Chat de Lançamento → Painel de Metas), a **Estrutura de Dados** e o comportamento dos **Agentes de IA**.
```

---

## 3. Evidências das Interações com a IA (Lovable — Modo Plan)

### 1. Envio do PRD Estruturado (Prompt Final)
![Prompt Final FinPilot AI]<img width="1364" height="1441" alt="vc1" src="https://github.com/user-attachments/assets/3139e41b-16bc-4a98-85e4-53edd545f90b" />

### 2. Plano de MVP, Fluxo de Telas, Arquitetura de Agentes e Banco de Dados Gerados
![Plano de MVP FinPilot AI]<img width="949" height="3150" alt="vc2" src="https://github.com/user-attachments/assets/04228790-1043-41fd-a7b9-c137b2e70ed4" />

---

## 4. Reflexão sobre o Processo de Vibe Coding

* **Pensamento de Produto antes do Código:** O maior aprendizado neste desafio foi perceber que, no *Vibe Coding*, a qualidade do resultado técnico depende diretamente da clareza do **PRD**. Estruturar o problema, definir o que entra e o que fica fora do MVP e especificar regras de negócio evita retrabalho e consumo desnecessário de créditos.
* **Especialização de Agentes:** Ao dividir a inteligência do app em agentes com responsabilidades bem definidas (*Agente Lançador* para extração estruturada via *tool calling*, *Agente Consultor* para insights financeiros e *Planejador Determinístico* para cálculo de metas), a solução ganha previsibilidade e evita alucinações em cálculos matemáticos[cite: 32].
* **Validação Arquitetural Ágil:** Utilizar o modo de planejamento antes da geração de código permite validar rotas, esquema de banco de dados (com políticas de segurança por usuário) e experiência mobile/desktop em minutos, transformando uma ideia abstrata em uma especificação pronta para desenvolvimento[cite: 32].
