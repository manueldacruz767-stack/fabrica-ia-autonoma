# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica (infraestrutura e segurança) e o ciclo assistencial básico de Urgência, garantindo a rastreabilidade e a conformidade exigidas.

---

### Backlog Versão 0.1: Fundação e Ciclo de Urgência

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| **US01** | Como Admin, quero configurar perfis RBAC para garantir acesso restrito. | Alta | S1 |
| **US02** | Como Rececionista, quero admitir um paciente (mesmo desconhecido) na Urgência. | Alta | S1 |
| **US03** | Como Enfermeiro, quero realizar a triagem com classificação de risco. | Alta | S1 |
| **US04** | Como Médico, quero registar a evolução clínica e prescrever medicação. | Alta | S2 |
| **US05** | Como Enfermeiro, quero checar a administração de medicação prescrita. | Alta | S2 |
| **US06** | Como Auditor, quero consultar a trilha de auditoria de qualquer ação clínica. | Média | S3 |
| **US07** | Como Médico, quero dar alta clínica ao paciente com resumo de alta. | Média | S3 |

---

### Detalhamento das Sprints e Critérios de Aceitação

#### Sprint 1: Infraestrutura, Segurança e Admissão
*   **US01 (RBAC):**
    *   Criação de papéis: Admin, Médico, Enfermeiro, Rececionista.
    *   Critério: O sistema bloqueia acesso a funcionalidades não permitidas ao perfil logado.
*   **US02 (Admissão):**
    *   Registo de paciente com campos obrigatórios e opção "Paciente Desconhecido".
    *   Critério: O sistema gera um ID de episódio único e permite a futura fusão de prontuários.
*   **US03 (Triagem):**
    *   Registo de sinais vitais e escala de Manchester.
    *   Critério: A triagem altera o estado do episódio para "Aguardando Médico" e ordena a fila por prioridade.

#### Sprint 2: Ciclo Assistencial (Prescrição e Execução)
*   **US04 (Prescrição Médica):**
    *   Interface para anamnese e prescrição de fármacos.
    *   Critério: A prescrição só é validada se estiver associada a um episódio ativo.
*   **US05 (Administração de Medicação):**
    *   Interface para o enfermeiro confirmar a administração.
    *   Critério: O sistema impede a administração sem prescrição ativa e regista o utilizador/timestamp.

#### Sprint 3: Auditoria e Desfecho
*   **US06 (Trilha de Auditoria):**
    *   Registo imutável de ações (quem, quando, o quê, dados anteriores/novos).
    *   Critério: Logs acessíveis apenas para o perfil de Auditoria/Direção.
*   **US07 (Alta Clínica):**
    *   Finalização do episódio.
    *   Critério: O sistema bloqueia novas prescrições para o episódio após a alta e dispara o evento `AltaMedicaRegistada`.

---

### Notas de Implementação (Scrum Master)
1.  **Comunicação:** As equipas de Backend (Java/Spring) e Frontend (Angular) devem alinhar o contrato da API (Swagger/OpenAPI) antes do início da Sprint 1.
2.  **Qualidade:** Todos os critérios de aceitação devem ser validados via testes de integração automatizados (JUnit/Cypress).
3.  **Segregação:** A regra de *Segregation of Duties* (SoD) será aplicada desde a Sprint 1, garantindo que o perfil que prescreve não é o mesmo que audita.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente a stack recomendada.

---

### 1. Stack Tecnológica (Proporcional e Robusta)

Para garantir a manutenção preventiva e a análise crítica, a stack foi selecionada para equilibrar o rigor clínico com a agilidade operacional:

*   **Backend:** Java 21 + Spring Boot (Modular Monolith).
*   **Frontend:** Angular (TypeScript) para interfaces clínicas complexas.
*   **Persistência Relacional:** **Supabase (PostgreSQL)** para dados transacionais (ACID), prontuários e auditoria.
*   **Persistência NoSQL/Logs:** **MongoDB Atlas** para logs de auditoria imutáveis, sinais vitais em tempo real e documentos clínicos semiestruturados.
*   **Cache e Mensageria:** Redis (Sessões/Rate Limiting) e RabbitMQ (Eventos de domínio/Integração).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por *Bounded Contexts* (Domínios), garantindo que a lógica de negócio de um setor não contamine o outro, permitindo a extração futura para microsserviços.

#### A. Camada de Apresentação (Interface)
*   **Angular SPA:** Componentes reutilizáveis para prontuários, triagem (Manchester) e dashboards.
*   **Comunicação:** REST APIs protegidas por JWT e RBAC (Role-Based Access Control).

#### B. Camada de Aplicação (Orquestração)
*   **Services:** Implementação das Máquinas de Estado (ex: `FluxoPacienteService`, `WorkflowCompraService`).
*   **Event Dispatcher:** Publicação de eventos de domínio (ex: `AltaMedicaRegistada`) para o RabbitMQ.

#### C. Camada de Domínio (Core Business)
*   **Entidades:** Regras de negócio puras (ex: `Paciente`, `Leito`, `Prescricao`, `Escala`).
*   **State Machines:** Controle rigoroso de transições de estado para evitar erros clínicos ou administrativos.

