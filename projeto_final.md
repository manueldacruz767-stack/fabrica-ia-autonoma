# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica, a segurança (RBAC) e o fluxo clínico básico de Urgência, garantindo a integridade dos dados desde o início.

---

### Sprint 1: Fundação, Segurança e Infraestrutura
*Objetivo: Estabelecer a base tecnológica, autenticação e o modelo de dados central.*

1. **US01 - Configuração do Ambiente e Pipeline CI/CD**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Repositório configurado com estrutura de monólito modular.
     - Pipeline de CI (GitHub Actions) a executar testes unitários e análise estática.
     - Docker Compose funcional para PostgreSQL e Redis.
2. **US02 - Implementação de RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Sistema de autenticação (JWT) e autorização baseado em perfis (Médico, Enfermeiro, Rececionista, Admin).
     - Middleware de segurança a bloquear acessos não autorizados por perfil.
3. **US03 - Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Interceptor global que regista `user_id`, `action`, `timestamp` e `payload` em tabela imutável.
     - Logs estruturados em JSON para observabilidade.

---

### Sprint 2: Fluxo Clínico de Urgência (Core Assistencial)
*Objetivo: Permitir a admissão e triagem de pacientes na Urgência.*

4. **US04 - Admissão e Registo de Paciente**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Formulário de admissão com suporte a "Paciente Desconhecido".
     - Validação de campos obrigatórios e criação de número de processo único.
5. **US05 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Interface para registo de sinais vitais e queixa principal.
     - Atribuição automática de prioridade (cor) baseada no protocolo.
     - Atualização do estado do episódio para `AGUARDANDO_MEDICO`.

---

### Sprint 3: Atendimento Médico e Desfecho
*Objetivo: Permitir a intervenção médica e o encerramento do episódio.*

6. **US06 - Prontuário Eletrónico e Prescrição**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Interface para evolução clínica (anamnese e diagnóstico).
     - Módulo de prescrição de medicamentos com validação de perfil (apenas médicos).
7. **US07 - Desfecho do Episódio (Alta/Internamento)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Transição de estado: `EM_ATENDIMENTO` -> `ALTA` ou `INTERNADO`.
     - Se `INTERNADO`, disparar evento para módulo de gestão de leitos.
     - Bloqueio de alta administrativa sem registo de alta médica.

---

### Sprint 4: Gestão de Recursos e Observabilidade
*Objetivo: Garantir a integridade do stock e a saúde do sistema.*

8. **US08 - Gestão de Stock Setorial (Farmácia/Armazém)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Baixa automática de stock após administração de medicação.
     - Alerta de rutura de stock mínimo para o Enfermeiro-Chefe.
9. **US09 - Monitorização e Dashboards de Saúde**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Dashboard no Grafana com métricas de latência e taxa de erros HTTP.
     - Alertas configurados para falhas de conexão ao PostgreSQL.

---

### Resumo do Planeamento

| Sprint | Foco Principal | US Associadas |
| :--- | :--- | :--- |
| **S1** | Infraestrutura e Segurança | US01, US02, US03 |
| **S2** | Urgência (Admissão/Triagem) | US04, US05 |
| **S3** | Atendimento e Desfecho | US06, US07 |
| **S4** | Logística e Monitorização | US08, US09 |

**Critérios de Aceitação Gerais:**
* Todos os desenvolvimentos devem respeitar a arquitetura de **Máquinas de Estado** definida no documento de especificação funcional.
* Nenhuma alteração de estado clínico pode ocorrer sem registo na **Trilha de Auditoria**.
* A interface deve ser responsiva e validada para uso em tablets (carrinhos de enfermagem).

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, segurança e conformidade com os requisitos de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A stack foi escolhida para garantir robustez, manutenibilidade e facilidade de recrutamento de talentos.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (Ideal para formulários complexos e tipagem forte).
*   **Banco de Dados Relacional:** **Supabase PostgreSQL** (Gerenciamento de dados transacionais, auditoria e RBAC).
*   **Banco NoSQL/Logs:** **MongoDB Atlas** (Armazenamento de logs de auditoria, telemetria e documentos clínicos não estruturados).
*   **Cache/Filas:** Redis (Sessões e filas rápidas).
*   **Infraestrutura:** Docker + Kubernetes (Orquestração para alta disponibilidade).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura segue o padrão de **Bounded Contexts** (Domínios), garantindo que a lógica de um módulo não contamine os outros.

#### A. Camada de Apresentação (Frontend)
*   **Angular SPA:** Interface responsiva com *Lazy Loading* por módulo.
*   **UI Kit:** Componentes padronizados para garantir a acessibilidade e o código visual de prioridade (Triagem de Manchester).

#### B. Camada de Aplicação (Backend - Spring Boot)
*   **API Gateway:** Ponto único de entrada com autenticação JWT e rate limiting.
*   **Módulos (Bounded Contexts):**
    *   `UrgenciaModule`, `InternamentoModule`, `MDTModule`, `FinanceiroModule`, `RHModule`.
