# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica (infraestrutura e segurança) e o ciclo assistencial básico de urgência, garantindo a rastreabilidade e a conformidade exigidas.

---

### Sprint 1: Fundação, Segurança e Infraestrutura (Semanas 1-2)
*Objetivo: Estabelecer o ambiente de desenvolvimento, autenticação e trilha de auditoria.*

1. **US01 - Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Utilizador autentica-se com credenciais únicas.
     - O sistema bloqueia acesso a módulos baseando-se no perfil (Médico, Enfermeiro, Admin).
     - Tentativas de acesso não autorizado são registadas em log.

2. **US02 - Implementação da Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Toda operação de escrita (Criação/Edição) regista: `user_id`, `timestamp`, `tabela`, `valor_anterior`, `valor_novo` e `IP`.
     - Logs são imutáveis e armazenados em formato JSON.

3. **US03 - Configuração de Observabilidade (Prometheus + Grafana)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Dashboard exibe latência de APIs e consumo de recursos (CPU/RAM).
     - Alertas configurados para indisponibilidade de serviços críticos.

---

### Sprint 2: Ciclo Assistencial - Urgência (Semanas 3-5)
*Objetivo: Implementar o fluxo de atendimento de urgência, desde a admissão até o desfecho.*

4. **US04 - Admissão de Paciente (Urgência)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Permitir registo de paciente com dados completos ou ficha provisória ("Desconhecido").
     - O sistema gera um número de episódio único.

5. **US05 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Enfermeiro regista sinais vitais e queixa principal.
     - O sistema atribui automaticamente a cor de prioridade baseada no protocolo.
     - Paciente é movido para a fila de espera médica conforme prioridade.

6. **US06 - Atendimento Médico e Prescrição**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico visualiza histórico de triagem.
     - Médico regista evolução clínica e prescreve medicação.
     - Prescrição bloqueia a administração de fármacos sem assinatura digital do médico.

---

### Sprint 3: Execução Assistencial e Gestão de Leitos (Semanas 6-8)
*Objetivo: Fechar o ciclo de execução e garantir a higienização dos recursos.*

7. **US07 - Administração de Medicação (Enfermagem)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Enfermeiro visualiza prescrições ativas.
     - Sistema impede administração de medicação sem prescrição médica válida.
     - Registo de administração baixa automaticamente o stock do setor.

8. **US08 - Gestão de Leitos e Higienização**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Enfermeiro-Chefe altera estado do leito: `Livre`, `Ocupado`, `Em Higienização`.
     - Sistema impede alocação de paciente em leito com estado `Em Higienização`.
     - Alerta automático enviado para equipa de limpeza ao registar `Alta`.

9. **US09 - Desfecho de Episódio (Alta/Internamento)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico regista `Alta Clínica` ou `Internamento`.
     - Sistema bloqueia novas prescrições após `Alta`.
     - Geração de resumo de alta em PDF.

---

### Resumo do Backlog (Versão 0.1)

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| US01 | Autenticação e RBAC | Alta | 1 |
| US02 | Trilha de Auditoria | Alta | 1 |
| US03 | Observabilidade | Média | 1 |
| US04 | Admissão de Paciente | Alta | 2 |
| US05 | Triagem de Risco | Alta | 2 |
| US06 | Atendimento Médico | Alta | 2 |
| US07 | Administração de Medicação | Alta | 3 |
| US08 | Gestão de Leitos | Média | 3 |
| US09 | Desfecho de Episódio | Alta | 3 |

**Notas de Scrum Master:**
*   **Critérios de Aceitação:** Todos os itens acima devem ser validados por testes unitários e de integração antes da passagem para o ambiente de homologação.
*   **Comunicação:** Reuniões diárias (Daily) focadas em impedimentos de integração entre os módulos de Enfermagem e Farmácia.
*   **Qualidade:** A segregação de funções (SoD) será verificada em cada US de fluxo assistencial.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo as diretrizes de arquitetura híbrida e modular.

---

### 1. Stack Tecnológica Recomendada
A stack foi escolhida pela robustez em ambientes de missão crítica (saúde pública):

