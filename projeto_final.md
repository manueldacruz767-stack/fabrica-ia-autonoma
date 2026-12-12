# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Mínimo Produto Viável)** para o Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação de segurança (RBAC), a jornada clínica básica (Urgência) e a infraestrutura de auditoria.

---

### Sprint 1: Fundação, Segurança e Auditoria (Duração: 2 semanas)
*Objetivo: Estabelecer o ambiente de desenvolvimento, autenticação e trilha de auditoria.*

1. **US01 - Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - O sistema deve validar utilizadores via JWT.
     - Implementar perfis: Médico, Enfermeiro, Rececionista e Administrador.
     - Acesso negado a endpoints se o perfil não possuir a permissão necessária.
2. **US02 - Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Interceptor global que regista: `utilizador_id`, `acao`, `timestamp`, `ip_origem` e `dados_alterados`.
     - Logs armazenados em tabela imutável no PostgreSQL.
3. **US03 - Configuração de Infraestrutura (CI/CD e Observabilidade)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Pipeline no GitHub Actions funcional com testes unitários.
     - Prometheus e Grafana configurados para monitorizar saúde da API.

---

### Sprint 2: Jornada Clínica de Urgência (Duração: 2 semanas)
*Objetivo: Permitir o fluxo básico de um paciente na Urgência.*

4. **US04 - Admissão e Triagem de Urgência**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Rececionista cria episódio de urgência (ficha provisória permitida).
     - Enfermeiro regista sinais vitais e classifica risco (Manchester).
     - O sistema gera automaticamente a prioridade na fila de espera.
5. **US05 - Atendimento Médico e Prescrição**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico visualiza fila de espera por prioridade.
     - Médico regista anamnese e prescreve medicação.
     - A prescrição é validada contra o perfil de utilizador (apenas Médico pode prescrever).

---

### Sprint 3: Execução Assistencial e Desfecho (Duração: 2 semanas)
*Objetivo: Fechar o ciclo de atendimento e garantir a integridade dos dados.*

6. **US06 - Administração de Medicação (Enfermagem)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Enfermeiro visualiza prescrições ativas.
     - Registo de administração de fármaco com baixa automática no stock do setor.
     - Bloqueio de administração sem prescrição médica ativa.
7. **US07 - Desfecho do Episódio (Alta/Internamento)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico regista o desfecho (Alta ou Internamento).
     - Se Internamento, o sistema abre o módulo de gestão de leitos.
     - Se Alta, gera sumário de alta e receita externa.

---

### Sprint 4: Gestão de Ativos e Logística (Duração: 2 semanas)
*Objetivo: Suporte administrativo básico para a operação clínica.*

8. **US08 - Gestão de Leitos e Higienização**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Alteração de estado do leito: `Livre` -> `Ocupado` -> `Em Higienização`.
     - Alerta automático para equipa de limpeza ao registar alta.
9. **US09 - Requisição Interna de Stock**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Enfermeiro-Chefe solicita reposição de stock.
     - Aprovação técnica pela Direção de Enfermagem se houver rutura.

---

