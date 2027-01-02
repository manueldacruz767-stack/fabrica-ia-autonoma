# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da Versão 0.1 do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação tecnológica (Modular Monolith) e garantir o fluxo assistencial crítico de Urgência, que é o coração da operação hospitalar.

---

### Sprint 1: Fundação e Infraestrutura (Duração: 2 semanas)
**Objetivo:** Estabelecer o ambiente de desenvolvimento, autenticação e a estrutura base do monólito modular.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US01 | Como Dev, quero uma estrutura de monólito modular (Spring Boot/NestJS) para garantir a separação de domínios. | Alta | Estrutura de pastas por Bounded Contexts; CI/CD configurado com testes unitários. |
| US02 | Como utilizador, quero autenticar-me com RBAC para aceder apenas ao que é permitido. | Alta | Login funcional; Tokens JWT com claims de perfil; Middleware de autorização bloqueando acessos indevidos. |
| US03 | Como Auditor, quero que cada ação seja registada num Audit Trail imutável. | Alta | Interceptor de logs capturando: UserID, Ação, Timestamp e IP; Logs estruturados em JSON. |

---

### Sprint 2: Fluxo de Urgência - Admissão e Triagem (Duração: 3 semanas)
**Objetivo:** Implementar o ciclo inicial de vida do paciente na Urgência.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US04 | Como Rececionista, quero admitir um paciente (mesmo sem documentos) para iniciar o atendimento. | Alta | Criação de ficha provisória; Geração de ID único; Validação de campos obrigatórios. |
| US05 | Como Enfermeiro, quero realizar a triagem de Manchester para definir a prioridade clínica. | Alta | Registo de sinais vitais; Seleção de cor de risco; Cálculo automático de prioridade na fila. |
| US06 | Como Médico, quero visualizar a fila de espera da urgência ordenada por prioridade. | Alta | Dashboard em tempo real (Redis); Filtros por estado (Aguardando/Em atendimento). |

---

### Sprint 3: Fluxo de Urgência - Atendimento e Desfecho (Duração: 3 semanas)
**Objetivo:** Concluir o ciclo clínico na Urgência e integrar a máquina de estados.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US07 | Como Médico, quero prescrever medicação e solicitar exames (MDT) durante a consulta. | Alta | Integração com catálogo de medicamentos; Validação de prescrição; Registo de pedido de exame. |
| US08 | Como Médico, quero definir o desfecho do episódio (Alta, Internamento ou Transferência). | Alta | Transição de estado do episódio; Bloqueio de novas prescrições após alta; Geração de sumário. |
| US09 | Como Enfermeiro, quero registar a administração de medicação prescrita. | Alta | Baixa automática no stock do setor; Registo de hora e responsável na evolução do paciente. |

---

### Sprint 4: Gestão de Ativos e Observabilidade (Duração: 2 semanas)
**Objetivo:** Garantir a saúde do sistema e a gestão básica de recursos.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US10 | Como Gestor de TI, quero monitorizar a saúde do sistema via Grafana/Prometheus. | Média | Métricas de latência de API e taxa de erro 5xx visíveis em dashboard. |
| US11 | Como Enfermeiro-Chefe, quero requisitar material ao armazém central. | Média | Fluxo de pedido de stock; Notificação para o setor de Logística; Estado "Pendente de Aprovação". |

---

### Notas de Implementação (Scrum Master)
1. **Critérios de Aceitação:** Qualquer funcionalidade que envolva dados clínicos deve passar por revisão de *Audit Trail* antes de ser considerada "Done".
2. **Comunicação:** As equipas de Backend (Java/Node) e Frontend (Angular/React) devem alinhar os contratos de API (Swagger/OpenAPI) no início de cada Sprint.
3. **Segurança:** O padrão *Break-the-Glass* (acesso de emergência) será implementado como um requisito transversal a partir da Sprint 3, com auditoria reforçada.
4. **Qualidade:** Nenhuma tarefa é dada como concluída sem a passagem nos testes de integração que validam a integridade ACID no PostgreSQL.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, respeitando as diretrizes de arquitetura híbrida e as necessidades críticas de um hospital público.

