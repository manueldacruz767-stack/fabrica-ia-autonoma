# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o Backlog da Versão 0.1 do Sistema de Gestão Hospitalar (HIS) focando na fundação do sistema: **Autenticação, Segurança (RBAC) e o Fluxo Crítico de Admissão/Triagem na Urgência**, garantindo a base para a rastreabilidade e integridade exigidas.

---

### Sprint 1: Fundação, Segurança e Acesso (Duração: 2 semanas)
*Objetivo: Estabelecer a infraestrutura de identidade e o controlo de acesso granular.*

1. **US01 - Autenticação e Gestão de Sessão**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Utilizador autentica-se com credenciais únicas.
     - Sistema utiliza JWT (armazenado no Redis) para gestão de sessão stateless.
     - Bloqueio de conta após 5 tentativas falhadas.
2. **US02 - Implementação de RBAC (Role-Based Access Control)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Definição de perfis (Médico, Enfermeiro, Rececionista, Admin).
     - Middleware de autorização que bloqueia acesso a rotas baseadas no perfil do utilizador.
     - Acesso a dados sensíveis registado na trilha de auditoria.

---

### Sprint 2: Fluxo de Urgência (Duração: 2 semanas)
*Objetivo: Implementar o ciclo de vida do paciente na Urgência até à Triagem.*

3. **US03 - Admissão de Paciente (Urgência)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Rececionista consegue registar um novo episódio de urgência.
     - Suporte a "Paciente Desconhecido" com fusão posterior de prontuário.
     - Estado inicial do episódio definido como `AGUARDANDO_TRIAGEM`.
4. **US04 - Triagem de Risco (Enfermagem)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Enfermeiro regista sinais vitais e queixa principal.
     - Sistema calcula/atribui prioridade (ex: Manchester).
     - Mudança de estado do episódio para `AGUARDANDO_MEDICO`.
     - Registo imutável de quem realizou a triagem (Audit Trail).

---

### Sprint 3: Atendimento e Auditoria (Duração: 2 semanas)
*Objetivo: Atendimento médico e garantia de conformidade.*

5. **US05 - Prontuário Eletrónico e Prescrição Médica**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico visualiza histórico de triagem.
     - Médico regista evolução clínica e prescreve medicação.
     - Prescrição gera evento de domínio para a Farmácia/Enfermagem.
6. **US06 - Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Toda a ação de escrita (POST/PUT/DELETE) regista: `user_id`, `timestamp`, `ip`, `dados_anteriores` e `dados_novos`.
     - Logs estruturados em JSON para integração com stack de observabilidade.

---

### Resumo do Backlog (Versão 0.1)

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| US01 | Autenticação e Sessão | Crítica | 1 |
| US02 | RBAC (Controlo de Acesso) | Crítica | 1 |
| US03 | Admissão de Urgência | Alta | 2 |
| US04 | Triagem de Risco | Alta | 2 |
| US05 | Prontuário e Prescrição | Alta | 3 |
| US06 | Trilha de Auditoria | Alta | 3 |

---

### Notas de Gestão:
* **Critérios de Aceitação:** Todos os critérios acima são verificáveis através de testes de integração (Spring Boot/NestJS) e testes de API (Postman/Newman).
* **Comunicação:** As equipas de Backend e Frontend devem alinhar os contratos de API (Swagger/OpenAPI) antes do início de cada Sprint.
* **Qualidade:** Qualquer funcionalidade que envolva dados clínicos deve passar por uma revisão de código focada na "Segregação de Funções" (SoD) para evitar conflitos de privilégios.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do Frontend moderno, garantindo escalabilidade e facilidade de manutenção.

*   **Backend:** Java 21 + Spring Boot 3 (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) para interfaces complexas e tipagem forte.
*   **Banco de Dados Relacional:** **Supabase (PostgreSQL)**. Utilização de *Row Level Security* (RLS) para garantir que cada unidade hospitalar ou perfil aceda apenas aos dados permitidos.
*   **Banco de Dados NoSQL/Logs:** **MongoDB Atlas**. Armazenamento de trilhas de auditoria imutáveis, logs de sistema e documentos clínicos semiestruturados (JSONB/BSON).
*   **Cache e Mensageria:** Redis (Sessões/Permissões) + RabbitMQ (Eventos de domínio: `AltaMedica`, `RequisicaoMaterial`).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por **Bounded Contexts** (Domínios), garantindo que a lógica de negócio de um módulo não contamine o outro.

#### A. Camada de Apresentação (Frontend)
*   **UI/UX:** Componentes reutilizáveis (Angular) seguindo o design system hospitalar (prioridade visual, atalhos de teclado).
*   **Segurança:** Gestão de tokens JWT e autenticação via RBAC/ABAC.

#### B. Camada de Aplicação (API Gateway / BFF)
*   **Orquestração:** Recebe requisições, valida permissões (RBAC) e encaminha para o módulo de domínio correspondente.
*   **Rate Limiting:** Proteção contra abusos e ataques de negação de serviço.