*   **Comunicação:** Eventos de domínio (Spring Events) para comunicação interna; RabbitMQ para integração assíncrona com sistemas externos (ex: equipamentos laboratoriais).

#### C. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):**
    *   Tabelas transacionais (Pacientes, Prescrições, Escalas, Estoque).
    *   Uso de **Row Level Security (RLS)** para garantir que apenas utilizadores com permissão acedam a dados sensíveis.
*   **MongoDB Atlas:**
    *   Armazenamento de *Audit Trail* (Imutável).
    *   Logs de sistema e telemetria de performance.

---

### 3. Limites e Regras de Segurança (RBAC/ABAC)

Para cumprir a **Segregação de Funções (SoD)**, a arquitetura impõe:

1.  **Isolamento de Contexto:** O módulo financeiro não tem acesso direto às tabelas de prontuário clínico. A comunicação ocorre via interfaces de serviço bem definidas.
2.  **Auditoria Imutável:** Qualquer escrita no PostgreSQL dispara um *interceptor* que envia uma cópia do estado anterior/novo para o MongoDB, garantindo a trilha de auditoria exigida.
3.  **Break-the-Glass:** Implementado como um *Decorator* na camada de serviço, que, ao ser acionado, força a gravação de uma justificativa no log de auditoria e dispara um alerta via mensageria para a Auditoria Interna.

---

### 4. Checklist de Implementação (Resumo)

| Componente | Tecnologia | Responsabilidade |
| :--- | :--- | :--- |
| **Interface** | Angular | UX Hospitalar e formulários clínicos |
| **Core Business** | Java/Spring | Regras de estado, transações ACID |
| **Dados Relacionais** | Supabase (Postgres) | Consistência e integridade |
| **Dados Não Estruturados** | MongoDB Atlas | Auditoria e Logs |
| **Mensageria** | RabbitMQ | Integração assíncrona e alertas |
| **Cache** | Redis | Performance e sessões |

Esta arquitetura permite que o sistema comece como um monólito modular (fácil de gerir) e, caso o módulo de "Urgência" precise de escala massiva, ele possa ser extraído para um microsserviço independente sem alterar a estrutura de dados central.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura deve garantir o isolamento dos domínios (Bounded Contexts) para permitir a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia
    /ambulatorio
    /internamento
    /mdt (Laboratório, Imagiologia, Farmácia)
    /administrativo (RH, Financeiro, Logística)
    /governacao (Auditoria, Ética)
  /shared
    /infrastructure (Database, Redis, RabbitMQ)
    /security (RBAC/ABAC, JWT, AuditTrail)
    /events (Event Bus para comunicação assíncrona)
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer o core de segurança e a base de dados.
*   **Entregáveis:**
    *   Configuração do PostgreSQL com particionamento (tabelas de auditoria).
    *   Implementação do middleware de **RBAC/ABAC** (baseado na Matriz de Permissões).
    *   Serviço de **Audit Trail** (interceptador global para logs imutáveis).
*   **Responsabilidade:** Arquiteto de Software e Tech Lead.

#### Fase 2: Ciclo Assistencial (Sprint 3-6)
*   **Objetivo:** Fluxo do paciente (Urgência e Ambulatório).
*   **Entregáveis:**
    *   Máquinas de estado para episódios (`ADMITIDO` $\rightarrow$ `TRIAGEM` $\rightarrow$ `ATENDIMENTO`).
    *   Prontuário eletrónico com suporte a JSONB (dados clínicos dinâmicos).
    *   Integração com Redis para painéis de senhas e triagem em tempo real.
*   **Responsabilidade:** Desenvolvedores Backend (Node.js/TS) e Frontend (Angular).

#### Fase 3: Ciclo de Suporte e Logística (Sprint 7-10)
*   **Objetivo:** Gestão de recursos e consumos.
*   **Entregáveis:**
    *   Workflow de requisição de materiais (com bloqueio de SoD: quem solicita não aprova).
    *   Gestão de stocks (Farmácia e Armazém).
    *   Módulo de Manutenção Preventiva (agendamento de ordens de serviço).
*   **Responsabilidade:** Desenvolvedores Full-Stack.

#### Fase 4: Governação e BI (Sprint 11-12)
*   **Objetivo:** Auditoria, BI e conformidade.
*   **Entregáveis:**
    *   Dashboards no Apache Superset (conectados à réplica de leitura).
    *   Relatórios de conformidade e *Break-the-Glass* (acessos excecionais).
    *   Testes de carga e stress (Simulação de picos na Urgência).
*   **Responsabilidade:** Engenheiro de Dados e DevOps.

---

### 3. Matriz de Responsabilidades (RACI)

| Atividade | Direção Geral | Direção Clínica | TI / Dev | Auditoria |
| :--- | :---: | :---: | :---: | :---: |
| Definição de Regras de Negócio | A | R | I | C |
| Implementação de SoD | I | I | R | A |
| Auditoria de Logs | I | I | R | A |
| Validação de Segurança | I | I | R | A |

*(R: Responsável, A: Aprovador, C: Consultado, I: Informado)*

---

### 4. Riscos Técnicos e Mitigação

