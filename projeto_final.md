# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica, a segurança (RBAC) e o fluxo clínico básico de Urgência, garantindo a integridade dos dados desde o primeiro dia.

---

### Sprint 1: Fundação, Segurança e Infraestrutura (Duração: 2 semanas)
*Objetivo: Estabelecer o ambiente de desenvolvimento, autenticação e a estrutura base de dados.*

1. **US01 - Configuração do Ambiente e CI/CD**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Pipeline no GitHub Actions configurado; Docker Compose funcional para PostgreSQL e Redis; Testes unitários rodando automaticamente no commit.
2. **US02 - Implementação de RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Sistema de login funcional; Middleware de autorização validando perfis (Médico, Enfermeiro, Rececionista, Admin); Bloqueio de rotas por perfil.
3. **US03 - Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Interceptor implementado que regista em tabela imutável: `utilizador_id`, `acao`, `timestamp` e `ip_origem` para toda alteração de dados.

---

### Sprint 2: Fluxo de Urgência - Admissão e Triagem (Duração: 2 semanas)
*Objetivo: Capacitar o hospital a admitir pacientes e realizar a triagem de risco.*

4. **US04 - Registo de Admissão (Episódio de Urgência)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Formulário de admissão com suporte a "Paciente Desconhecido"; Criação de ID de episódio único; Validação de campos obrigatórios.
5. **US05 - Triagem de Manchester (Enfermagem)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Registo de sinais vitais e queixa principal; Cálculo automático de prioridade (cor); Bloqueio de alteração de triagem após submissão (apenas via auditoria).

---

### Sprint 3: Fluxo de Urgência - Atendimento e Desfecho (Duração: 2 semanas)
*Objetivo: Permitir que o médico atenda o paciente e defina o desfecho clínico.*

6. **US06 - Prontuário Médico (Anamnese e Prescrição)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Interface para evolução clínica; Módulo de prescrição com validação de campos; Bloqueio de prescrição para utilizadores sem perfil médico.
7. **US07 - Máquina de Estados do Episódio**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Transições validadas: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO` -> `ENCERRADO`; Impedir alta sem registo de desfecho médico.
8. **US08 - Gestão de Desfechos (Alta/Internamento)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:** Geração de sumário de alta; Se "Internamento", disparar evento para o módulo de Gestão de Leitos.

---

### Sprint 4: Logística e Manutenção Preventiva (Duração: 2 semanas)
*Objetivo: Garantir que o sistema de suporte operacional esteja funcional.*

9. **US09 - Requisição Interna de Materiais**
   - **Prioridade:** Média
   - **Critérios de Aceitação:** Enfermeiro-Chefe cria requisição; Validação de stock disponível; Notificação para a Farmácia/Logística.
10. **US10 - Dashboard de Observabilidade (Prometheus/Grafana)**
    - **Prioridade:** Média
    - **Critérios de Aceitação:** Monitorização de latência de API e taxa de erros 5xx; Alerta configurado para indisponibilidade do banco de dados.

---

### Notas de Gestão (Scrum Master)
*   **Critérios de Aceitação:** Todos os itens acima devem ser validados através de testes de integração (Postman/Cypress) antes da entrega da Sprint.
*   **Comunicação:** As "Daily Standups" ocorrerão via canal de comunicação da fábrica, focando em impedimentos de integração entre módulos (ex: comunicação entre Módulo Clínico e Módulo Logístico).
*   **Segurança:** A segregação de funções (SoD) será verificada em cada US que envolva aprovação financeira ou clínica.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo as diretrizes de arquitetura híbrida e modular.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java para o core transacional e a flexibilidade do PostgreSQL para a integridade dos dados.

*   **Backend:** Java 21 + Spring Boot (Arquitetura Modular Monolith).
*   **Banco de Dados Principal:** PostgreSQL (Supabase como camada de gestão e autenticação).
*   **Banco de Dados NoSQL/Logs:** MongoDB Atlas (Logs de auditoria, telemetria e prontuários clínicos semi-estruturados).
*   **Cache/Filas:** Redis (Sessões, rate limiting, painéis de urgência em tempo real).
*   **Frontend:** Angular (TypeScript) para interfaces complexas e formulários clínicos.
*   **Infraestrutura:** Docker + Kubernetes (Orquestração) + Nginx (Load Balancer).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é dividida por **Bounded Contexts** para garantir o desacoplamento lógico, permitindo que cada módulo evolua de forma independente.

#### A. Camada de Interface (Frontend)
*   **SPA (Single Page Application):** Angular com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **Comunicação:** API RESTful protegida por JWT (JSON Web Tokens) e RBAC.

#### B. Camada de Aplicação (Backend - Core)
*   **API Gateway/Controller:** Ponto único de entrada com validação de segurança.
*   **Service Layer:** Onde residem as Máquinas de Estado (ex: transições de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO`).
*   **Domain Layer:** Regras de negócio puras (POJOs), protegidas de dependências externas.
*   **Infrastructure Layer:** Implementação de repositórios (Spring Data JPA) e adaptadores para mensageria (RabbitMQ).