### Notas para a Equipa de Desenvolvimento
*   **Segregação de Funções (SoD):** Em todas as US, garantir que o utilizador que solicita não é o mesmo que aprova (ex: Médico prescreve, Enfermeiro administra, Farmacêutico valida).
*   **Máquina de Estados:** Utilizar a biblioteca de *State Machine* recomendada na arquitetura para garantir que um paciente não salta etapas (ex: não pode haver alta sem triagem).
*   **Comunicação:** Utilizar o RabbitMQ para disparar eventos de `AltaMedicaRegistada` para o módulo de `HigienizacaoLeito`.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar Pública (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo as diretrizes de arquitetura híbrida e modular.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java para o core transacional e a flexibilidade do PostgreSQL para a consistência clínica.

*   **Backend:** **Java 21 + Spring Boot 3.x** (Arquitetura de Monólito Modular).
*   **Banco de Dados Relacional (Core):** **Supabase (PostgreSQL)**. Foco total em ACID, integridade referencial e *Row Level Security* (RLS) para proteção de dados sensíveis.
*   **Banco NoSQL/Logs:** **MongoDB Atlas**. Armazenamento de logs de auditoria, sinais vitais em alta frequência e documentos clínicos semiestruturados (JSONB/BSON).
*   **Cache e Mensageria:** **Redis** (sessões, filas rápidas e cache de permissões) + **RabbitMQ** (comunicação assíncrona entre módulos).
*   **Frontend:** **Angular 17+** (TypeScript). Ideal para a complexidade dos formulários clínicos e gestão de estados.
*   **Infraestrutura:** **Docker + Kubernetes** (orquestração) e **GitHub Actions** (CI/CD).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura lógica é dividida em domínios independentes (*Bounded Contexts*) que comunicam via eventos, garantindo que o sistema não se torne um "big ball of mud".

#### A. Camada de Apresentação (Interface)
*   **Angular SPA:** Componentes desacoplados por módulo (Urgência, Internamento, Administrativo).
*   **Segurança:** JWT com *Refresh Tokens* armazenados em HttpOnly Cookies.

#### B. Camada de Aplicação (API Gateway / Orquestração)
*   **Spring Security:** Implementa RBAC/ABAC conforme a matriz de permissões definida.
*   **API REST/GraphQL:** Exposição de serviços para o front-end com validação rigorosa de DTOs.

#### C. Camada de Domínio (Core Business Logic)
*   **Módulos Independentes:**
    *   `Clinical-Core`: Triagem, Prontuário, Prescrição.
    *   `Logistics-Core`: Stock, Farmácia, Compras.
    *   `Admin-Core`: RH, Financeiro, Governação.
*   **Máquinas de Estado:** Implementadas via *Spring State Machine* para garantir que um leito não seja ocupado sem higienização ou um paciente não receba alta sem validação médica.

#### D. Camada de Persistência (Data Access)
*   **PostgreSQL (Supabase):** Tabelas transacionais (Pacientes, Episódios, Prescrições, Escalas).
*   **MongoDB:** Coleções de auditoria (`AuditTrail`) e logs de sistema.
*   **Transactional Outbox Pattern:** Garante que eventos (ex: `AltaMedicaRegistada`) sejam persistidos no banco relacional e publicados no RabbitMQ atomicamente.

---

### 3. Limites e Regras de Segurança (SoD)

Para garantir a **Segregação de Funções (SoD)** e a **Auditoria Imutável**:

1.  **Isolamento de Dados:** O acesso aos dados clínicos é restrito via *Row Level Security* (RLS) do PostgreSQL, garantindo que perfis administrativos não visualizem prontuários sem autorização de auditoria.
2.  **Trilha de Auditoria:** Qualquer alteração em tabelas críticas (ex: `Prescricoes`, `Stocks`, `Pagamentos`) dispara um *Database Trigger* que envia o estado anterior e posterior para o **MongoDB**.
3.  **Break-the-Glass:** Endpoint específico no Spring Security que permite acesso emergencial, registando automaticamente o ID do utilizador, a justificativa e disparando um alerta síncrono para a Auditoria Interna.

---

### 4. Fluxo de Comunicação entre Componentes

1.  **Requisição:** O utilizador (ex: Médico) acede ao módulo de Urgência.
2.  **Validação:** O Spring Security verifica o perfil (RBAC) e o contexto (ABAC).
3.  **Persistência:** O serviço de `PrescricaoService` grava no PostgreSQL.
4.  **Evento:** O *Outbox Pattern* captura a transação e publica o evento `MedicacaoPrescrita` no RabbitMQ.
5.  **Reação:** O módulo de `Farmacia` consome o evento e reserva o stock automaticamente.
6.  **Observabilidade:** O Prometheus monitoriza a latência desta transação e o Grafana exibe o tempo médio de atendimento em tempo real.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de domínios para garantir o desacoplamento:

```text
/src
  /modules
    /urgencia        # Fluxo de triagem e atendimento agudo
    /internamento    # Gestão de leitos, cirurgias e enfermaria
    /mdt             # Laboratório, Imagiologia, Farmácia
    /administrativo  # RH, Financeiro, Compras, Logística
    /governanca      # Auditoria, Jurídico, Ética
  /shared
    /infrastructure  # RabbitMQ, Redis, PostgreSQL, Logging
    /security        # RBAC/ABAC, JWT, Audit Trail
    /utils           # Máquinas de estado, validadores
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
* **Objetivo:** Estabelecer a base transacional e o controlo de acesso.
* **Ficheiros:** `auth.service.ts`, `rbac.middleware.ts`, `audit.interceptor.ts`.
* **Responsabilidade:** Equipa de Backend (Core).
* **Entregáveis:** Sistema de autenticação, definição de perfis (RBAC) e o *Audit Trail* (tabela imutável de logs).

#### Fase 2: Módulo de Urgência e Triagem (Sprint 3-4)
* **Objetivo:** Implementar o fluxo crítico de atendimento.
* **Ficheiros:** `triage.controller.ts`, `patient.state.machine.ts`.
* **Responsabilidade:** Equipa de Backend (Clínico) + Frontend (Angular).
* **Entregáveis:** Registo de paciente, triagem de Manchester e máquina de estados do episódio.

#### Fase 3: Gestão de Internamento e MDT (Sprint 5-7)
* **Objetivo:** Gestão de recursos físicos e prescrição.
* **Ficheiros:** `bed.management.service.ts`, `prescription.service.ts`.
* **Responsabilidade:** Equipa de Backend (Clínico).
* **Entregáveis:** Alocação de leitos (com bloqueio de "leito sujo"), prescrição médica e integração com o módulo de farmácia.

#### Fase 4: Módulo Administrativo e Financeiro (Sprint 8-10)
* **Objetivo:** Fluxos de suporte e aprovação (Alçadas).
* **Ficheiros:** `procurement.workflow.ts`, `budget.approval.service.ts`.
* **Responsabilidade:** Equipa de Backend (Administrativo).
* **Entregáveis:** Workflow de compras com validação de alçadas e segregação de funções (SoD).

---

### 3. Matriz de Responsabilidades (RACI)

| Atividade | Direção Clínica | Direção Admin | TI / Dev | Auditoria |
| :--- | :---: | :---: | :---: | :---: |
| Definição de Regras Clínicas | R | - | I | A |
| Aprovação de Orçamentos | I | R | - | A |
| Implementação de SoD | - | A | R | I |
| Monitorização de Logs | I | I | R | A |

*(R: Responsável, A: Aprovador, I: Informado)*

---

### 4. Riscos Técnicos e Mitigação

1. **Risco: Concorrência na Alocação de Leitos**
   * *Mitigação:* Utilizar transações ACID do PostgreSQL com bloqueio de registo (`SELECT FOR UPDATE`) para evitar alocação dupla de camas.
2. **Risco: Performance em Relatórios de Auditoria**
   * *Mitigação:* Implementar particionamento de tabelas por data no PostgreSQL para a tabela de `audit_trail` e utilizar uma réplica de leitura para BI (Apache Superset).
3. **Risco: Falha na Comunicação Assíncrona (Eventos)**
   * *Mitigação:* Implementar o padrão **Transactional Outbox**. O evento é gravado na mesma transação que a alteração de estado, garantindo que o RabbitMQ só processe o evento após a persistência bem-sucedida.
4. **Risco: Acesso Indevido (Privilégios)**
   * *Mitigação:* Auditoria de "Break-the-Glass" ativada por padrão para qualquer acesso a prontuários fora do contexto direto do paciente, disparando alertas imediatos para a Auditoria Interna.

---

### 5. Verificação de Qualidade
* **Testes Unitários:** Obrigatórios para a `State Machine` de cada módulo.
* **Testes de Integração:** Validação dos fluxos de aprovação (ex: Requisição -> Aprovação -> Baixa no Stock).
* **Observabilidade:** Logs estruturados em JSON com `correlation_id` para rastreio ponta-a-ponta de cada requisição de paciente.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como Agente de Garantia de Qualidade (QA), apresento o plano estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade dos dados e na conformidade com os fluxos críticos definidos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot/Node.js)
*Objetivo: Validar a lógica de negócio isolada (serviços e entidades).*

*   **Comandos de Execução:**
    *   `mvn test` (Java) ou `npm test` (Node.js) focando em `src/test/unit`.
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 85%.
    *   **Máquinas de Estado:** Validar transições (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`). Testar cenários de transições inválidas (deve lançar `IllegalStateException`).
    *   **Regras de Negócio:** Validar cálculos de prioridade (Triagem de Manchester) e validação de prescrições (ex: impedir doses fora dos limites terapêuticos).