#### D. Camada de Infraestrutura (Persistência e Integração)
*   **Repositórios (Supabase/PostgreSQL):** Gestão de dados relacionais críticos (finanças, RH, escalas).
*   **Repositórios (MongoDB Atlas):** Armazenamento de logs de auditoria (imutáveis) e telemetria de sinais vitais.
*   **Adapters:** Integração com equipamentos médicos via HL7/FHIR.

---

### 3. Limites e Regras de Segurança (SoD)

Para garantir a **Segregação de Funções (SoD)** e a **Trilha de Auditoria**, aplicamos os seguintes limites:

1.  **Isolamento de Contexto:** O módulo de "Compras" não tem acesso direto às tabelas de "Prontuário Clínico". A comunicação ocorre via eventos assíncronos.
2.  **Auditoria Imutável:** Toda alteração de estado (ex: alteração de prescrição ou aprovação de compra) é escrita simultaneamente no PostgreSQL (transação) e no MongoDB (log de auditoria com `correlation_id`).
3.  **Break-the-Glass:** Endpoint específico com *middleware* de segurança que permite acesso emergencial, registando obrigatoriamente a justificativa e disparando alerta imediato para a Auditoria Interna.
4.  **Persistência Híbrida:**
    *   **PostgreSQL (Supabase):** Consistência forte para inventário, escalas e dados financeiros.
    *   **MongoDB Atlas:** Alta performance para logs de auditoria e dados de sensores (IoT hospitalar).

---

### 4. Fluxo de Dados e Eventos

1.  **Ação do Utilizador:** O médico prescreve medicação.
2.  **Transação:** O Spring Boot valida a regra de negócio (ex: interação medicamentosa) e grava no **Supabase**.
3.  **Evento:** O sistema publica o evento `PrescricaoCriada` no **RabbitMQ**.
4.  **Consumo:** A Farmácia e a Enfermagem recebem o evento para atualizar os seus respetivos estados (baixa de stock e aprazamento).
5.  **Observabilidade:** O **Prometheus** monitoriza a latência da transação e o **Grafana** exibe o tempo de resposta do sistema em tempo real.

Esta arquitetura garante que, se o volume de dados da Urgência crescer exponencialmente, podemos escalar o módulo de Urgência isoladamente, mantendo a integridade do restante do sistema hospitalar.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e os requisitos de **segregação de funções (SoD)** e **auditoria**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A organização do código deve refletir os domínios de negócio para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia          # Fluxo de triagem, admissão e observação
    /ambulatorio       # Consultas externas e agendamentos
    /internamento      # Gestão de camas, bloco e UCI
    /mdt               # Laboratório, imagiologia e farmácia
    /erp               # RH, Financeiro, Compras e Logística
    /governance        # Auditoria, Jurídico e Ética
  /shared
    /infrastructure    # Database, Redis, RabbitMQ, Logger
    /security          # RBAC/ABAC, JWT, AuditTrail Interceptor
  /config              # Variáveis de ambiente e healthchecks
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer a base transacional e o controlo de acesso.
*   **Entregáveis:**
    *   Setup de PostgreSQL com esquema de auditoria (tabelas de log imutáveis).
    *   Implementação do middleware de autenticação (RBAC/ABAC) baseado nos perfis definidos.
    *   Configuração do *Audit Trail* (interceptador que captura `user_id`, `action`, `old_value`, `new_value`).
*   **Risco:** Falha na integridade da trilha de auditoria.

