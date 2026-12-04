# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Minimum Viable Product)** para o Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação de identidade, segurança e o fluxo clínico básico de Urgência, garantindo a rastreabilidade exigida.

---

### Sprint 1: Fundação, Segurança e Identidade
**Objetivo:** Estabelecer a infraestrutura de autenticação, RBAC e o registo base de pacientes.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US01 | Como Administrador de TI, quero configurar o RBAC para garantir que apenas perfis autorizados acedam aos módulos. | Alta | Definição de papéis (Médico, Enfermeiro, Admin); Login funcional com JWT; Bloqueio de acesso por perfil. |
| US02 | Como Rececionista, quero registar um paciente (mesmo que desconhecido) para iniciar um episódio de urgência. | Alta | Campos obrigatórios (Nome, Data Nasc, ID); Geração de número de processo único; Suporte a "Paciente Desconhecido". |
| US03 | Como Auditor, quero que todas as ações de login e registo sejam guardadas com timestamp e IP. | Alta | Registo em tabela de auditoria (Audit Trail) com ID_Utilizador, Ação e Timestamp. |

---

### Sprint 2: Fluxo Clínico de Urgência (Core)
**Objetivo:** Implementar a jornada do paciente na Urgência, desde a triagem até ao desfecho médico.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US04 | Como Enfermeiro, quero realizar a triagem de Manchester para definir a prioridade do paciente. | Alta | Registo de sinais vitais; Seleção de cor de risco; Atualização da fila de espera por prioridade. |
| US05 | Como Médico, quero visualizar o prontuário do paciente e prescrever medicação. | Alta | Visualização de histórico; Interface de prescrição; Validação de campos obrigatórios na receita. |
| US06 | Como Médico, quero registar o desfecho do episódio (Alta, Internamento ou Transferência). | Alta | Bloqueio de novas prescrições após alta; Geração de resumo de alta; Atualização do estado do episódio. |

---

### Sprint 3: Logística e Manutenção Preventiva Básica
**Objetivo:** Garantir a integração entre o clínico e o suporte operacional (Stocks e Ativos).

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US07 | Como Enfermeiro-Chefe, quero requisitar material médico para o meu setor. | Média | Formulário de requisição; Validação de stock disponível; Notificação para a Farmácia/Logística. |
| US08 | Como Gestor de Ativos, quero registar equipamentos críticos e agendar manutenções preventivas. | Média | Cadastro de equipamento (ID, Data última revisão); Alerta de manutenção vencida no dashboard. |
| US09 | Como Diretor Geral, quero visualizar um dashboard com o tempo médio de espera na Urgência. | Média | Gráfico de tempo real; Filtro por período; Exportação de dados para CSV/PDF. |

---

### Planeamento de Sprints (Estimativa)

*   **Sprint 1 (2 semanas):** Foco em Infraestrutura e Segurança (US01, US02, US03).
*   **Sprint 2 (2 semanas):** Foco em Fluxo Clínico (US04, US05, US06).
*   **Sprint 3 (2 semanas):** Foco em Logística e BI (US07, US08, US09).

---

### Critérios de Aceitação Globais (Definition of Done)
Para que qualquer tarefa seja considerada concluída:
1. **Código:** Passa nos testes unitários e segue as normas de *Clean Code* (Java/Spring Boot ou Node/NestJS).
2. **Segurança:** O endpoint respeita a política de RBAC definida na US01.
3. **Auditoria:** A ação gera um registo imutável na tabela de auditoria.
4. **UI/UX:** O componente segue o design responsivo e utiliza os códigos visuais de prioridade (ex: cores de Manchester).
5. **Documentação:** API documentada (Swagger/OpenAPI) e atualizada.

**Próximos Passos:**
*   Revisão da arquitetura de mensageria (RabbitMQ) para a comunicação assíncrona entre o módulo de Urgência e a Farmácia.
*   Definição do modelo de dados para a "Máquina de Estados" do paciente.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente a stack recomendada.