*   **Backend:** Java 21 + Spring Boot (Modular Monolith).
*   **Frontend:** Angular (TypeScript) para interfaces complexas e formulários clínicos.
*   **Banco de Dados Relacional (Core):** **Supabase (PostgreSQL)** para garantir ACID, integridade de prontuários e auditoria.
*   **Banco de Dados NoSQL (Logs/Eventos):** **MongoDB Atlas** para logs de auditoria, telemetria e dados não estruturados (ex: resultados de exames complexos).
*   **Cache/Mensageria:** Redis (Sessões/Rate Limiting) + RabbitMQ (Eventos de domínio).
*   **Infraestrutura:** Docker + Kubernetes (Orquestração).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura organiza-se para garantir que a lógica de negócio esteja isolada da persistência e da interface.

#### A. Camada de Apresentação (Frontend)
*   **Angular:** Utiliza *Reactive Forms* para validação clínica e *Interceptors* para gestão de tokens JWT e tratamento de erros globais.
*   **Comunicação:** Consumo de APIs RESTful com versionamento (v1/api).

#### B. Camada de Aplicação (Backend - Módulos)
Cada módulo é um pacote Spring independente (Bounded Contexts):
*   **Módulo Clínico:** Urgência, Internamento, Bloco.
*   **Módulo de Apoio:** MDT, Farmácia, Esterilização.
*   **Módulo Administrativo:** RH, Financeiro, Compras.
*   **Módulo de Governação:** Auditoria, Jurídico, Ética.

