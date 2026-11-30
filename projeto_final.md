# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como **Scrum Master**, analisei a documentação técnica e funcional do Sistema de Gestão Hospitalar (HIS) para estruturar a **Versão 0.1 (MVP)**. O foco desta versão é garantir a espinha dorsal: **Admissão, Triagem, Prontuário e Segurança (RBAC/Auditoria).**

---

### Backlog da Versão 0.1 (MVP)

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| **US01** | Como rececionista, quero admitir um paciente para criar um episódio clínico. | Alta | 1 |
| **US02** | Como enfermeiro, quero realizar a triagem (Manchester) para definir a prioridade. | Alta | 1 |
| **US03** | Como médico, quero registar a evolução clínica e prescrever medicação. | Alta | 2 |
| **US04** | Como enfermeiro, quero checar a administração de medicação prescrita. | Alta | 2 |
| **US05** | Como gestor, quero que todas as ações sejam auditadas (quem, quando, o quê). | Crítica | 1 |
| **US06** | Como utilizador, quero autenticar-me com permissões baseadas na função (RBAC). | Crítica | 1 |

---

### Detalhamento e Critérios de Aceitação

#### US01: Admissão de Paciente
*   **Critérios:**
    1. O sistema permite registo de paciente com dados básicos (Nome, ID, Data Nascimento).
    2. O sistema permite abertura de "Ficha Provisória" para pacientes inconscientes.
    3. O sistema gera um `EpisodioID` único para o atendimento.

#### US02: Triagem de Risco
*   **Critérios:**
    1. Registo obrigatório de sinais vitais (PA, FC, Temp, SatO2).
    2. Aplicação do protocolo de Manchester (Cores: Vermelho, Laranja, Amarelo, Verde, Azul).
    3. O sistema calcula automaticamente a prioridade na fila de espera médica.

#### US03: Evolução Clínica e Prescrição
*   **Critérios:**
    1. O médico pode inserir texto estruturado no prontuário.
    2. A prescrição deve estar vinculada ao `EpisodioID`.
    3. O sistema impede prescrição sem a identificação do médico (Assinatura Digital).

#### US04: Administração de Medicação
*   **Critérios:**
    1. O enfermeiro visualiza apenas prescrições ativas e validadas.
    2. O sistema bloqueia a administração se não houver prescrição médica válida.
    3. O sistema regista o `timestamp` exato da administração.

#### US05: Trilha de Auditoria (Audit Trail)
*   **Critérios:**
    1. Cada inserção/alteração em tabelas críticas (prontuário, prescrição) gera um log imutável.
    2. O log contém: `UserID`, `Timestamp`, `Ação`, `DadosAnteriores`, `DadosNovos`.
    3. A tabela de auditoria não permite `UPDATE` ou `DELETE`.

#### US06: Controlo de Acesso (RBAC)
*   **Critérios:**
    1. O sistema valida o `Perfil` (Médico, Enfermeiro, Rececionista) no login.
    2. Médicos não acedem a módulos administrativos (ex: folha de pagamentos).
    3. Rececionistas não acedem ao conteúdo clínico do prontuário.

---

### Planeamento de Sprints

*   **Sprint 1 (Semanas 1-2): Infraestrutura e Admissão**
    *   Setup do projeto (Spring Boot/Angular), Configuração PostgreSQL, Implementação de RBAC (US06) e Auditoria (US05).
    *   Desenvolvimento da Admissão (US01) e Triagem (US02).
*   **Sprint 2 (Semanas 3-4): Ciclo Assistencial**
    *   Desenvolvimento da Evolução Clínica e Prescrição (US03).
    *   Desenvolvimento da Checagem de Enfermagem (US04).
    *   Testes de integração entre prescrição e administração.

---