1.  **Risco: Concorrência na Alocação de Leitos.**
    *   *Mitigação:* Uso de transações ACID no PostgreSQL com `SELECT FOR UPDATE` para evitar *race conditions* na ocupação de camas.
2.  **Risco: Desempenho em Consultas de Auditoria.**
    *   *Mitigação:* Particionamento de tabelas por data no PostgreSQL e uso de índices GIN para campos JSONB.
3.  **Risco: Falha na Comunicação Assíncrona (Eventos).**
    *   *Mitigação:* Implementação do padrão **Transactional Outbox** para garantir que o evento de domínio seja persistido na mesma transação que a alteração do estado clínico.
4.  **Risco: Acesso Indevido a Dados Sensíveis.**
    *   *Mitigação:* Implementação rigorosa de **ABAC (Attribute-Based Access Control)**, onde o acesso ao dado depende do perfil, unidade hospitalar e contexto (ex.: médico só acede a prontuários dos pacientes que estão na sua ala).

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O log de auditoria captura `utilizador_id`, `acao` e `timestamp`?
*   [ ] A regra de SoD impede o mesmo utilizador de solicitar e aprovar uma compra?
*   [ ] O sistema de *Break-the-Glass* dispara alerta para a Auditoria Interna?
*   [ ] As APIs estão documentadas com OpenAPI/Swagger?
*   [ ] Os testes unitários cobrem as transições da Máquina de Estado?

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA) do Sistema de Gestão Hospitalar (HIS), apresento o plano de testes estruturado para garantir a integridade, segurança e conformidade do sistema.

---

### 1. Testes Unitários (Nível de Código)
Foco na lógica de negócio isolada (ex: cálculos de triagem, validação de estados).

*   **Comandos de Execução:**
    *   `mvn test` (Java/Spring) ou `npm run test:unit` (Node.js).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em classes de serviço (`Service Layer`).
    *   Testes de máquinas de estado (ex: `AGUARDANDO_TRIAGEM` -> `EM_TRIAGEM`) devem validar transições proibidas (ex: `ALTA_MEDICA` -> `EM_TRIAGEM`).
    *   Validação de regras de negócio (ex: cálculo de prioridade de Manchester).

### 2. Testes de Integração (Nível de Módulos)
Foco na comunicação entre componentes (ex: API com Banco de Dados, Mensageria, Autenticação).

*   **Comandos de Execução:**
    *   `mvn verify` (com perfis de integração) ou `npm run test:e2e`.
*   **Critérios de Conclusão:**
    *   **Persistência:** Testar transações ACID no PostgreSQL (ex: alocação de leito deve falhar se o leito já estiver ocupado).
    *   **Mensageria:** Verificar se o evento `AltaMedicaRegistada` dispara corretamente a notificação para `HigienizacaoLeito` via RabbitMQ/Kafka.
    *   **Segurança:** Validar que o `Spring Security` (RBAC) nega acesso a um `Médico` tentando aceder ao módulo de `Finanças`.

### 3. Testes de Aceitação (Critérios do Scrum Master)
Foco no fluxo de valor e jornadas do utilizador (User Stories).

*   **Comandos de Execução:**
    *   Execução de cenários via **Cucumber** ou **Cypress** (Frontend).
*   **Critérios de Conclusão (Exemplos):**
    *   **Fluxo de Urgência:** O sistema deve permitir a abertura de ficha de "Paciente Desconhecido" e, após identificação, realizar a fusão de prontuário sem perda de dados.
    *   **Segregação de Funções (SoD):** O utilizador que solicita uma requisição de stock não pode ser o mesmo que aprova a saída do armazém (bloqueio de interface).
    *   **Break-the-Glass:** Em acesso de emergência, o sistema deve registar o `correlation_id` e disparar alerta imediato para a Auditoria Interna.

### 4. Checklist de Garantia de Qualidade (QA)

| Fase | Ação Obrigatória | Ferramenta |
| :--- | :--- | :--- |
| **Estática** | Análise de código (SonarQube) para detectar vulnerabilidades. | SonarQube |
| **Funcional** | Validação de transições de estados clínicos. | JUnit / Jest |
| **Segurança** | Validação de permissões RBAC por perfil. | Keycloak / Spring Security |
| **Auditoria** | Verificação de logs imutáveis após cada transação. | ELK Stack / JSON Logs |

---

### Critérios de Aceitação para Produção
O sistema só será considerado apto para produção se:
1.  **Zero Bugs Críticos:** Nenhum bug de nível "Bloqueante" ou "Crítico" em aberto.
2.  **Trilha de Auditoria:** 100% das ações sensíveis (prescrições, pagamentos, altas) registam o `utilizador_id`, `timestamp` e `ip_origem`.
3.  **Performance:** Latência de resposta para triagem e prescrição inferior a 200ms (p95).
4.  **Conformidade:** Parecer positivo da Auditoria Interna quanto à segregação de funções (SoD).

**Nota:** Qualquer falha nos testes de integração que envolva a integridade de dados clínicos ou financeiros deve interromper o pipeline de CI/CD imediatamente.

---