### 2. Plano de Testes de Integração
*Objetivo: Validar a comunicação entre módulos e persistência (PostgreSQL/RabbitMQ/Redis).*

*   **Comandos de Execução:**
    *   `mvn verify -Pintegration-tests` ou `npm run test:integration`.
*   **Critérios de Conclusão:**
    *   **Persistência:** Verificar se o *Audit Trail* regista automaticamente o `user_id` e `timestamp` em cada operação de escrita.
    *   **Mensageria:** Simular `AltaMedicaRegistada` e verificar se o evento dispara a notificação para o módulo de `HigienizacaoLeito` via RabbitMQ.
    *   **Segurança (RBAC):** Tentar aceder a endpoints de `Direção Geral` com perfil `Médico` (deve retornar HTTP 403 Forbidden).

### 3. Plano de Testes de Aceitação (Scrum Master)
*Objetivo: Validar se o software cumpre os fluxos operacionais do hospital.*

*   **Cenários Críticos (Critérios de Aceitação):**
    1.  **Fluxo de Emergência:** O sistema deve permitir a abertura de ficha de "Paciente Desconhecido" e garantir que, após a triagem, o médico tenha acesso imediato aos sinais vitais.
    2.  **Segregação de Funções (SoD):** O utilizador que solicita a compra de um medicamento não pode ser o mesmo que aprova o empenho financeiro.
    3.  **Break-the-Glass:** Simular acesso de emergência a prontuário restrito; validar se o log de auditoria gera o alerta para a Auditoria Interna.
    4.  **Bloqueios de Fluxo:** Tentar alocar um paciente num leito com estado `AGUARDANDO_HIGIENIZACAO` (deve ser bloqueado pelo sistema).

---

### 4. Checklist de Reporte de Bugs
Qualquer falha detetada deve ser reportada seguindo o padrão:
1.  **ID do Fluxo:** (ex: Fluxo A - Urgência).
2.  **Passo a Passo:** Descrição da sequência de ações.
3.  **Comportamento Esperado:** Conforme a especificação funcional.
4.  **Comportamento Atual:** O erro observado (incluir `correlation_id` do log JSON).
5.  **Severidade:** (Crítica, Alta, Média, Baixa).

### 5. Critérios de Conclusão (Definition of Done - DoD)
*   **Testes Unitários:** 100% de sucesso nos testes de máquinas de estado.
*   **Testes de Integração:** 100% de sucesso na persistência de auditoria e comunicação assíncrona.
*   **Aceitação:** Todos os cenários críticos (item 3) validados sem bloqueios.
*   **Observabilidade:** Logs estruturados gerados e visíveis no dashboard (Prometheus/Grafana) para cada ação de escrita ou erro 5xx.

---
*Nota: Este plano deve ser executado em ambiente de staging que espelhe a infraestrutura de produção (Docker/Kubernetes) antes de qualquer deploy.*

---