### Notas do Scrum Master
1. **Comunicação:** As equipas de Backend e Frontend devem alinhar os contratos de API (JSON) antes do início da Sprint 1.
2. **Segurança:** O padrão *Break-the-Glass* (acesso de emergência) será incluído na Versão 0.2, mantendo o foco do MVP na integridade e fluxo básico.
3. **Qualidade:** Critérios de aceitação devem ser validados via testes automatizados (JUnit/Cypress) antes da entrega da Sprint.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica (Proporcional e Robusta)

A escolha privilegia a estabilidade do ecossistema Java e a flexibilidade do Frontend moderno, garantindo que o sistema seja sustentável a longo prazo.

*   **Backend:** **Java 21 + Spring Boot 3.x**.
    *   *Porquê:* Suporte nativo a transações ACID, robustez em segurança (Spring Security) e facilidade na implementação de máquinas de estado.
*   **Frontend:** **Angular 17+**.
    *   *Porquê:* Estrutura opinativa ideal para formulários complexos (prontuários) e tipagem forte com TypeScript.
*   **Persistência (Híbrida):**
    *   **Supabase (PostgreSQL):** Dados transacionais críticos (pacientes, prescrições, escalas, financeiro).
    *   **MongoDB Atlas:** Logs de auditoria, histórico de sinais vitais e documentos clínicos não estruturados (JSONB/NoSQL).
*   **Cache e Mensageria:** **Redis** (sessões/rate limiting) e **RabbitMQ** (comunicação assíncrona entre módulos).
*   **Infraestrutura:** **Docker + Nginx** (Orquestração via Kubernetes em produção).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A arquitetura é organizada por **Bounded Contexts** (Domínios), garantindo que a lógica de negócio do Bloco Operatório não se misture com a do Módulo Financeiro.

#### A. Camada de Apresentação (UI)
*   **Micro-frontends (Lógicos):** Módulos separados por área funcional (Urgência, Internamento, Administrativo).
*   **Comunicação:** API Gateway (Nginx) roteando requisições para o backend.

#### B. Camada de Aplicação (Service Layer)
*   **Orquestração de Processos:** Implementação de *Sagas* para fluxos que atravessam módulos (ex: Alta Médica $\rightarrow$ Higienização $\rightarrow$ Faturação).
*   **Segurança:** RBAC/ABAC integrado ao Spring Security, validando permissões em cada *endpoint*.

#### C. Camada de Domínio (Core)
*   **Entidades e Agregados:** Regras de negócio puras (ex: `Paciente`, `Prescricao`, `Leito`).
*   **Máquinas de Estado:** Implementação de estados clínicos (`AGUARDANDO_TRIAGEM`, `INTERNADO`, etc.) com transições validadas.

#### D. Camada de Infraestrutura (Persistência e Integração)
*   **Repositórios:** Abstração de acesso a dados (Spring Data JPA para Postgres, Spring Data MongoDB para logs).
*   **Transactional Outbox:** Garante que eventos (ex: `MedicamentoDispensado`) sejam publicados no RabbitMQ apenas se a transação no banco for confirmada.

---

### 3. Limites e Segregação (SoD)

Para cumprir a regra de **Segregação de Funções (SoD)**, estabelecemos limites claros:

1.  **Isolamento de Contexto:** O módulo de *Compras* não tem acesso direto às tabelas de *Prontuário Clínico*. A comunicação ocorre via eventos assíncronos.
2.  **Trilha de Auditoria:** Toda alteração de estado crítico dispara um evento para o módulo de `Auditoria`, que persiste o log imutável no **MongoDB**.
3.  **Break-the-Glass:** Implementado como um *Interceptor* no Spring Security. Se o perfil do utilizador não tiver permissão para o recurso, mas o modo de emergência for ativado, o sistema permite o acesso e marca o log com flag de `AUDITORIA_URGENTE`.

---

### 4. Diagrama de Fluxo de Dados (Resumo)

