# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como **Scrum Master**, analisei a documentação técnica e funcional do Sistema de Gestão Hospitalar (HIS) para estruturar a **Versão 0.1 (MVP)**. O foco desta versão é garantir a espinha dorsal clínica e a segurança do acesso (RBAC).

---

### Backlog do Produto: Versão 0.1 (MVP)

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| US01 | Como utilizador, quero autenticar-me com RBAC para aceder ao sistema. | Alta | 1 |
| US02 | Como rececionista, quero admitir um paciente (novo ou provisório) na Urgência. | Alta | 1 |
| US03 | Como enfermeiro, quero realizar a Triagem de Manchester do paciente. | Alta | 1 |
| US04 | Como médico, quero registar a anamnese e evolução clínica no prontuário. | Alta | 2 |
| US05 | Como médico, quero prescrever medicação e solicitar exames. | Alta | 2 |
| US06 | Como enfermeiro, quero checar a administração de medicação prescrita. | Alta | 3 |
| US07 | Como gestor, quero visualizar o log de auditoria de ações críticas. | Média | 3 |

---

### Detalhe das Sprints

#### Sprint 1: Acesso e Admissão (Fundação)
*   **Objetivo:** Garantir que o utilizador entra no sistema e o paciente é registado.
*   **Critérios de Aceitação:**
    *   **US01:** Login via JWT; permissões carregadas do Redis; bloqueio de acesso a módulos não autorizados.
    *   **US02:** Criação de ficha com campos obrigatórios (nome, data nascimento, ID); suporte a "Paciente Desconhecido" (ficha provisória).
    *   **US03:** Registo de sinais vitais; seleção de cor de prioridade (Manchester); atualização do estado do episódio para `AGUARDANDO_MEDICO`.

#### Sprint 2: Prontuário e Prescrição (Core Clínico)
*   **Objetivo:** Permitir o atendimento médico e a prescrição terapêutica.
*   **Critérios de Aceitação:**
    *   **US04:** Interface de evolução clínica com editor de texto; gravação de timestamp e ID do médico; bloqueio de edição após 24h.
    *   **US05:** Seleção de fármacos do catálogo; validação de dose; criação de pedido de exame com estado `PENDENTE`.

#### Sprint 3: Execução e Auditoria (Segurança)
*   **Objetivo:** Fechar o ciclo de assistência básica e garantir a imutabilidade.
*   **Critérios de Aceitação:**
    *   **US06:** Lista de tarefas de enfermagem baseada na prescrição; botão de "Administrado" que dispara baixa no stock (via evento).
    *   **US07:** Registo automático em tabela de auditoria de toda alteração de estado clínico; exportação de logs em formato legível para Auditoria Interna.

---

