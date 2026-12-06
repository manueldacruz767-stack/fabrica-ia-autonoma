# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica, a segurança (RBAC) e o fluxo clínico básico de Urgência, garantindo a integridade dos dados desde o primeiro dia.

---

### Backlog do Produto (Versão 0.1)

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| **US01** | Como Administrador, quero gerir utilizadores e perfis (RBAC) para garantir o acesso seguro. | Alta | 1 |
| **US02** | Como Rececionista, quero admitir um paciente (identificado ou desconhecido) na Urgência. | Alta | 1 |
| **US03** | Como Enfermeiro, quero realizar a triagem de risco (Manchester) e registar sinais vitais. | Alta | 1 |
| **US04** | Como Médico, quero visualizar a fila de espera da Urgência por prioridade. | Alta | 2 |
| **US05** | Como Médico, quero registar a anamnese e prescrever medicação básica. | Alta | 2 |
| **US06** | Como Enfermeiro, quero visualizar prescrições e registar a administração de fármacos. | Alta | 2 |
| **US07** | Como Auditor, quero aceder à trilha de auditoria (Audit Trail) de ações críticas. | Média | 3 |

---

### Detalhamento das Sprints

#### Sprint 1: Fundação e Admissão (Duração: 2 semanas)
*   **Foco:** Infraestrutura base (Spring Boot/PostgreSQL), segurança e fluxo de entrada.
*   **Critérios de Aceitação (US01):**
    *   O sistema deve impedir acesso a funcionalidades sem autenticação.
    *   Cada utilizador deve ter um perfil único (Médico, Enfermeiro, Rececionista).
    *   Tentativas de acesso não autorizado devem ser registadas nos logs.
*   **Critérios de Aceitação (US02):**
    *   Permitir criação de ficha com dados mínimos (Nome/ID) ou "Paciente Desconhecido".
    *   O sistema deve gerar um número de episódio único e imutável.

#### Sprint 2: Fluxo Clínico de Urgência (Duração: 2 semanas)
*   **Foco:** Jornada clínica básica, prescrição e administração.
*   **Critérios de Aceitação (US03):**
    *   O sistema deve bloquear a triagem se os sinais vitais obrigatórios não forem preenchidos.
    *   A classificação de risco deve alterar automaticamente a cor do registo na fila.
*   **Critérios de Aceitação (US05/US06):**
    *   A prescrição médica deve exigir assinatura digital/eletrónica.
    *   O enfermeiro só pode visualizar a medicação após a prescrição estar validada pelo médico.
    *   O sistema deve impedir a administração de medicação sem prescrição ativa.

#### Sprint 3: Governação e Auditoria (Duração: 2 semanas)
*   **Foco:** Conformidade, logs e estabilidade.
*   **Critérios de Aceitação (US07):**
    *   Toda a alteração em prontuários deve gerar um registo com: `User_ID`, `Timestamp`, `Ação`, `Valor_Anterior` e `Valor_Novo`.
    *   O auditor deve conseguir filtrar logs por período e por utilizador.

---

### Critérios de Aceitação Gerais (Obrigatórios para todas as US)
1.  **Rastreabilidade:** Todas as ações devem estar ligadas a um `correlation_id` para rastreio de logs.
2.  **Segurança:** O sistema deve implementar *Least Privilege* (o utilizador só vê o que é estritamente necessário para a sua função).
3.  **UI/UX:** A interface deve seguir o padrão de cores de prioridade (Manchester) e ser responsiva para tablets/desktops.
4.  **Performance:** O tempo de resposta para carregamento da fila de urgência não deve exceder 2 segundos.

---

**Nota do Scrum Master:** A priorização foi definida para garantir que o "coração" do hospital (a Urgência) seja funcional e seguro antes de avançarmos para módulos complexos como faturação ou gestão de stocks. A equipa deve focar-se na **integridade transacional (ACID)** em todas as tarefas de escrita.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

### 1. Stack Tecnológica (Proporcional e Robusta)

A escolha baseia-se na necessidade de consistência transacional (ACID) e escalabilidade operacional.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) para interfaces administrativas e clínicas densas.
*   **Banco de Dados Principal:** PostgreSQL (Supabase como camada de gestão/API).
*   **Cache/Filas:** Redis (Sessões, rate limiting e painéis de senhas).
*   **Mensageria:** RabbitMQ (Comunicação assíncrona entre módulos: ex: `AltaMedica` -> `Higienizacao`).
*   **Observabilidade:** Prometheus + Grafana (Monitorização de saúde do sistema).
*   **BI:** Apache Superset (Data Mart analítico segregado).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por *Bounded Contexts* (Domínios), garantindo que a lógica de um módulo não contamine o outro.

#### A. Camada de Apresentação (UI)
*   **Angular SPA:** Componentes reutilizáveis para formulários clínicos complexos e dashboards de triagem.
*   **Comunicação:** REST API protegida por JWT e RBAC (Role-Based Access Control).