---

### 1. Stack Tecnológica (Proporcional e Robusta)

Para garantir a manutenção preventiva e a análise crítica, a stack foi selecionada para equilibrar o rigor clínico com a agilidade operacional:

*   **Backend:** **Java 21 + Spring Boot 3.x**. Escolhido pela robustez em transações ACID, tipagem forte e ecossistema maduro para regras de negócio complexas.
*   **Frontend:** **Angular 17+**. Ideal para formulários complexos (prontuários) e padronização de componentes em larga escala.
*   **Banco de Dados Principal:** **Supabase (PostgreSQL)**. Utilizado para toda a camada relacional (pacientes, escalas, prescrições, financeiro), garantindo integridade ACID.
*   **Banco de Dados NoSQL/Logs:** **MongoDB Atlas**. Utilizado para logs de auditoria imutáveis, sinais vitais de alta frequência e documentos clínicos semiestruturados.
*   **Cache/Filas:** **Redis** (sessões, rate limiting, painéis de urgência) e **RabbitMQ** (mensageria assíncrona entre módulos).
*   **Observabilidade:** **Prometheus + Grafana** para monitorização de saúde técnica e KPIs clínicos.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A arquitetura é desenhada para permitir a extração futura de módulos críticos (como Urgência) para microsserviços, sem reescrita da lógica de negócio.

#### A. Camada de Interface (Frontend)
*   **SPA (Single Page Application):** Angular com **RxJS** para gestão de estados em tempo real (ex: painel de triagem).
*   **Design System:** Componentes reutilizáveis focados em acessibilidade e baixa carga cognitiva para profissionais de saúde.

#### B. Camada de API e Orquestração (Gateway/BFF)
*   **API Gateway:** Ponto único de entrada (Nginx ou Spring Cloud Gateway) para autenticação (JWT) e *rate limiting*.
*   **BFF (Backend for Frontend):** Otimiza a entrega de dados para diferentes perfis (médicos vs. administrativos).

#### C. Camada de Domínio (Core Business)
*   **Bounded Contexts:** Separação estrita em módulos: `Urgencia`, `Internamento`, `MDT`, `Financeiro`, `RH`, `Auditoria`.
*   **Máquinas de Estado:** Implementadas via Spring State Machine para garantir que um paciente não salte etapas (ex: `Triagem` -> `Atendimento` -> `Alta`).
*   **Event-Driven:** Uso de eventos de domínio (ex: `AltaMedicaRegistada`) para disparar processos assíncronos (limpeza de leito, faturação).

#### D. Camada de Persistência (Data Access)
*   **PostgreSQL (Supabase):** Repositório de entidades transacionais (ACID).
*   **MongoDB (Atlas):** Repositório de eventos de auditoria e telemetria de dispositivos médicos.

---

### 3. Limites e Regras de Segurança

*   **Segregação de Funções (SoD):** A camada de serviço valida o `Perfil_Ativo` antes de cada operação. O sistema impede que o mesmo utilizador inicie e aprove a mesma transação financeira.
*   **Audit Trail:** Interceptores globais no Spring Boot capturam todas as alterações de estado, persistindo o `payload` original e o `user_id` no MongoDB.
*   **Break-the-Glass:** Endpoint específico com autenticação reforçada e alerta imediato para Auditoria Interna, permitindo acesso a prontuários em situações de emergência (risco de vida).
*   **Isolamento de Leitura:** Relatórios gerenciais e BI (Apache Superset) conectam-se apenas a uma **Réplica de Leitura** do PostgreSQL, garantindo que consultas pesadas não impactem o atendimento clínico.

---

### 4. Checklist de Escalabilidade

