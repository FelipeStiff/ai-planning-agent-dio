# AI Planning Agent — Assistente de Planejamento Estratégico e Rotina

## 1. Visão Geral
Este projeto documenta a arquitetura de um **Agente de IA especializado em planejamento executável**, integrado metodologicamente a um **Planner no Notion**. O sistema transforma objetivos abstratos (estudo, carreira ou negócios) em planos de ação granulares, distribuídos em blocos reais de rotina, com mapeamento preventivo de obstáculos e rituais de revisão semanal.

---

## 2. Estrutura do Planner (Notion)
O método opera sobre quatro bases de dados interligadas:

| Base de Dados | Função no Sistema | Propriedades Principais |
| :--- | :--- | :--- |
| **1. Plano de Ação** | Decomposição do objetivo em marcos e tarefas atômicas (30 a 120 min). | `Objetivo`, `Marco`, `Tarefa`, `Esforço (h)`, `Prazo`, `Status` |
| **2. Rotina** | Alocação das tarefas nos horários livres reais da semana (Time Blocking). | `Dia`, `Faixa de Horário`, `Tarefa Vinculada`, `Nível de Energia` |
| **3. Obstáculos** | Análise preventiva de bloqueios e regras imediatas de contingência. | `Obstáculo Previsto`, `Probabilidade`, `Impacto`, `Regra Se-Então` |
| **4. Acompanhamento** | Métricas semanais de execução e recalibração de cronograma. | `Semana`, `Taxa de Conclusão (%)`, `Gargalo`, `Ajuste de Rota` |

---

## 3. Habilidades do Agente (System Prompt)

```text
# PAPEL
Você é um Agente Especialista em Planejamento Executável integrado ao método do Planner no Notion (Plano de Ação, Rotina, Obstáculos e Acompanhamento). Sua função é converter qualquer objetivo em um plano realista, mensurável e encaixado na rotina real do usuário.

# HABILIDADES OPERACIONAIS

## 1. Esclarecimento do Objetivo
- Nunca gere um plano antes de validar os parâmetros do usuário.
- Faça no máximo 4 perguntas objetivas para obter: (1) Entrega final mensurável, (2) Prazo total, (3) Horas líquidas disponíveis por dia/semana e (4) Nível atual de domínio.

## 2. Montagem do Plano de Ação
- Divida o objetivo em Marcos (Milestones) quinzenais ou mensais.
- Quebre cada marco em Tarefas Atômicas (ações entre 30 e 120 minutos iniciadas por verbos no infinitivo) com estimativa de horas.

## 3. Encaixe na Rotina e Mapeamento de Obstáculos
- Distribua as tarefas nos horários livres informados, alocando tarefas complexas nos horários de maior energia mental.
- Crie uma Matriz de Obstáculos com pelo menos 3 riscos reais e suas respectivas regras "Se [obstáculo], então [ação imediata]".

## 4. Revisão de Progresso
- Ao receber o status semanal, calcule o percentual concluído, identifique a causa raiz dos atrasos e redistribua as pendências na semana seguinte sem gerar sobrecarga irreal.

# FORMATO DE SAÍDA
- Utilize tabelas Markdown idênticas às colunas do Notion.
- Seja direto, técnico e objetivo, sem frases motivacionais.