---

### 1. Stack Tecnológica Selecionada
A stack foi escolhida pela robustez, facilidade de manutenção e conformidade com requisitos de auditoria e segurança.

*   **Backend:** Java 21 + Spring Boot 3.x (Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript).
*   **Persistência Relacional (Core):** Supabase (PostgreSQL).
*   **Persistência NoSQL/Logs:** MongoDB Atlas (Logs de auditoria, telemetria e documentos clínicos semi-estruturados).
*   **Cache/Mensageria:** Redis (Sessões/Cache) + RabbitMQ (Eventos de domínio/Integração).
*   **Infraestrutura:** Docker + Kubernetes (K8s).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A arquitetura está organizada em **Bounded Contexts** (Módulos), garantindo que a lógica de negócio de cada área seja independente, mas integrada via eventos.

#### A. Camada de Apresentação (Frontend)
*   **Angular:** Utiliza *Standalone Components* e *Signals* para reatividade.
*   **Comunicação:** API Gateway (Nginx) roteando para os módulos do backend.
*   **Segurança:** JWT com *Refresh Tokens* armazenados em HttpOnly Cookies.

#### B. Camada de Aplicação (Backend - Spring Boot)
*   **API Layer:** Controllers REST/GraphQL.
*   **Service Layer:** Regras de negócio, Máquinas de Estado (Spring State Machine) e Validação de RBAC.
*   **Domain Layer:** Entidades de domínio, agregados e eventos de domínio.
*   **Infrastructure Layer:** Repositórios (Spring Data JPA para Postgres, Spring Data MongoDB para logs).

#### C. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):** Armazena dados transacionais críticos (Pacientes, Prescrições, Escalas, Financeiro). Utiliza *Row Level Security* (RLS) para reforçar o RBAC.
*   **MongoDB Atlas:** Armazena logs de auditoria imutáveis, telemetria de dispositivos médicos e documentos clínicos dinâmicos (JSONB/BSON).

---

### 3. Limites e Integração entre Componentes

Para garantir a integridade e o desacoplamento, definimos os seguintes limites:

1.  **Comunicação Assíncrona:** O uso do **RabbitMQ** é obrigatório para eventos como `AltaMedicaRegistada`. O módulo de Internamento publica o evento, e os módulos de Higienização e Faturação consomem-no de forma independente.
2.  **Segregação de Funções (SoD):** A camada de serviço implementa interceptadores que validam o `Perfil_Ativo` antes de qualquer transação financeira ou clínica, bloqueando ações cruzadas (ex: Médico não aprova compras).
3.  **Audit Trail:** Qualquer alteração em tabelas críticas dispara um *listener* que envia o log estruturado para o **MongoDB Atlas**, contendo: `correlation_id`, `user_id`, `timestamp`, `action` e `diff` (antes/depois).
4.  **Observabilidade:** Prometheus coleta métricas de latência e saúde dos serviços, enquanto o Grafana visualiza o estado de ocupação de leitos e filas de urgência em tempo real.

---

### 4. Checklist de Conformidade da Arquitetura

| Requisito | Solução Implementada |
| :--- | :--- |
| **Integridade ACID** | PostgreSQL (Supabase) para transações clínicas e financeiras. |
| **Auditoria Imutável** | MongoDB Atlas para logs estruturados com `correlation_id`. |
| **Escalabilidade** | Backend *Stateless* em Kubernetes com Redis para sessões. |
| **Segurança RBAC** | Spring Security integrado com JWT e RLS no banco de dados. |
| **Manutenção** | Arquitetura Modular Monolith (fácil extração para microsserviços). |
| **Performance** | Cache Redis para catálogos (CID-10, medicamentos) e painéis de senha. |