#### B. Camada de Aplicação (Backend - Spring Boot)
*   **API Gateway/Controller:** Ponto único de entrada com validação de segurança.
*   **Services:** Orquestração de regras de negócio (ex: `FluxoTriagemService`).
*   **State Machines:** Implementação via biblioteca (ex: Spring State Machine) para garantir que um paciente não salte estados (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).

#### C. Camada de Domínio (Regras de Negócio)
*   **Entidades:** Modelagem rica (DDD - Domain Driven Design).
*   **Eventos de Domínio:** Publicação de eventos internos para desacoplamento (ex: `PacienteInternadoEvent`).

#### D. Camada de Persistência (Dados)
*   **PostgreSQL:**
    *   **Schema Relacional:** Dados transacionais (Pacientes, Prescrições, Escalas).
    *   **JSONB:** Armazenamento de formulários clínicos dinâmicos que variam por especialidade.
    *   **Particionamento:** Tabelas de `AuditTrail` e `SinaisVitais` particionadas por data.

---

### 3. Limites e Segregação de Funções (SoD)

Para cumprir a regra de **Segregação de Funções**, a arquitetura impõe limites rígidos:

1.  **Isolamento de Contexto:** O módulo de `Compras/Financeiro` não possui acesso às tabelas de `Prontuário Clínico`. A comunicação ocorre apenas via eventos ou APIs de leitura anonimizada.
2.  **Trilha de Auditoria (Audit Trail):** Implementada via *Aspect-Oriented Programming* (AOP) no Spring, capturando automaticamente quem, quando e o que foi alterado em qualquer entidade crítica.
3.  **Break-the-Glass:** Serviço de segurança que permite acesso de emergência a dados restritos, disparando um log de auditoria de alta prioridade para a `Auditoria Interna`.

---

### 4. Fluxo de Integração (Exemplo: Alta Hospitalar)

1.  **Médico** regista `Alta Médica` no sistema.
2.  **Serviço de Alta** publica o evento `AltaMedicaRegistada` no **RabbitMQ**.
3.  **Módulo de Limpeza** consome o evento e altera o estado do leito para `AGUARDANDO_HIGIENIZACAO`.
4.  **Módulo Financeiro** consome o evento para fechar a conta do episódio (se aplicável).
5.  **Audit Log** regista a transação completa para fins de conformidade legal.

Esta arquitetura garante que, se no futuro o módulo de `Urgência` precisar de escalar isoladamente, ele pode ser extraído para um microsserviço sem alterar a lógica central do restante do hospital.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e os requisitos de **segregação de funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura deve garantir o isolamento dos contextos (Bounded Contexts) para permitir a extração futura para microsserviços.