#### C. Camada de Domínio (Módulos de Negócio)
Cada módulo encapsula as suas regras e máquinas de estado:
*   **Módulo Assistencial:** Urgência, Internamento, Bloco, MDT.
*   **Módulo de Gestão:** Administrativo, Financeiro, RH, Logística.
*   **Módulo de Governação:** Auditoria, Jurídico, Ética.
*   *Comunicação:* Eventos assíncronos via RabbitMQ para evitar acoplamento (ex: `PedidoCompra` dispara evento para `AprovacaoFinanceira`).

#### D. Camada de Infraestrutura e Persistência
*   **Repositórios:** Spring Data JPA (PostgreSQL) para transações ACID rigorosas.
*   **Persistence Gateway:** Abstração que decide se o dado vai para o PostgreSQL (Relacional) ou MongoDB (Logs/Auditoria).
*   **Audit Trail:** Interceptor global que regista toda alteração de estado no MongoDB Atlas, garantindo a imutabilidade exigida pela auditoria hospitalar.

---

### 3. Limites e Regras de Segurança (SoD)

Para cumprir a regra de **Segregação de Funções (SoD)**:

1.  **Isolamento de Contexto:** O módulo financeiro não tem permissão de escrita nas tabelas do módulo clínico.
2.  **Break-the-Glass:** Implementado como um *Interceptor* de segurança que, ao ser acionado, força a gravação de um log de auditoria de alta prioridade no MongoDB e dispara um alerta imediato para o módulo de Auditoria.
3.  **Consistência:** O uso de transações distribuídas é evitado em favor do padrão **Outbox** no PostgreSQL, garantindo que o evento de negócio e o log de auditoria sejam gravados atomicamente.

---

### 4. Diagrama de Fluxo de Dados (Resumo)

```mermaid
graph TD
    UI[Angular Frontend] --> API[Spring Boot API]
    API --> Redis[Redis: Cache/Sessão]
    API --> PG[(Supabase PostgreSQL: Dados ACID)]
    API --> MQ[RabbitMQ: Eventos]
    MQ --> MongoDB[(MongoDB Atlas: Logs/Auditoria)]
    API --> Obs[Prometheus/Grafana: Observabilidade]
```

Esta arquitetura permite que o hospital comece com um monólito modular simples, mantendo a porta aberta para extrair microsserviços (ex: o módulo de MDT/Laboratório) caso a carga de processamento de exames cresça exponencialmente no futuro.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e a segregação de responsabilidades (RBAC/SoD).

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de domínios para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia       # Triagem, Admissão, Fluxos de Manchester
    /internamento   # Gestão de Leitos, Prescrições, Bloco
    /mdt            # Laboratório, Imagiologia, Farmácia
    /administrativo # RH, Financeiro, Compras, Logística
    /governanca     # Auditoria, Pareceres, Relatórios
  /shared
    /auth           # RBAC/ABAC, JWT, Middleware de Segurança
    /database       # Configuração PostgreSQL, Migrations
    /messaging      # Outbox Pattern, RabbitMQ/Event Bus
    /observability  # Logs JSON, Correlation ID, Healthchecks
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer o core de autenticação e auditoria.
*   **Ficheiros:** `auth.service.ts`, `audit.interceptor.ts`, `rbac.guard.ts`.
*   **Responsabilidade:** Implementar o *Audit Trail* imutável (tabela de auditoria que captura `user_id`, `action`, `old_value`, `new_value`).
*   **Risco:** Falha na captura de logs de auditoria em transações críticas.

#### Fase 2: Ciclo Assistencial - Urgência e Triagem (Sprint 3-5)
*   **Objetivo:** Fluxo de paciente desde a admissão até ao desfecho.
*   **Ficheiros:** `triage.controller.ts`, `patient.state.machine.ts`.
*   **Responsabilidade:** Implementar a **Máquina de Estado** para garantir que um paciente não salta a triagem.
*   **Risco:** Inconsistência na fila de espera em tempo real (mitigação: uso de Redis para cache de filas).

#### Fase 3: Ciclo Logístico e Financeiro (Sprint 6-8)
*   **Objetivo:** Gestão de stocks e aprovações de compras (Segregação de Funções - SoD).
*   **Ficheiros:** `procurement.workflow.ts`, `stock.service.ts`.
*   **Responsabilidade:** Garantir que o utilizador que solicita a compra não é o mesmo que aprova o empenho financeiro.
*   **Risco:** Rutura de stock crítico (mitigação: alertas proativos via Prometheus).

#### Fase 4: Observabilidade e BI (Sprint 9-10)
*   **Objetivo:** Dashboards e monitorização de saúde do sistema.
*   **Ficheiros:** `prometheus.metrics.ts`, `grafana.dashboards.json`.
*   **Responsabilidade:** Configurar logs estruturados (JSON) e *correlation_id* para rastrear requisições entre módulos.

---

### 3. Matriz de Responsabilidades (Técnica)