#### C. Camada de Persistência (Dados)
*   **PostgreSQL (Relacional):** Tabelas transacionais (Pacientes, Prescrições, Escalas, Financeiro). Uso de *Schema* por módulo para isolamento.
*   **MongoDB (NoSQL):** Armazenamento de *Audit Trail* (trilha de auditoria imutável) e documentos clínicos dinâmicos (JSONB).

---

### 3. Limites e Comunicação entre Componentes

Para garantir a integridade e evitar o acoplamento excessivo:

1.  **Comunicação Síncrona:** Apenas dentro do mesmo contexto (ex: Módulo de Urgência consulta o Módulo de Pacientes).
2.  **Comunicação Assíncrona (Event-Driven):** Entre contextos distintos via **RabbitMQ**.
    *   *Exemplo:* Quando o módulo de `Internamento` regista `AltaMedica`, publica um evento `AltaMedicaRegistada`. O módulo de `ServiçosGerais` consome este evento para disparar a tarefa de `HigienizacaoLeito`.
3.  **Segregação de Funções (SoD):** A camada de aplicação valida o perfil (RBAC) antes de qualquer operação de escrita, garantindo que o utilizador com perfil "Médico" não aceda a funções de "Compras/Financeiro".

---

### 4. Estratégia de Observabilidade
*   **Logs Estruturados:** Todos os serviços enviam logs em formato JSON para o MongoDB, contendo `correlation_id` para rastreio de ponta a ponta.
*   **Monitoramento:** Prometheus para coletar métricas de JVM e latência de banco de dados, com dashboards no Grafana para visualização de KPIs hospitalares (tempo de espera, ocupação de leitos).

---

### 5. Checklist de Conformidade
*   [x] **ACID:** Garantido pelo PostgreSQL para transações financeiras e clínicas.
*   [x] **Auditoria:** Trilha imutável no MongoDB com registo de `utilizador_id`, `acao` e `timestamp`.
*   [x] **Escalabilidade:** Backend *stateless* permite escalar horizontalmente instâncias do Spring Boot.
*   [x] **Segurança:** RBAC/ABAC implementado via Spring Security, integrando com o sistema de autenticação do Supabase.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) numa abordagem de **Monólito Modular**, garantindo a conformidade com as regras de negócio e a segregação de funções (SoD) exigidas.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de domínios (Bounded Contexts) para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia          # Fluxo de triagem e atendimento agudo
    /internamento      # Gestão de leitos, cirurgias e alta
    /mdt               # Laboratório, Imagiologia, Farmácia
    /administrativo    # RH, Compras, Finanças, Logística
    /governacao        # Auditoria, Jurídico, Dashboards
  /shared
    /infrastructure    # Database, Redis, RabbitMQ, Logger
    /security          # RBAC, ABAC, JWT, Audit Trail
    /utils             # Máquinas de Estado, Validações
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
*   **Objetivo:** Estabelecer a infraestrutura de autenticação e auditoria.
*   **Tarefas:**
    *   Configuração do PostgreSQL com `JSONB` para prontuários dinâmicos.
    *   Implementação do middleware de **Audit Trail** (interceptador que captura `user_id`, `action`, `payload_before`, `payload_after`).
    *   Configuração do **RBAC/ABAC** (Middleware de autorização baseado nos perfis definidos na especificação).
*   **Risco:** Falha na trilha de auditoria (Mitigação: Testes de integração obrigatórios em cada transação).

#### Fase 2: Ciclo Assistencial (Core Clínico)
*   **Objetivo:** Implementar a jornada do paciente (Urgência e Internamento).
*   **Tarefas:**
    *   Máquina de Estado para `Episódio` (Triagem $\rightarrow$ Atendimento $\rightarrow$ Alta).
    *   Módulo de Prescrição Médica (bloqueio de edição após assinatura).
    *   Gestão de Leitos (bloqueio de alocação se `status != LIVRE`).
*   **Risco:** Inconsistência na alocação de leitos (Mitigação: Transações ACID no PostgreSQL).

#### Fase 3: Ciclo de Suporte e Logística
*   **Objetivo:** Implementar o workflow de compras e aprovações.
*   **Tarefas:**
    *   Workflow de Requisição Interna (Solicitação $\rightarrow$ Validação Técnica $\rightarrow$ Baixa de Stock).
    *   Segregação de Funções (SoD): Validar que o `Solicitante` não é o `Aprovador`.
    *   Integração com RabbitMQ para notificações de rutura de stock.

#### Fase 4: Observabilidade e BI
*   **Objetivo:** Monitorização e suporte à decisão.
*   **Tarefas:**
    *   Configuração de logs estruturados (JSON) com `correlation_id`.
    *   Setup do Prometheus/Grafana para métricas de latência e saúde do sistema.
    *   Criação de *Data Mart* para relatórios no Apache Superset.

---

### 3. Responsabilidades por Módulo