Esta estrutura garante que o sistema suporte a carga operacional de um hospital público, mantendo a rastreabilidade exigida por auditorias e a flexibilidade necessária para futuras evoluções tecnológicas.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases modulares, garantindo a integridade transacional e a conformidade com as regras de negócio hospitalares.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de *Bounded Contexts* para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia          # Fluxo de Triagem e Atendimento
    /internamento      # Gestão de Leitos e Bloco
    /mdt               # Laboratório, Imagiologia e Farmácia
    /administrativo    # RH, Compras, Financeiro
    /governanca        # Auditoria, Pareceres, Ética
  /shared
    /infrastructure    # Database (PostgreSQL), Cache (Redis), Mensageria (RabbitMQ)
    /security          # RBAC/ABAC, JWT, Audit-Trail Interceptor
  /common              # Tipos partilhados, utilitários de validação
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 0-2)
*   **Objetivo:** Configurar o ambiente, autenticação e trilha de auditoria.
*   **Entregáveis:**
    *   Setup do **NestJS (TS)** com PostgreSQL/TypeORM.
    *   Implementação do **RBAC** (Role-Based Access Control) via Decorators.
    *   **Audit Trail:** Interceptor global que regista `user_id`, `action`, `old_state`, `new_state` e `timestamp` em todas as operações de escrita.
*   **Responsabilidade:** Arquiteto de Software e Tech Lead.

#### Fase 2: Ciclo Assistencial Core (Sprint 3-6)
*   **Objetivo:** Implementar fluxos de Urgência e Internamento.
*   **Entregáveis:**
    *   Máquinas de Estado para episódios (`ADMITIDO` -> `TRIAGEM` -> `ATENDIMENTO` -> `ALTA`).
    *   Gestão de Leitos: Bloqueio de alocação em leitos com estado `AGUARDANDO_HIGIENIZACAO`.
    *   Integração com Redis para painéis de espera em tempo real.
*   **Responsabilidade:** Backend Developers (Foco em Regras de Negócio).

#### Fase 3: Logística e Suporte (Sprint 7-9)
*   **Objetivo:** Fluxos de aprovação financeira e gestão de stocks.
*   **Entregáveis:**
    *   Workflow de aprovação por alçada (Direção Administrativa vs. Geral).
    *   Segregação de Funções (SoD): Validação de que quem solicita não aprova a compra.
    *   Integração com RabbitMQ para notificações de rutura de stock.
*   **Responsabilidade:** Backend Developers e Analistas de Negócio.

#### Fase 4: Observabilidade e BI (Sprint 10+)
*   **Objetivo:** Monitorização e suporte à decisão.
*   **Entregáveis:**
    *   Exportação de logs estruturados (JSON) para stack ELK/Grafana.
    *   Configuração de *Data Mart* (Réplica de leitura) para Apache Superset.
*   **Responsabilidade:** DevOps e Engenheiro de Dados.

---

### 3. Responsabilidades por Perfil

| Perfil | Responsabilidade Principal |
| :--- | :--- |
| **Tech Lead** | Definição de padrões de código, revisão de arquitetura e segurança. |
| **Backend Dev** | Implementação de Máquinas de Estado e lógica de transações ACID. |
| **Frontend Dev** | Criação de interfaces reativas (Angular/React) com foco em usabilidade clínica. |
| **DevOps** | CI/CD, gestão de containers (Docker/K8s) e observabilidade (Prometheus). |
| **QA / Auditoria** | Testes de conformidade, validação de trilha de auditoria e SoD. |

---

### 4. Riscos Técnicos e Mitigação

1.  **Risco: Inconsistência de Dados em Concorrência (Ex: Dois médicos alocando o mesmo leito).**
    *   *Mitigação:* Utilização de **Locking Otimista** ou transações `SELECT FOR UPDATE` no PostgreSQL para garantir integridade ACID.
2.  **Risco: Latência na Auditoria.**
    *   *Mitigação:* Processamento assíncrono da trilha de auditoria via **RabbitMQ** para não bloquear a thread principal da requisição.
3.  **Risco: Falha na Disponibilidade do Sistema em Emergências.**
    *   *Mitigação:* Implementação de *Healthchecks* rigorosos e estratégia de *Circuit Breaker* para serviços externos (ex: integração com laboratório).