```text
/src
  /modules
    /urgencia          # Fluxo de triagem e atendimento agudo
    /internamento      # Gestão de leitos, cirurgias e alta
    /mdt               # Laboratório, Imagiologia e Farmácia
    /administrativo    # RH, Finanças, Compras e Logística
    /governanca        # Auditoria, Jurídico e BI
    /shared            # Kernel: Auth, Logging, EventBus, AuditTrail
  /infrastructure      # Configuração de DB, Redis, RabbitMQ
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Kernel)
*   **Objetivo:** Estabelecer a base de autenticação, RBAC e rastreabilidade.
*   **Entregáveis:**
    *   Módulo de Auth (JWT + Redis para sessões).
    *   Middleware de **Audit Trail** (intercepta todas as operações de escrita).
    *   Configuração do PostgreSQL com particionamento para tabelas de logs.
*   **Risco:** Falha na implementação do RBAC granular (acesso indevido a dados clínicos).

#### Fase 2: Ciclo Assistencial (Core Clínico)
*   **Objetivo:** Implementar a jornada do paciente (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquina de Estado para `EpisodioPaciente` (Triagem $\rightarrow$ Atendimento $\rightarrow$ Alta).
    *   Módulo de Prescrição Médica (validação de interações).
    *   Gestão de Leitos (bloqueios de higienização).
*   **Risco:** Concorrência na alocação de leitos (resolver com transações ACID no Postgres).

#### Fase 3: Logística e Suporte (ERP Hospitalar)
*   **Objetivo:** Automatizar o fluxo de materiais e compras.
*   **Entregáveis:**
    *   Workflow de requisição interna (Enfermeiro $\rightarrow$ Farmácia/Armazém).
    *   Motor de aprovação por alçadas (Regra de negócio configurável).
    *   Integração com o módulo MDT para baixa automática de stock.
*   **Risco:** Rutura de stock crítico por falha na integração entre módulos.

#### Fase 4: Governação e Observabilidade
*   **Objetivo:** Auditoria, BI e monitorização proativa.
*   **Entregáveis:**
    *   Dashboard de KPIs (Superset).
    *   Implementação de *Healthchecks* e alertas Prometheus.
    *   Relatórios de conformidade para a Auditoria Interna.

---

### 3. Responsabilidades por Módulo

| Módulo | Responsável Técnico | Regra Crítica |
| :--- | :--- | :--- |
| **Auth/Audit** | Arquiteto de Segurança | Imutabilidade dos logs de auditoria. |
| **Assistencial** | Backend Dev (Python/Node) | Bloqueio de alta sem registo clínico. |
| **Logística** | Backend Dev (Python/Node) | Segregação de funções (SoD) na compra. |
| **Infra/DevOps** | Engenheiro DevOps | Alta disponibilidade (Load Balancer). |

---

### 4. Riscos Técnicos e Mitigação

1.  **Risco de Integridade (SoD):** O utilizador que solicita a compra pode aprovar a mesma.
    *   *Mitigação:* Implementar *decorators* de autorização baseados em `user_role` que validam a segregação no nível da camada de serviço.
2.  **Performance em Consultas Pesadas:** Relatórios de BI impactando o atendimento clínico.
    *   *Mitigação:* Utilizar **Réplica de Leitura** do PostgreSQL dedicada ao módulo de Governação/BI.
3.  **Indisponibilidade de Serviços Críticos:** Falha no sistema de prescrição.
    *   *Mitigação:* Estratégia de *Circuit Breaker* nos serviços externos (MDT) e cache local no Redis para catálogos de medicamentos.
4.  **Conformidade Legal:** Falha na trilha de auditoria.
    *   *Mitigação:* Implementar o padrão *Transactional Outbox* para garantir que a ação de negócio e o log de auditoria sejam persistidos atomicamente.

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O log de auditoria regista o `correlation_id` e o `ip_origem`?
*   [ ] A máquina de estado impede a transição para `ALTA_ADMINISTRATIVA` sem `ALTA_MEDICA`?
*   [ ] O sistema de compras bloqueia o utilizador de aprovar a própria requisição?
*   [ ] Os logs estão em formato JSON para ingestão no stack de observabilidade?

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade RBAC e fluxos críticos de atendimento.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot/Node.js)
**Objetivo:** Validar a lógica de negócio isolada e a integridade das máquinas de estado.

*   **Comandos/Cenários:**
    *   `test_state_machine_transition`: Validar que um episódio de urgência não transita de `AGUARDANDO_TRIAGEM` diretamente para `ALTA_MEDICA` sem passar por `EM_ATENDIMENTO`.
    *   `test_rbac_permission_check`: Verificar se um utilizador com perfil `Enfermeiro` recebe erro 403 ao tentar aceder a endpoints de `Financeiro/Contabilidade`.
    *   `test_medication_dosage_logic`: Validar cálculos de dosagem e alertas de interação medicamentosa contra o catálogo CID-10/Farmacopeia.
*   **Critério de Conclusão:** 100% de cobertura nos serviços de domínio (Core Business) e mutação de código > 80%.

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos e a persistência de dados (PostgreSQL/RabbitMQ).

*   **Comandos/Cenários:**
    *   `test_event_driven_alta`: Disparar evento `AltaMedicaRegistada` e verificar se o sistema cria automaticamente as tarefas de `HigienizacaoLeito` e `AltaAdministrativa`.
    *   `test_transactional_outbox`: Simular falha na rede durante o envio de mensagem ao RabbitMQ e verificar se o padrão *Outbox* garante a re-tentativa após normalização.
    *   `test_audit_trail_persistence`: Executar uma alteração de prescrição e verificar se o registo na tabela de auditoria contém `utilizador_id`, `timestamp` e `dados_anteriores` corretos.
*   **Critério de Conclusão:** Zero falhas em fluxos assíncronos e integridade referencial mantida em todas as transações ACID.

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o software cumpre os critérios de negócio definidos nas especificações.

*   **Cenários de Aceitação (User Stories):**
    *   **Fluxo "Break-the-Glass":** O sistema deve permitir acesso a prontuário restrito em emergência, disparando um alerta imediato para a Auditoria Interna.
    *   **Segregação de Funções (SoD):** O utilizador que solicita a compra (Compras) não deve possuir permissão para aprovar o empenho financeiro (Finanças).
    *   **Ciclo de Leito:** O sistema deve bloquear a alocação de um leito se o status for `AGUARDANDO_HIGIENIZACAO` até que o serviço de limpeza confirme a conclusão.
*   **Critério de Conclusão:** Aprovação formal do Scrum Master em todos os cenários de "Caminho Feliz" e "Caminho de Exceção" (Edge Cases).

### 4. Checklist de Reporte de Bugs
Antes de qualquer envio para produção, os bugs devem ser reportados com:
1.  **ID do Episódio/Transação:** Rastreabilidade via `correlation_id`.
2.  **Passos para Reprodução:** Sequência exata de estados da máquina de estados.
3.  **Impacto:** Se afeta a segurança do paciente (crítico) ou apenas usabilidade (baixo).
4.  **Evidência:** Log estruturado (JSON) capturado pelo Prometheus/Grafana.

---
**Nota:** Este plano deve ser executado via pipeline de CI (GitHub Actions), onde cada *push* dispara a suíte de testes unitários e de integração, bloqueando o *merge* caso os critérios de conclusão não sejam atingidos.

---