1.  **Stateless:** A API não armazena sessão localmente; utiliza Redis para persistência de sessão e JWT para autorização.
2.  **Particionamento:** Tabelas de `logs_auditoria` e `sinais_vitais` particionadas por data no PostgreSQL.
3.  **Outbox Pattern:** Uso de tabela de eventos no PostgreSQL para garantir que mensagens enviadas ao RabbitMQ sejam atómicas com a transação principal.
4.  **CI/CD:** Pipeline automatizado (GitHub Actions) com análise estática de código (SonarQube) e testes de integração obrigatórios para fluxos críticos (ex: prescrição médica).

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura deve garantir o desacoplamento de domínios, facilitando a extração futura para microsserviços.

```text
/src
  /modules
    /urgencia        # Fluxo de triagem e atendimento agudo
    /internamento    # Gestão de camas, bloco e UCI
    /mdt             # Laboratório, Imagiologia, Farmácia
    /administrativo  # RH, Finanças, Compras, Logística
    /governacao      # Auditoria, Jurídico, Dashboards
    /shared          # Kernel: Auth, AuditTrail, EventBus, SharedTypes
  /config            # Configuração de infra (PostgreSQL, Redis, RabbitMQ)
  /infrastructure    # Repositórios, Interceptors de Auditoria
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
* **Objetivo:** Estabelecer a base de autenticação, RBAC e trilha de auditoria.
* **Tarefas:**
    1. Implementar `AuditTrailInterceptor`: Captura automática de `user_id`, `action`, `payload_diff` e `timestamp`.
    2. Configurar RBAC: Middleware que valida permissões baseadas no perfil (Direção, Médico, Enfermeiro, etc.).
    3. Implementar `BreakTheGlass` (Contingência): Endpoint de acesso de emergência com logging de alta prioridade.

#### Fase 2: Ciclo Assistencial (Core Clínico)
* **Objetivo:** Permitir a jornada do paciente desde a admissão até o desfecho.
* **Tarefas:**
    1. Máquina de Estado: Implementar transições de `Episodio` (Urgência/Internamento).
    2. Módulo de Triagem: Registo de sinais vitais e Manchester.
    3. Prontuário Eletrónico: Estrutura JSONB para formulários dinâmicos.

#### Fase 3: Logística e Suporte (Core de Apoio)
* **Objetivo:** Gestão de stocks e fluxos de aprovação.
* **Tarefas:**
    1. Workflow de Requisição: Implementar o padrão *Transactional Outbox* para garantir que a baixa no stock ocorra apenas se a requisição for validada.
    2. Alçadas de Aprovação: Motor de regras para compras (ex: valor > X exige parecer jurídico/auditoria).

---

### 3. Responsabilidades por Módulo

| Módulo | Responsabilidade Técnica | Dependência |
| :--- | :--- | :--- |
| **Auth/Audit** | Garantir imutabilidade dos logs | Nenhuma |
| **Urgência** | Baixa latência, alta disponibilidade | Auth, MDT (Exames) |
| **Internamento** | Consistência de alocação de leitos | Auth, Serviços Gerais |
| **Administrativo** | Integridade transacional (ACID) | Auth, Logística |

---

### 4. Riscos Técnicos e Mitigação

1. **Risco: Concorrência na Alocação de Leitos**
    * *Mitigação:* Utilizar bloqueios otimistas (*Optimistic Locking*) no PostgreSQL (`versioning` de registos) para evitar que dois enfermeiros aloquem o mesmo leito simultaneamente.
2. **Risco: Gargalo em Relatórios (BI)**
    * *Mitigação:* Implementar **CQRS** (Command Query Responsibility Segregation). Utilizar a base de leitura (Read Replica) para o Apache Superset, isolando o tráfego transacional.
3. **Risco: Falha na Comunicação Assíncrona**
    * *Mitigação:* Utilizar o padrão **Transactional Outbox** com RabbitMQ. Se o serviço de mensageria falhar, os eventos ficam na base de dados para reprocessamento automático.
4. **Risco: Auditoria Incompleta**
    * *Mitigação:* Implementar *Decorators* em todos os métodos de escrita/alteração que obriguem a passagem do contexto de auditoria.

---

### 5. Critérios de Verificação (Checklist de Qualidade)
* [ ] **SoD (Segregation of Duties):** O utilizador que solicita a compra não consegue aprovar o pagamento.
* [ ] **Audit Trail:** Cada alteração em prontuário ou movimento financeiro gera um log imutável.
* [ ] **Healthchecks:** APIs expõem `/health` com verificação de conectividade ao Redis e PostgreSQL.
* [ ] **Performance:** Consultas de triagem e alocação de leitos respondem abaixo de 200ms.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA) do Sistema de Gestão Hospitalar (HIS), apresento o plano de testes estruturado para garantir a integridade, segurança e conformidade do sistema.

---

### 1. Plano de Testes Unitários (Backend - Java/Spring)
**Objetivo:** Validar a lógica de negócio isolada (serviços e máquinas de estado).

*   **Comandos de Execução:** `mvn test` (JUnit 5 + Mockito).
*   **Escopo:**
    *   **Máquinas de Estado:** Validar transições (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO` deve falhar se o perfil não for `MEDICO`).
    *   **Regras de Negócio:** Cálculo de prioridade de triagem (Manchester) e validação de stocks mínimos.
    *   **Segurança:** Testar filtros de acesso (RBAC) em métodos de serviço.