#### C. Camada de Domínio e Regras
*   **Máquinas de Estado:** Implementadas via *Spring State Machine* para garantir que um paciente não salte etapas (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
*   **Serviços de Domínio:** Onde residem as regras de negócio complexas (ex: validação de interações medicamentosas).

#### D. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):** Tabelas transacionais (Pacientes, Prescrições, Escalas, Movimentações de Stock).
*   **MongoDB:** Coleções de logs de auditoria (quem acedeu a quê), logs de erro e documentos clínicos dinâmicos (JSONB).

---

### 3. Limites e Segregação de Funções (SoD)

Para garantir a segurança e conformidade exigidas:

1.  **Isolamento de Contexto:** O módulo financeiro não tem acesso direto às tabelas de prontuário clínico. A comunicação ocorre via **Eventos de Domínio** (ex: `AltaMedicaRegistada` -> `Financeiro:IniciarFaturacao`).
2.  **Audit Trail Imutável:** Qualquer escrita no PostgreSQL dispara um evento assíncrono (via *Transactional Outbox*) que grava o estado anterior/novo no **MongoDB**.
3.  **Segurança (RBAC/ABAC):** O Spring Security atua como *gatekeeper*. O acesso a dados sensíveis (ex: prontuário) requer um *claim* de perfil clínico, enquanto o acesso a compras requer um *claim* de perfil administrativo.

---

### 4. Fluxo de Dados e Eventos (Exemplo: Alta Hospitalar)

1.  **Ação:** Médico regista `Alta Clínica` no módulo de Internamento.
2.  **Transação:** O PostgreSQL atualiza o estado do paciente (ACID).
3.  **Evento:** O sistema publica o evento `AltaMedicaRegistada` no **RabbitMQ**.
4.  **Consumidores:**
    *   **Módulo de Higienização:** Cria tarefa de limpeza para o leito.
    *   **Módulo de Faturação:** Inicia o processo de alta administrativa.
    *   **Módulo de Auditoria:** Regista a ação no MongoDB para fins de conformidade.

---

### 5. Verificação de Conformidade
*   **Escalabilidade:** A arquitetura *Stateless* permite escalar instâncias do backend conforme a carga de utilizadores.
*   **Manutenção:** A separação por módulos permite que a equipa de TI atualize o módulo de "Farmácia" sem impactar o módulo de "Urgência".
*   **Performance:** Consultas pesadas de BI são direcionadas para uma réplica de leitura do PostgreSQL, preservando a performance do atendimento clínico.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A organização do projeto seguirá o padrão de domínios para garantir o desacoplamento:

```text
/src
  /modules
    /urgencia        # Triagem, Admissão, Fluxo de Manchester
    /internamento    # Gestão de Leitos, Prescrição, Alta
    /mdt             # Laboratório, Imagiologia, Farmácia
    /administrativo  # RH, Compras, Financeiro, Logística
    /governanca      # Auditoria, Pareceres Jurídicos, Ética
  /shared
    /infrastructure  # RabbitMQ, PostgreSQL, Redis, Logging
    /security        # RBAC/ABAC, JWT, Audit Trail Interceptors
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer a infraestrutura de autenticação e auditoria.
*   **Tarefas:**
    *   Configuração do PostgreSQL com *Row Level Security* (RLS) para isolamento de dados por unidade.
    *   Implementação do *Audit Trail Interceptor*: Middleware global para registar toda a mutação de dados (quem, quando, o quê).
    *   Configuração do RBAC (Role-Based Access Control) baseado na matriz de permissões.

#### Fase 2: Ciclo Assistencial - Core Clínico (Sprint 3-6)
*   **Objetivo:** Implementar a jornada do paciente (Urgência e Internamento).
*   **Tarefas:**
    *   Máquina de Estado para o Paciente: `ADMITIDO` $\rightarrow$ `TRIAGEM` $\rightarrow$ `ATENDIMENTO` $\rightarrow$ `ALTA`.
    *   Módulo de Prescrição Médica: Validação de dose e interação medicamentosa (integração com MDT).
    *   Gestão de Leitos: Bloqueio de ocupação e gatilho de "Higienização Terminal".

#### Fase 3: Ciclo de Suporte e Logística (Sprint 7-9)
*   **Objetivo:** Automatizar o fluxo de aprovações e compras.
*   **Tarefas:**
    *   Workflow de Requisição: Implementação de *Transactional Outbox* para garantir que a baixa no stock ocorra apenas se a requisição for validada.
    *   Alçadas de Aprovação: Motor de regras para validar compras conforme valor e centro de custo.

#### Fase 4: Governação e Observabilidade (Sprint 10+)
*   **Objetivo:** Auditoria, BI e monitorização.
*   **Tarefas:**
    *   Dashboard de KPIs (Superset): Tempo de espera, taxa de ocupação, rotura de stock.
    *   Implementação do modo "Break-the-Glass": Registo de acesso de emergência com alerta automático à Auditoria.

---

### 3. Responsabilidades Técnicas por Módulo

| Módulo | Responsável (Backend) | Regra Crítica |
| :--- | :--- | :--- |
| **Urgência/Clínico** | Dev Senior (Python/FastAPI) | Integridade da Prescrição e Triagem |
| **Administrativo** | Dev Senior (Node.js/NestJS) | Segregação de Funções (SoD) |
| **Infra/Auditoria** | Dev DevOps | Imutabilidade dos Logs de Auditoria |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência na Alocação de Leitos:**
    *   *Risco:* Dois médicos alocarem o mesmo leito simultaneamente.
    *   *Mitigação:* Uso de transações `SELECT FOR UPDATE` no PostgreSQL e *Optimistic Locking* na aplicação.
2.  **Performance em Consultas de Auditoria:**
    *   *Risco:* Tabelas de auditoria crescerem exponencialmente.
    *   *Mitigação:* Particionamento de tabelas por data (mensal/anual) no PostgreSQL.
3.  **Falha na Comunicação Assíncrona:**
    *   *Risco:* Perda de mensagens entre módulos (ex: alta médica não disparar higienização).
    *   *Mitigação:* Implementação do padrão *Transactional Outbox* para garantir que o evento seja persistido no banco antes de ser enviado ao RabbitMQ.
4.  **Acesso Indevido (Segurança):**
    *   *Risco:* Quebra da segregação de funções.
    *   *Mitigação:* Validação de permissões em duas camadas: *Middleware* de API (RBAC) e *Constraint* de Banco de Dados (ABAC).

---

### 5. Critérios de Verificação (Definition of Done)
*   **Audit Trail:** Cada `POST/PUT/DELETE` gera um registo imutável.
*   **SoD:** O utilizador que cria a requisição de compra não consegue autorizar o pagamento.
*   **Observabilidade:** Logs estruturados em JSON com `correlation_id` em todos os fluxos inter-módulos.
*   **Disponibilidade:** Healthchecks configurados para Redis, RabbitMQ e PostgreSQL.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA) do Sistema de Gestão Hospitalar (HIS), apresento o plano de testes estruturado para garantir a integridade, segurança e conformidade do sistema.

---

### 1. Testes Unitários (Nível de Código)
Focados na lógica de negócio isolada (ex: cálculos de dosagem, validação de estados de máquinas, regras de RBAC).

*   **Comandos de Execução:**
    *   `mvn test` (Java/Spring) ou `npm run test` (Node/NestJS).
*   **Critérios de Aceitação:**
    *   Cobertura de código mínima de 80% (Branch Coverage).
    *   Zero falhas em lógica de transição de estados (ex: `AGUARDANDO_TRIAGEM` não pode transitar diretamente para `ALTA_MEDICA`).
    *   Validação de exceções: O sistema deve lançar erro ao tentar prescrever medicamento sem médico autenticado.

### 2. Testes de Integração (Nível de Módulos)
Focados na comunicação entre componentes (ex: API para Banco de Dados, Mensageria, Autenticação).

*   **Cenários Críticos:**
    *   **Fluxo de Prescrição:** Verificar se a prescrição médica dispara a baixa automática no stock da Farmácia (via RabbitMQ/Kafka).
    *   **Audit Trail:** Validar se cada `UPDATE` na tabela de `Prontuário` gera obrigatoriamente um registo na tabela de `AuditLog` com o `user_id` correto.
    *   **RBAC/ABAC:** Testar se um utilizador com perfil "Enfermeiro" recebe erro `403 Forbidden` ao tentar aceder a módulos de "Finanças".
*   **Critérios de Aceitação:**
    *   Consistência ACID garantida pelo PostgreSQL em transações de alocação de leitos.
    *   Latência de resposta em chamadas de API de consulta de pacientes inferior a 200ms.

### 3. Testes de Aceitação (Critérios do Scrum Master)
Validação das jornadas de negócio conforme a especificação funcional.

*   **Cenários de Validação (User Acceptance Testing - UAT):**
    *   **Caso de Emergência (Break-the-Glass):** O sistema permite acesso a prontuário restrito mediante justificação obrigatória e dispara alerta para a Auditoria Interna?
    *   **Fluxo de Alta:** O sistema bloqueia a `Alta Administrativa` se o médico não tiver registado a `Alta Clínica`?
    *   **Segregação de Funções (SoD):** O utilizador que solicita a compra é impedido pelo sistema de aprovar o pagamento?
*   **Critérios de Aceitação:**
    *   Conformidade total com a "Matriz de Permissões" (Seção 7 do documento de especificação).
    *   Interface de triagem (Manchester) deve exibir cores de prioridade conforme o protocolo definido.
    *   O sistema deve impedir a alocação de pacientes em leitos com estado `AGUARDANDO_HIGIENIZACAO`.

### 4. Reporte de Bugs e Falhas
O processo de reporte seguirá o padrão abaixo para garantir a rastreabilidade:

1.  **Identificação:** Título do bug, severidade (Crítico/Alto/Médio/Baixo), módulo afetado.
2.  **Passos para Reprodução:** Listagem sequencial de ações.
3.  **Resultado Esperado:** O que deveria acontecer segundo a especificação.
4.  **Resultado Obtido:** O que aconteceu (com logs ou prints).
5.  **Ambiente:** Versão do sistema e perfil utilizado.

---

**Nota de QA:** A execução destes testes é pré-requisito obrigatório para qualquer *merge* na branch `main` ou *deploy* em ambiente de homologação. O Scrum Master deve validar os resultados dos testes de aceitação antes da entrega final de cada sprint.

---