| Módulo | Responsável Técnico | Dependência Crítica |
| :--- | :--- | :--- |
| **Core/Auth** | Arquiteto de Software | Nenhuma |
| **Assistencial** | Dev Backend (Node/NestJS) | Prescrições Médicas (Módulo MDT) |
| **Administrativo** | Dev Backend (Node/NestJS) | Regras de Alçada (Configuráveis) |
| **Infra/DevOps** | Engenheiro SRE | PostgreSQL (WAL Archiving) |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência na Alocação de Leitos:**
    *   *Risco:* Dois enfermeiros alocarem o mesmo leito simultaneamente.
    *   *Mitigação:* Utilizar transações ACID no PostgreSQL com `SELECT FOR UPDATE` ou *Optimistic Locking*.
2.  **Indisponibilidade do Sistema:**
    *   *Risco:* Paragem no acesso ao prontuário eletrónico.
    *   *Mitigação:* Arquitetura *Stateless* com balanceamento de carga (Nginx) e replicação de leitura do banco de dados.
3.  **Integridade de Dados Clínicos:**
    *   *Risco:* Alteração indevida em registos de auditoria.
    *   *Mitigação:* Garantir que a tabela de auditoria tem permissões de `INSERT` apenas, sem `UPDATE` ou `DELETE` para qualquer perfil, incluindo administradores de TI.
4.  **Complexidade de Integração (HL7/FHIR):**
    *   *Risco:* Dificuldade em integrar equipamentos de diagnóstico.
    *   *Mitigação:* Implementar um *Adapter Pattern* isolado no módulo MDT para converter protocolos proprietários para o modelo interno.

---

### 5. Verificação de Conformidade
*   **Checklist de Segurança:** Cada *endpoint* deve passar pelo `RBAC.guard`.
*   **Checklist de Auditoria:** Qualquer alteração em tabelas de `Prescrição`, `Stock` ou `Escalas` deve disparar um evento de auditoria.
*   **Checklist de Disponibilidade:** Testes de carga automatizados para garantir que o tempo de resposta em picos de urgência não excede 200ms.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como Especialista em Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade dos dados, conformidade com as regras de negócio (RBAC) e resiliência dos fluxos críticos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot/Node.js)
**Objetivo:** Validar a lógica de negócio isolada (serviços e entidades).

*   **Comandos de Execução:**
    *   `mvn test` (Java) ou `npm run test` (Node.js).
*   **Critérios de Conclusão:**
    *   **Máquinas de Estado:** Testar transições (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`). Deve falhar se a transição for inválida (ex: `ALTA_MEDICA` -> `EM_TRIAGEM`).
    *   **Regras de Negócio:** Validar cálculos de prioridade de Manchester e validações de campos obrigatórios em prontuários.
    *   **Cobertura:** Mínimo de 80% de cobertura de código (Code Coverage) em módulos core.

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos, persistência e mensageria.

*   **Comandos de Execução:**
    *   `mvn verify` ou `npm run test:integration`.
*   **Critérios de Conclusão:**
    *   **Persistência (PostgreSQL):** Verificar se o *Transactional Outbox* garante que, ao registar uma `AltaMedica`, o evento é persistido e a tabela de auditoria é preenchida.
    *   **Mensageria (RabbitMQ/Kafka):** Validar que a emissão de um evento de `AltaMedicaRegistada` dispara a tarefa de `HigienizacaoLeito` no módulo de Serviços Gerais.
    *   **Cache (Redis):** Validar se a expiração de sessão ou alteração de permissão (RBAC) invalida o cache do utilizador em tempo real.

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os critérios funcionais e de conformidade.

*   **Comandos de Execução:**
    *   `npx cypress run` (ou ferramenta de E2E equivalente) para fluxos críticos.
*   **Critérios de Conclusão (Checklist):**
    *   **Segregação de Funções (SoD):** O utilizador com perfil "Médico" não deve conseguir aceder ao módulo de "Compras/Pagamentos".
    *   **Contingência (Break-the-Glass):** Simular acesso de emergência a prontuário restrito; verificar se o log de auditoria regista o `ID_Utilizador` e o motivo do acesso.
    *   **Fluxo de Alta:** Validar que o sistema bloqueia a "Alta Administrativa" se não existir um registo prévio de "Alta Médica".
    *   **Rastreabilidade:** Confirmar que cada alteração em prontuário gera um registo imutável com `timestamp`, `IP` e `perfil_ativo`.

### 4. Reporte de Bugs e Falhas
Qualquer falha detetada deve ser reportada seguindo o padrão abaixo antes de qualquer envio para produção:

| Campo | Descrição |
| :--- | :--- |
| **ID/Título** | Breve descrição da falha (ex: BUG-001: Falha na transição de estado de leito). |
| **Severidade** | Crítica (bloqueia o atendimento), Alta, Média ou Baixa. |
| **Passos para Reproduzir** | Sequência exata de ações no sistema. |
| **Resultado Esperado** | O que a especificação funcional exige. |
| **Resultado Obtido** | O comportamento observado no sistema. |
| **Evidência** | Logs JSON, prints ou IDs de transação (correlation_id). |

---

**Nota:** A conclusão de cada etapa deve ser validada pelo Scrum Master através da revisão dos relatórios de execução gerados pela pipeline de CI/CD. Não será autorizado o *deploy* para ambiente de produção sem o "OK" em todos os testes de aceitação críticos.

---