*   **Critério de Conclusão:** 100% de cobertura de ramos (*branch coverage*) nas classes de domínio e serviços críticos.

### 2. Plano de Testes de Integração (Backend & Infraestrutura)
**Objetivo:** Validar a comunicação entre módulos, persistência e mensageria.

*   **Comandos de Execução:** `mvn verify` (Testcontainers para PostgreSQL e RabbitMQ).
*   **Escopo:**
    *   **Persistência:** Validar transações ACID em operações de internamento (alocação de leito + registo de auditoria).
    *   **Mensageria:** Verificar se o evento `AltaMedicaRegistada` dispara corretamente a notificação para o módulo de `HigienizacaoLeito`.
    *   **Auditoria:** Verificar se cada alteração em tabelas sensíveis gera um registo na tabela `logs_auditoria` com `correlation_id`.
*   **Critério de Conclusão:** Sucesso em 100% dos testes de fluxo de ponta a ponta (*End-to-End*) sem falhas de integridade referencial.

### 3. Plano de Testes de Aceitação (Scrum Master / Funcional)
**Objetivo:** Validar se o sistema cumpre os requisitos de negócio e fluxos hospitalares.

*   **Critérios de Aceitação (Exemplos):**
    *   **Segregação de Funções (SoD):** O utilizador com perfil `COMPRAS` não deve conseguir aprovar a sua própria requisição de stock.
    *   **Break-the-Glass:** O acesso a prontuário restrito por um médico em emergência deve gerar um alerta imediato na `Auditoria Interna`.
    *   **Fluxo de Alta:** O sistema deve bloquear a `Alta Administrativa` se não existir um registo de `Alta Médica` prévio.
*   **Comandos de Execução:** Execução manual de *Checklists* de fluxos (Jira/TestRail) e testes de interface (Cypress/Playwright).
*   **Critério de Conclusão:** Aprovação formal do Scrum Master em todos os fluxos descritos na "Matriz Consolidada de Permissões" (Documento 2, Seção 7).

### 4. Checklist de Qualidade (Gate de Produção)
Antes de qualquer envio para produção, os seguintes itens devem ser verificados:

1.  **Análise Estática:** `SonarQube` com 0 *blockers* e 0 *criticals* de segurança.
2.  **Audit Trail:** Confirmação de que todos os logs de auditoria estão a ser persistidos em formato JSON.
3.  **Performance:** Latência de resposta para consultas de prontuário < 200ms (em ambiente de staging).
4.  **Segurança:** Validação de que tokens JWT expiram conforme a política e que não há exposição de dados sensíveis em logs.

---
**Nota:** Este plano deve ser executado em ambiente de *Staging* espelhado (Docker Compose) antes de qualquer promoção para o ambiente de produção.

---