| Módulo | Responsável Técnico | Dependência Crítica |
| :--- | :--- | :--- |
| **Core/Segurança** | Arquiteto de Sistemas | RBAC e Auditoria Imutável |
| **Urgência/Internamento** | Dev Backend (Sénior) | Máquina de Estado do Paciente |
| **MDT/Farmácia** | Dev Backend | Integração com Stock (Logística) |
| **Administrativo** | Dev Full-Stack | Workflow de Aprovação (Alçadas) |
| **Infra/DevOps** | Engenheiro de DevOps | CI/CD e Backup (WAL Archiving) |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência na Alocação de Leitos:**
    *   *Risco:* Dois utilizadores alocarem o mesmo leito simultaneamente.
    *   *Mitigação:* Utilizar `SELECT FOR UPDATE` no PostgreSQL para garantir bloqueio pessimista durante a transação de alocação.
2.  **Performance em Consultas de Auditoria:**
    *   *Risco:* A tabela de auditoria crescer exponencialmente.
    *   *Mitigação:* Implementar **particionamento de tabelas** por data (ex: mensal) no PostgreSQL.
3.  **Falha na Comunicação Assíncrona:**
    *   *Risco:* Perda de eventos (ex: `AltaMedica` não disparar `HigienizacaoLeito`).
    *   *Mitigação:* Implementar o padrão **Transactional Outbox** para garantir que o evento só é enviado se a transação no banco for confirmada.
4.  **Segurança de Dados Sensíveis:**
    *   *Risco:* Acesso indevido a prontuários.
    *   *Mitigação:* Implementar o mecanismo de **"Break-the-Glass"** com registo obrigatório de justificativa e alerta imediato para a Auditoria Interna.

---

### 5. Critérios de Verificação (Definition of Done)
*   **Audit Trail:** Toda ação de escrita gera um registo imutável.
*   **SoD:** Testes unitários validam que perfis administrativos não acedem a prontuários clínicos.
*   **Disponibilidade:** Healthchecks configurados para todos os serviços (API, Redis, RabbitMQ).
*   **Integridade:** Nenhuma alta administrativa sem registo de alta clínica.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na robustez, integridade transacional e conformidade com os fluxos operacionais definidos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot/Node.js)
**Objetivo:** Validar a lógica de negócio isolada e a integridade das Máquinas de Estado.

*   **Comandos/Ações:**
    *   Executar `mvn test` ou `npm test` com cobertura mínima de 80%.
    *   Validar transições de estados (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
    *   Testar regras de cálculo de prioridade (Triagem de Manchester).
*   **Critérios de Conclusão:**
    *   100% dos testes de transição de estado aprovados.
    *   Nenhuma falha em cálculos de dosagem ou validação de campos obrigatórios.

### 2. Plano de Testes de Integração
**Objetivo:** Garantir a comunicação entre módulos (ex: Prescrição -> Farmácia -> Stock).

*   **Comandos/Ações:**
    *   **Fluxo de Stock:** Simular uma prescrição médica e verificar se o evento `MedicamentoPrescrito` dispara a baixa automática na `Farmácia`.
    *   **Fluxo de Auditoria:** Realizar uma alteração em registo clínico e verificar se o `Audit Trail` regista `utilizador_id`, `timestamp` e `dados_anteriores`.
    *   **Fluxo de Mensageria:** Verificar se o RabbitMQ processa a fila de `AlertaCritico` quando o SLA de um chamado de manutenção é excedido.
*   **Critérios de Conclusão:**
    *   Consistência ACID verificada no PostgreSQL após falha simulada (rollback).
    *   Logs estruturados (JSON) gerados corretamente com `correlation_id` em todas as chamadas.

### 3. Plano de Testes de Aceitação (UAT)
**Objetivo:** Validar se o sistema cumpre as regras de negócio e as permissões (RBAC).

*   **Cenários de Teste:**
    1.  **Segregação de Funções (SoD):** Tentar realizar uma compra com perfil de `Médico` (deve ser bloqueado).
    2.  **Break-the-Glass:** Tentar aceder a prontuário restrito sem justificativa (bloqueado) vs. com justificativa (permitido com log de alerta).
    3.  **Fluxo de Alta:** Tentar dar `Alta Administrativa` sem `Alta Médica` registada (deve ser bloqueado pelo sistema).
*   **Critérios de Conclusão:**
    *   Aprovação formal do Scrum Master quanto à conformidade das permissões RBAC.
    *   Interface de utilizador validada quanto ao uso de códigos visuais (ex: cores de prioridade de Manchester).

### 4. Reporte de Bugs e Falhas
Qualquer falha detetada seguirá o formato de reporte obrigatório:
*   **ID do Bug:** [HIS-XXX]
*   **Severidade:** (Crítica/Alta/Média/Baixa)
*   **Descrição:** Comportamento esperado vs. Comportamento real.
*   **Passos para Reproduzir:** Sequência de ações no sistema.
*   **Evidência:** Log associado ou print da interface.

---

**Nota de QA:** A execução destes testes é pré-requisito para qualquer *merge* para o ambiente de *Staging*. A conformidade com a trilha de auditoria é o critério de bloqueio principal para qualquer funcionalidade.

---