```mermaid
graph TD
    UI[Angular Frontend] --> Gateway[Nginx API Gateway]
    Gateway --> Backend[Spring Boot - Modular Monolith]
    
    subgraph "Domínios"
        Backend --> ModUrgencia[Urgência]
        Backend --> ModInternamento[Internamento]
        Backend --> ModFinanceiro[Financeiro/Compras]
    end
    
    ModUrgencia --> Postgres[(Supabase PostgreSQL)]
    ModInternamento --> Postgres
    ModFinanceiro --> Postgres
    
    Backend --> RabbitMQ[RabbitMQ - Eventos]
    RabbitMQ --> Auditoria[Serviço de Auditoria]
    Auditoria --> Mongo[(MongoDB - Logs)]
```

Esta arquitetura garante que, caso o volume de dados da Urgência cresça exponencialmente, o módulo possa ser extraído para um microsserviço independente, mantendo a integridade do restante do sistema hospitalar.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A organização do projeto seguirá o padrão de domínios para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia          # Fluxo de triagem, admissão e observação
    /internamento      # Gestão de leitos, cirurgias e alta
    /mdt               # Laboratório, Imagiologia, Farmácia
    /administrativo    # RH, Compras, Finanças, Logística
    /governacao        # Auditoria, Jurídico, Dashboards
  /shared
    /infrastructure    # Database, Redis, RabbitMQ, Logger
    /security          # RBAC/ABAC, JWT, Audit Trail
    /events            # Event Bus (Domain Events)
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
*   **Foco:** Configuração do ambiente, autenticação e trilha de auditoria.
*   **Ficheiros:** `auth.service.ts`, `audit.interceptor.ts`, `rbac.guard.ts`.
*   **Responsabilidade:** Garantir que cada ação no sistema seja imutável e vinculada a um utilizador/perfil.

#### Fase 2: Módulo de Urgência (MVP Clínico)
*   **Foco:** Admissão, Triagem (Manchester) e fluxo de estado do paciente.
*   **Ficheiros:** `triage.controller.ts`, `patient.state.machine.ts`.
*   **Responsabilidade:** Implementar a Máquina de Estado para garantir que um paciente não salte etapas (ex: Triagem obrigatória).

#### Fase 3: Logística e Suporte (Core de Apoio)
*   **Foco:** Gestão de Stocks e Requisições Internas.
*   **Ficheiros:** `stock.service.ts`, `requisition.workflow.ts`.
*   **Responsabilidade:** Implementar o padrão *Outbox* para garantir que a baixa de stock ocorra apenas se a requisição for validada.

#### Fase 4: Governação e Auditoria
*   **Foco:** Dashboards, relatórios de conformidade e *Break-the-Glass*.
*   **Ficheiros:** `audit.report.service.ts`, `emergency.access.guard.ts`.
*   **Responsabilidade:** Monitorizar acessos excecionais e garantir visibilidade para a Direção Geral.

---

### 3. Matriz de Responsabilidades (Equipa de Dev)
*   **Backend (Python/Node.js):** Responsável pela lógica de negócio, máquinas de estado e integridade transacional (ACID).
*   **Frontend (Angular/React):** Responsável por formulários reativos, atalhos de teclado e visualização de estados (Manchester).
*   **DevOps:** Responsável pela configuração do Docker, CI/CD e monitorização (Prometheus/Grafana).

---

### 4. Riscos Técnicos e Mitigação

| Risco | Impacto | Estratégia de Mitigação |
| :--- | :--- | :--- |
| **Concorrência de Leitos** | Crítico | Uso de *Optimistic Locking* no PostgreSQL para evitar alocação dupla. |
| **Rutura de Stock Crítico** | Alto | Jobs agendados (Cron) para alerta proativo de stock mínimo. |
| **Falha de Auditoria** | Crítico | Interceptadores globais que impedem qualquer escrita sem log de contexto. |
| **Latência no Sistema** | Médio | Uso de Redis para cache de permissões e catálogos (CID-10). |

---