### Critérios de Aceitação Gerais (Definição de Pronto - DoR/DoD)
1.  **Segurança:** Toda a transação deve ser validada pelo `Spring Security` com base no perfil (RBAC).
2.  **Rastreabilidade:** Cada ação deve conter `correlation_id` e `user_id` nos logs JSON.
3.  **Integridade:** As transações de estado (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`) devem ser atómicas (ACID no PostgreSQL).
4.  **Usabilidade:** Interfaces devem seguir o padrão de navegação por teclado (atalhos) para profissionais de saúde.

---

### Notas do Scrum Master
*   **Comunicação:** As equipas de Backend (Java) e Frontend (Angular) devem alinhar os contratos de API (Swagger/OpenAPI) antes de iniciar cada Sprint.
*   **Dependências:** A Sprint 1 é bloqueante para todas as outras. A gestão de stock (US06) depende da definição prévia do catálogo de medicamentos.
*   **Gestão de Risco:** O módulo de "Break-the-Glass" (acesso de emergência) deve ser priorizado na próxima versão (0.2) para garantir conformidade ética.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente a stack recomendada.

---

### 1. Stack Tecnológica (Proporcional e Robusta)

Para garantir a manutenção preventiva e a análise crítica, a stack foi selecionada para minimizar a complexidade operacional mantendo a alta disponibilidade:

*   **Backend:** **Java 21 + Spring Boot 3.x**. Escolhido pela robustez na gestão de transações ACID e facilidade na implementação de máquinas de estado e auditoria (Spring Security/Data JPA).
*   **Frontend:** **Angular 17+**. Ideal para formulários complexos, tipagem forte e padronização de componentes em ambientes corporativos.
*   **Banco de Dados Relacional (Core):** **Supabase (PostgreSQL)**. Essencial para a integridade dos dados clínicos e financeiros, utilizando *Row Level Security* (RLS) para controle de acesso granular.
*   **Banco de Dados NoSQL/Logs:** **MongoDB Atlas**. Utilizado para logs de auditoria imutáveis, sinais vitais em tempo real e documentos clínicos semiestruturados (JSONB/BSON).
*   **Cache e Mensageria:** **Redis** (sessões e painéis de urgência) e **RabbitMQ** (processamento assíncrono de notificações e integração HL7/FHIR).
*   **Observabilidade:** **Prometheus + Grafana**.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura segue o padrão de **Monólito Modular**, permitindo a separação por *Bounded Contexts* (Urgência, Internamento, Administrativo, etc.) dentro do mesmo *deploy*, facilitando a comunicação interna.

#### Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Angular com *Lazy Loading* por módulo de negócio.
*   **Segurança:** Autenticação via JWT com armazenamento seguro, validado pelo *Spring Security*.

#### Camada de API Gateway / Orquestração
*   **Nginx:** Responsável pelo balanceamento de carga e terminação SSL.
*   **Spring Cloud Gateway:** Centraliza o roteamento, *Rate Limiting* e validação de permissões (RBAC/ABAC).

#### Camada de Domínio (Backend - Regras de Negócio)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, MDT, Administrativo).
*   **Máquinas de Estado:** Implementadas via *Spring State Machine* para garantir que um paciente não salte etapas (ex: `Triagem` -> `Atendimento`).
*   **Transactional Outbox:** Garante que eventos (ex: `AltaMedica`) sejam persistidos no Postgres e disparados via RabbitMQ sem perda de dados.

#### Camada de Persistência (Dados)
*   **PostgreSQL (Supabase):** Tabelas transacionais (Prontuários, Escalas, Financeiro).
*   **MongoDB:** Logs de auditoria (quem acessou o quê e quando) e telemetria de dispositivos médicos.

---

### 3. Limites e Regras de Segurança

Para garantir a conformidade hospitalar, aplicamos os seguintes limites:

1.  **Segregação de Funções (SoD):** A camada de serviço valida se o utilizador possui o *claim* (perfil) necessário antes de executar qualquer transação financeira ou clínica.
2.  **Auditoria Imutável:** Qualquer alteração em dados sensíveis (prescrições, prontuários, ordens de pagamento) dispara um evento para o MongoDB, criando um rasto de auditoria que não pode ser modificado pelo utilizador final.
3.  **Break-the-Glass:** Fluxo de exceção monitorizado. O acesso a dados restritos em emergência é permitido, mas gera um alerta imediato para a Auditoria Interna e Comissão de Ética.
4.  **Isolamento de Leitura:** Relatórios de BI (Apache Superset) conectam-se a uma **Réplica de Leitura** do PostgreSQL, garantindo que consultas pesadas não afetem a performance do atendimento clínico.

---

### 4. Checklist de Implementação (Resumo)

| Componente | Tecnologia | Função |
| :--- | :--- | :--- |
| **Core Business** | Java 21 / Spring Boot | Regras de negócio e Máquinas de Estado |
| **UI** | Angular | Interfaces clínicas e administrativas |
| **Dados Relacionais** | Supabase (Postgres) | Integridade ACID e transações |
| **Logs/Auditoria** | MongoDB Atlas | Rastreabilidade e logs não estruturados |
| **Mensageria** | RabbitMQ | Integração assíncrona (Event-Driven) |
| **Observabilidade** | Prometheus/Grafana | Monitoramento de saúde do sistema |

Esta arquitetura garante que o sistema seja escalável, mantendo a integridade necessária para um ambiente hospitalar público, onde a falha de um serviço não deve comprometer a vida do paciente ou a transparência da gestão.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e os requisitos de **segregação de funções (SoD)** e **auditoria**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de domínios para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia        # Triagem, Fluxo de Paciente, Observação
    /ambulatorio     # Agendamento, Consultas
    /internamento    # Gestão de Leitos, Bloco, UCI
    /mdt             # Laboratório, Imagiologia, Farmácia
    /erp             # RH, Financeiro, Compras, Logística
    /governacao      # Auditoria, Jurídico, Dashboards
  /shared
    /infrastructure  # PostgreSQL, Redis, RabbitMQ, Logger, Auth
    /domain          # Entidades base, Value Objects, State Machines
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Configurar o ambiente, autenticação e trilha de auditoria.
*   **Entregáveis:**
    *   Setup do projeto (NestJS/TypeScript ou Spring Boot).
    *   Implementação do **RBAC/ABAC** (Middleware de permissões).
    *   **Audit Trail Interceptor:** Serviço global que captura toda alteração de estado (quem, quando, o quê).
*   **Risco:** Falha na granularidade das permissões. *Mitigação:* Testes unitários focados na matriz de permissões.

#### Fase 2: Ciclo Assistencial Core (Sprint 3-6)
*   **Objetivo:** Operacionalizar a jornada do paciente (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquinas de Estado para `EpisodioPaciente` e `Leito`.
    *   Módulo de Triagem (Manchester) e Prontuário Eletrónico.
    *   Integração com Redis para painéis de senhas em tempo real.
*   **Risco:** Concorrência na alocação de leitos. *Mitigação:* Uso de transações ACID no PostgreSQL com `SELECT FOR UPDATE`.

#### Fase 3: Logística e Suporte (Sprint 7-10)
*   **Objetivo:** Fluxo de materiais e integração com MDT.
*   **Entregáveis:**
    *   Fluxo de Requisição Interna (Enfermaria -> Farmácia/Armazém).
    *   Integração assíncrona via **RabbitMQ** para alertas de rutura de stock.
    *   Módulo de Esterilização (Rastreabilidade de lotes).
*   **Risco:** Quebra de stock por falha de comunicação. *Mitigação:* Padrão *Transactional Outbox* para garantir que o pedido seja registado e a mensagem enviada.

#### Fase 4: Governação e BI (Sprint 11-12)
*   **Objetivo:** Visibilidade gerencial e conformidade.
*   **Entregáveis:**
    *   Data Mart para relatórios (separado da base transacional).
    *   Dashboards de KPIs (Superset/PowerBI).
    *   Relatórios de Auditoria e Conformidade (Break-the-Glass logs).

---

### 3. Responsabilidades por Módulo (Matriz de Acesso)

| Módulo | Responsável Técnico | Regra de Negócio Crítica |
| :--- | :--- | :--- |
| **Urgência** | Dev Backend (Clínico) | Triagem prioritária e "Break-the-Glass" |
| **Internamento** | Dev Backend (Clínico) | Bloqueio de leito "sujo" (Higienização) |
| **ERP (Financeiro)** | Dev Backend (Admin) | Segregação de funções (SoD) no workflow |
| **Auditoria** | Dev Full-Stack (Sénior) | Imutabilidade dos logs de auditoria |

---

### 4. Riscos Técnicos e Mitigação

1.  **Integridade de Dados (ACID):**
    *   *Risco:* Inconsistência em movimentações de stock ou alocação de leitos.
    *   *Mitigação:* Uso estrito de transações de base de dados e *locking* otimista para evitar *race conditions*.
2.  **Performance em Consultas Pesadas:**
    *   *Risco:* Relatórios de BI degradarem o sistema de atendimento.
    *   *Mitigação:* Implementação de **Réplica de Leitura** no PostgreSQL e processamento de relatórios em *background* (Jobs).
3.  **Segurança de Dados Sensíveis:**
    *   *Risco:* Acesso indevido a prontuários.
    *   *Mitigação:* Criptografia em repouso (TDE) e logs de acesso detalhados para cada consulta a dados de pacientes.
4.  **Disponibilidade:**
    *   *Risco:* Indisponibilidade do sistema em momentos críticos.
    *   *Mitigação:* Arquitetura *Stateless* (JWT/Redis) permitindo escalabilidade horizontal com Load Balancer.

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O log de auditoria regista o `correlation_id` da requisição?
*   [ ] A regra de SoD impede que o solicitador aprove a própria compra?
*   [ ] O fluxo de "Break-the-Glass" dispara alerta para a Auditoria?
*   [ ] A máquina de estado impede a alta administrativa sem alta clínica?
*   [ ] Os testes de integração cobrem os fluxos críticos de transição de estado?

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional e na conformidade com as regras de negócio definidas.

---

### 1. Testes Unitários (Nível de Componente)
**Objetivo:** Validar a lógica de negócio isolada (ex.: máquinas de estado, cálculos de dosagem, validação de permissões).

*   **Comandos de Execução:**
    *   `mvn test` (Backend Java/Spring) ou `npm run test:unit` (Node.js/NestJS).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em classes de serviço e domínios.
    *   Validação de transições de estados (ex.: `AGUARDANDO_TRIAGEM` -> `EM_TRIAGEM` deve falhar se o utilizador não for `Enfermeiro`).
    *   Testes de *Boundary* para cálculos de stock (ex.: impedir stock negativo em farmácia).

### 2. Testes de Integração (Nível de Módulo)
**Objetivo:** Validar a comunicação entre módulos (ex.: Prescrição Médica -> Farmácia -> Stock) e a persistência no PostgreSQL.

*   **Comandos de Execução:**
    *   `mvn verify` (com perfis de integração) ou `npm run test:e2e`.
*   **Cenários Críticos:**
    *   **Fluxo de Prescrição:** Verificar se a baixa no stock da farmácia ocorre atomicamente após a confirmação da prescrição médica.
    *   **Trilha de Auditoria:** Validar se, após qualquer alteração em prontuário, um registo é criado na tabela `logs_auditoria` com `correlation_id`.
    *   **Mensageria:** Confirmar se o evento `AltaMedicaRegistada` é consumido pelo módulo de `HigienizacaoLeito` via RabbitMQ.
*   **Critérios de Conclusão:**
    *   Sucesso em 100% dos testes de persistência ACID.
    *   Verificação de integridade referencial entre `Paciente`, `Episódio` e `Prescrição`.

### 3. Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o sistema entrega valor operacional conforme a jornada do paciente e as regras RBAC.

*   **Critérios de Aceitação (Exemplos):**
    *   **Segregação de Funções (SoD):** O sistema deve bloquear a aprovação de uma compra pelo mesmo utilizador que a solicitou.
    *   **Break-the-Glass:** Em caso de emergência, o acesso a histórico restrito deve disparar um alerta imediato para a Auditoria Interna.
    *   **Fluxo de Alta:** O sistema deve impedir a `Alta Administrativa` se o estado do leito não estiver marcado como `AGUARDANDO_HIGIENIZACAO` após a `Alta Médica`.
*   **Critérios de Conclusão:**
    *   Assinatura de "Aceite" pelo Scrum Master após demonstração do fluxo completo (End-to-End).
    *   Relatório de conformidade de permissões (RBAC) validado por Auditoria.

### 4. Estratégia de Reporte de Bugs
Qualquer falha detetada durante os testes deve ser reportada seguindo o padrão:

1.  **Título:** [Módulo] - Descrição curta da falha.
2.  **Severidade:** (Bloqueante, Crítica, Maior, Menor).
3.  **Passos para Reproduzir:** Lista numerada de ações.
4.  **Resultado Esperado:** Conforme documentação funcional.
5.  **Resultado Obtido:** Com evidência (log ou screenshot).
6.  **Contexto:** (Ambiente, Perfil de Utilizador utilizado).

---
**Nota:** Este plano deve ser executado em ambiente de *Staging* espelhado (Docker Compose) antes de qualquer promoção para produção. A automação deve ser integrada no *pipeline* de CI/CD (GitHub Actions) como porta de qualidade obrigatória.

---