#### Fase 2: Ciclo Assistencial Core (Sprint 3-6)
*   **Objetivo:** Operacionalizar a jornada do paciente (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquinas de Estado para episódios (`ADMITIDO` -> `TRIAGEM` -> `ALTA`).
    *   Módulo de gestão de camas (bloqueios de higienização).
    *   Integração com Redis para painéis de senhas em tempo real.
*   **Risco:** Concorrência na alocação de leitos (resolver com transações ACID no Postgres).

#### Fase 3: Logística e Suporte (Sprint 7-9)
*   **Objetivo:** Implementar o fluxo de aprovação de materiais e medicamentos.
*   **Entregáveis:**
    *   Workflow de requisição interna (Enfermeiro -> Farmácia/Armazém).
    *   Regras de SoD: Bloqueio de funcionalidade para que quem solicita não aprove.
    *   Integração com RabbitMQ para notificações de rutura de stock.
*   **Risco:** Rutura de stock crítica por falha na comunicação assíncrona.

#### Fase 4: Governação e BI (Sprint 10+)
*   **Objetivo:** Dashboards gerenciais e conformidade.
*   **Entregáveis:**
    *   Configuração do Data Mart para relatórios (Apache Superset).
    *   Módulo de "Break-the-Glass" (acesso emergencial a dados sensíveis com alerta).
    *   Relatórios de conformidade para Auditoria Interna.

---

### 3. Matriz de Responsabilidades Técnicas

| Módulo | Stack Principal | Responsabilidade Técnica |
| :--- | :--- | :--- |
| **Core Clínico** | Node.js/Fastify | Garantir transações atómicas em prescrições. |
| **RBAC/Segurança** | TypeScript | Implementar decorators de autorização por perfil. |
| **Auditoria** | PostgreSQL/JSONB | Garantir imutabilidade dos logs de auditoria. |
| **Mensageria** | RabbitMQ | Garantir entrega de alertas de SLA (UCI/Bloco). |
| **Observabilidade** | Prometheus/Grafana | Monitorizar latência de APIs e saúde do banco. |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência de Dados (Leitos/Stocks):**
    *   *Mitigação:* Utilizar bloqueios pessimistas (`SELECT FOR UPDATE`) no PostgreSQL para operações críticas de alocação de recursos físicos.
2.  **Performance em Consultas Complexas:**
    *   *Mitigação:* Implementar *Read Replicas* para relatórios de BI e utilizar índices parciais em tabelas de auditoria.
3.  **Indisponibilidade do Sistema:**
    *   *Mitigação:* Estratégia de *Backend Stateless* com Redis para sessões e Load Balancer (Nginx) para redundância de instâncias.
4.  **Falha na Auditoria:**
    *   *Mitigação:* O *Audit Trail* deve ser executado no nível da camada de persistência (Repository/DAO) para garantir que qualquer alteração no DB seja registada, independentemente da origem da chamada.

---

### 5. Critérios de Verificação (Checklist)
*   [ ] **SoD:** O utilizador "Compras" não consegue aceder ao módulo de "Prescrição Médica".
*   [ ] **Audit:** Cada alteração de estado no paciente gera um registo na tabela `logs_auditoria` com `correlation_id`.
*   [ ] **Resiliência:** O sistema mantém-se operacional em modo leitura caso o serviço de mensageria (RabbitMQ) falhe temporariamente.
*   [ ] **Segurança:** Acesso a dados de pacientes em estado crítico (Break-the-Glass) dispara alerta imediato para a Auditoria.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como Agente de Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), alinhado com a arquitetura de monólito modular e as regras de negócio críticas definidas.

---

### 1. Plano de Testes Unitários (Nível de Componente)
**Objetivo:** Validar a lógica de negócio isolada (regras de transição, cálculos de dosagem, validações de RBAC).

*   **Comandos de Execução:**
    *   `mvn test` (Java/Spring Boot) ou `npm run test` (Node.js/NestJS).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em módulos críticos (Máquinas de Estado, Validação de Prescrições).
    *   Zero falhas em testes de lógica de "Break-the-Glass" (acesso de emergência).
    *   Sucesso na validação de regras de cálculo de dosagem medicamentosa.

### 2. Plano de Testes de Integração (Nível de Módulo)
**Objetivo:** Validar a comunicação entre domínios (ex: Prescrição Médica -> Farmácia -> Stock) e a persistência de dados.

*   **Comandos de Execução:**
    *   `docker-compose up -d` (subir infraestrutura de suporte: Postgres, RabbitMQ, Redis).
    *   `mvn verify` ou `npm run test:integration`.
*   **Critérios de Conclusão:**
    *   **Consistência:** A baixa de stock deve ocorrer atomicamente com a administração de medicamentos.
    *   **Mensageria:** Eventos de `AltaMedicaRegistada` devem disparar corretamente o alerta para `HigienizacaoLeito` via RabbitMQ.
    *   **Auditoria:** Cada transação financeira ou alteração clínica deve gerar um registo na tabela de `AuditTrail` com os metadados exigidos (ID, Perfil, IP).

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o sistema cumpre os requisitos funcionais e as restrições de segurança (RBAC/ABAC).

*   **Comandos de Execução:**
    *   Execução de scripts de BDD (Behavior Driven Development) via Cucumber ou Cypress: `npx cypress run`.
*   **Critérios de Conclusão (Checklist):**
    *   **Segregação de Funções (SoD):** O utilizador com perfil "Compras" não consegue aprovar o próprio orçamento.
    *   **Fluxo de Urgência:** O sistema permite a abertura de "Paciente Desconhecido" e a posterior fusão de prontuários.
    *   **Bloqueios de Fluxo:** O sistema impede a alta administrativa sem o registo prévio de `Alta Médica` ou `Óbito`.
    *   **Observabilidade:** Verificação de que logs estruturados (JSON) contêm o `correlation_id` para rastreio de requisições.

---

### 4. Protocolo de Reporte de Bugs
Qualquer falha detetada deve ser reportada seguindo o padrão:
1.  **ID do Episódio/Fluxo:** (ex: Fluxo A - Urgência).
2.  **Passos para Reprodução:** (Comandos ou ações na UI).
3.  **Comportamento Esperado:** (Conforme especificação funcional).
4.  **Comportamento Obtido:** (Erro observado).
5.  **Evidência:** (Log JSON ou screenshot do erro).

**Nota:** Nenhuma funcionalidade transitará para o ambiente de produção sem a aprovação explícita do Scrum Master, validada contra estes critérios de aceitação.

---