### 5. Regras de Ouro para o Programador
1.  **Imutabilidade:** Nunca apagar registos clínicos ou financeiros; usar *Soft Deletes* e versões de registo.
2.  **SoD (Segregation of Duties):** O código deve validar que o `User_ID` que solicita uma compra não é o mesmo que a aprova (verificar `user.roles` no middleware).
3.  **Observabilidade:** Todo erro deve incluir um `correlation_id` para rastreio entre módulos (ex: Urgência $\rightarrow$ Farmácia).
4.  **Máquinas de Estado:** Toda transição de estado (`AGUARDANDO_TRIAGEM` $\rightarrow$ `EM_TRIAGEM`) deve ser validada por uma *State Machine* centralizada, nunca por lógica dispersa.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional e conformidade com os fluxos definidos.

---

### 1. Plano de Testes Unitários (Backend - Java/Spring Boot)
O objetivo é validar a lógica de negócio isolada, especialmente as Máquinas de Estado e regras de RBAC.

*   **Escopo:** Serviços de domínio, validadores de regras de negócio e utilitários de cálculo.
*   **Comandos/Ferramentas:** `mvn test` (JUnit 5 + Mockito).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% (Branch Coverage).
    *   Validação de transições de estados (ex: `AltaMedica` não pode ocorrer se o estado for `AGUARDANDO_TRIAGEM`).
    *   Testes de exceção para violações de RBAC (ex: Enfermeiro tentando realizar uma `AltaAdministrativa`).

### 2. Plano de Testes de Integração
O objetivo é validar a comunicação entre módulos, persistência no PostgreSQL e mensageria (RabbitMQ).

*   **Escopo:** Repositórios JPA, integração com mensageria e fluxos de API REST.
*   **Comandos/Ferramentas:** `mvn verify` (Testcontainers para instanciar PostgreSQL/RabbitMQ em Docker).
*   **Critérios de Conclusão:**
    *   **Transactional Outbox:** Garantir que eventos de domínio são persistidos na base de dados juntamente com a transação principal.
    *   **Integridade Referencial:** Validar que a alocação de leitos não permite duplicidade (Race Conditions).
    *   **Audit Trail:** Verificar se cada operação de escrita gera um registo imutável na tabela de auditoria com o `correlation_id` correto.

### 3. Plano de Testes de Aceitação (UAT)
O objetivo é validar se o sistema cumpre os critérios de aceitação do Scrum Master e as jornadas clínicas.

*   **Escopo:** Fluxos críticos de ponta a ponta (End-to-End).
*   **Ferramentas:** Cucumber (BDD) ou Cypress (para o Frontend Angular).
*   **Cenários Críticos:**
    *   **Fluxo de Urgência:** Admissão -> Triagem (Manchester) -> Prescrição Médica -> Baixa de stock na Farmácia.
    *   **Fluxo de "Break-the-Glass":** Simular acesso de emergência a prontuário restrito e verificar se o log de auditoria disparou o alerta para a Auditoria Interna.
    *   **Fluxo de Compras:** Solicitação de material -> Aprovação Técnica -> Aprovação Financeira (verificar bloqueio de SoD - Segregation of Duties).
*   **Critérios de Conclusão:**
    *   100% dos cenários de "Caminho Feliz" aprovados.
    *   Validação de que utilizadores sem perfil adequado (ex: Médico) não conseguem aceder a módulos administrativos (ex: Folha de Pagamentos).

### 4. Critérios de Reporte de Bugs
Qualquer falha detetada deve ser reportada seguindo o padrão:
1.  **ID do Caso de Teste** e **Módulo afetado**.
2.  **Passos para reprodução** (com dados de teste).
3.  **Resultado Esperado** vs. **Resultado Obtido**.
4.  **Severidade:**
    *   *Bloqueante:* Impedimento de atendimento clínico ou risco de integridade de dados.
    *   *Crítico:* Falha em regra de negócio ou auditoria.
    *   *Maior/Menor:* Problemas de UI ou usabilidade.

---
**Nota de QA:** A execução destes testes deve ser integrada no pipeline de CI/CD (GitHub Actions). Nenhuma alteração de código será promovida para ambiente de *Staging* sem a passagem bem-sucedida de todos os testes unitários e de integração definidos.

---