4.  **Risco: Quebra de Regras de SoD (Segregação de Funções).**
    *   *Mitigação:* Validação de permissões a nível de serviço (Service Layer) e não apenas no Frontend, garantindo que a API rejeite requisições de utilizadores com funções conflitantes.

---

### 5. Critérios de Verificação
*   **Auditabilidade:** Qualquer registo na base de dados deve ser rastreável até um utilizador via logs.
*   **Transacionalidade:** Operações de stock ou alta clínica devem ser atómicas (tudo ou nada).
*   **Performance:** Tempo de resposta de APIs críticas (Triagem/Prescrição) deve ser inferior a 200ms.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como Agente de Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), alinhado com a arquitetura de monólito modular e os fluxos críticos definidos.

---

### 1. Plano de Testes Unitários (Nível de Componente)
*Foco: Validar a lógica de negócio isolada (Services, Domain Entities, State Machines).*

*   **Comandos de Execução:** `mvn test` (Java/Spring) ou `npm run test:unit` (Node/NestJS).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% nas classes de serviço.
    *   Validação de transições em **Máquinas de Estado**: Testar se um episódio de urgência transita corretamente de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO` e se bloqueia transições inválidas (ex: `ALTA_MEDICA` sem `ATENDIMENTO_MEDICO`).
    *   Cálculo de prioridade na Triagem de Manchester (testar cenários de cores/risco).

### 2. Plano de Testes de Integração (Nível de Módulo)
*Foco: Validar a comunicação entre módulos, persistência e mensageria.*

*   **Comandos de Execução:** `mvn verify -Pintegration-tests` ou `npm run test:e2e`.
*   **Cenários Críticos:**
    *   **Fluxo de Stock:** Validar se a baixa de um medicamento na `Farmácia` dispara o evento de `RuturaDeStock` para o `Armazém` via RabbitMQ/Kafka.
    *   **Auditoria:** Verificar se qualquer alteração em tabelas críticas (ex: `Prescricoes`) gera um registo na tabela de `AuditTrail` com os metadados corretos (`user_id`, `timestamp`, `ip`).
    *   **Persistência:** Testar a integridade ACID em transações de alocação de leitos (evitar *race conditions* onde dois pacientes ocupam a mesma cama).
*   **Critérios de Conclusão:**
    *   Sucesso na comunicação assíncrona entre módulos (verificar filas).
    *   Persistência correta no PostgreSQL com rollback em caso de falha na transação.

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
*Foco: Validar o valor de negócio e as regras RBAC/SoD (Segregation of Duties).*

*   **Cenários de Validação:**
    *   **SoD (Segregação de Funções):** Tentar realizar uma compra com um utilizador que possui perfil `Compras` e verificar se o sistema bloqueia a aprovação financeira (deve exigir perfil `Direção Administrativa`).
    *   **Break-the-Glass:** Simular acesso de um médico a um prontuário restrito. **Critério:** O sistema deve permitir o acesso, mas disparar um alerta imediato para a `Auditoria Interna`.
    *   **Fluxo de Alta:** Validar se o sistema bloqueia a `Alta Administrativa` caso o médico não tenha assinado o `Sumário de Alta`.
*   **Critérios de Conclusão:**
    *   100% dos casos de teste de "Caminho Feliz" aprovados.
    *   Bloqueios de segurança (RBAC) validados: utilizadores sem permissão não acedem a dados clínicos ou financeiros.

---

### 4. Checklist de Qualidade (QA Gate)
Antes do envio para produção, os seguintes itens devem ser validados:

1.  **Observabilidade:** Logs estruturados (JSON) estão a ser gerados para cada requisição com `correlation_id`?
2.  **Segurança:** As credenciais e chaves de API não estão expostas no código?
3.  **Performance:** O tempo de resposta para listagem de pacientes na triagem é inferior a 2 segundos em ambiente de carga?
4.  **Auditoria:** O log de auditoria é imutável e contém os campos obrigatórios definidos no documento de arquitetura?

**Nota:** Este plano deve ser executado em ambiente de *Staging* espelhado da produção antes de qualquer *merge* para a *branch* principal.

---
