# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica (infraestrutura e segurança) e o ciclo assistencial básico de Urgência, garantindo a integridade dos dados e a conformidade com as regras de negócio.

---

### Sprint 1: Fundação, Infraestrutura e Segurança (Duração: 2 semanas)
*Objetivo: Estabelecer o ambiente de desenvolvimento, autenticação e trilha de auditoria.*

1. **US01 - Configuração do Ambiente de CI/CD e Containerização**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Pipeline no GitHub Actions funcional; Imagens Docker para Backend (Spring Boot) e Frontend (Angular) configuradas; Healthchecks ativos.
2. **US02 - Implementação de Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Login funcional; Perfis (Médico, Enfermeiro, Rececionista) definidos; Acesso às rotas restrito conforme o perfil.
3. **US03 - Sistema de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Interceptador global que regista `user_id`, `action`, `timestamp` e `payload` em todas as operações de escrita (POST/PUT/DELETE).

---

### Sprint 2: Ciclo de Urgência - Admissão e Triagem (Duração: 2 semanas)
*Objetivo: Suportar a entrada do paciente e a classificação de risco.*

4. **US04 - Admissão de Paciente na Urgência**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Criação de ficha de episódio; Suporte a "Paciente Desconhecido" (ficha provisória); Validação de campos obrigatórios.
5. **US05 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Registo de sinais vitais; Seleção de cor de risco; Cálculo automático de prioridade na fila de espera médica.

---

### Sprint 3: Ciclo de Urgência - Atendimento e Desfecho (Duração: 2 semanas)
*Objetivo: Permitir a atuação médica e o encerramento do episódio.*

6. **US06 - Prontuário Eletrónico (Atendimento Médico)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Registo de anamnese e hipótese diagnóstica; Interface de prescrição de medicamentos; Pedido de exames simples.
7. **US07 - Máquina de Estado do Episódio**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Transições validadas (`ADMITIDO` -> `EM_ATENDIMENTO` -> `ENCERRADO`); Bloqueio de ações inválidas (ex: dar alta sem registo de desfecho).
8. **US08 - Desfecho e Alta**
   - **Prioridade:** Média
   - **Critérios de Aceitação:** Geração de resumo de alta; Bloqueio de novas prescrições após alta; Envio de alerta para higienização (se internado).

---

### Resumo do Backlog (Versão 0.1)

| ID | História | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| US01 | Infraestrutura CI/CD e Docker | Alta | 1 |
| US02 | Autenticação e RBAC | Alta | 1 |
| US03 | Trilha de Auditoria | Alta | 1 |
| US04 | Admissão de Paciente | Alta | 2 |
| US05 | Triagem de Risco | Alta | 2 |
| US06 | Prontuário Médico | Alta | 3 |
| US07 | Máquina de Estados | Alta | 3 |
| US08 | Desfecho e Alta | Média | 3 |

---

### Notas de Gestão:
* **Comunicação:** As Dailies ocorrerão via canal de comunicação da fábrica para garantir o alinhamento entre as equipas de Backend (Java) e Frontend (Angular).
* **Critérios de Aceitação:** Qualquer funcionalidade só será considerada "Done" se passar nos testes unitários e de integração definidos na Sprint, com a trilha de auditoria validada.
* **Próximos Passos:** A Versão 0.2 focará no Módulo de Internamento e Gestão de Stocks (Farmácia).

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do Frontend moderno, mantendo a persistência híbrida conforme a nossa *skill* oficial.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) para interfaces complexas e tipadas.
*   **Banco de Dados Relacional (Core):** **Supabase (PostgreSQL)** para transações ACID, prontuários e auditoria.
*   **Banco de Dados NoSQL (Logs/Eventos):** **MongoDB Atlas** para logs de auditoria imutáveis, sinais vitais em tempo real e documentos clínicos semiestruturados.
*   **Cache/Filas:** Redis (Sessões, rate limiting e painéis de senhas).
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração e escalabilidade.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por **Bounded Contexts** (domínios), garantindo que a lógica de negócio esteja isolada.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Angular com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **Comunicação:** API Gateway (Nginx) roteando para o backend, utilizando JWT para autenticação.

#### B. Camada de Aplicação (Backend - Spring Boot)
*   **API Gateway / Controller Layer:** Endpoints RESTful protegidos por Spring Security (RBAC/ABAC).
*   **Service Layer:** Onde residem as Máquinas de Estado (ex: transições de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO`).
*   **Domain Layer:** Entidades de negócio e regras de validação (ex: impedimento de alta sem prescrição).

#### C. Camada de Persistência (Híbrida)
*   **Relacional (Supabase/PostgreSQL):**
    *   Tabelas de alta consistência: `Pacientes`, `Prescricoes`, `Leitos`, `Financeiro`, `RH`.
    *   Uso de **JSONB** para formulários clínicos dinâmicos.
*   **NoSQL (MongoDB Atlas):**
    *   `Logs_Auditoria`: Registro imutável de quem acessou o quê.
    *   `Sinais_Vitais`: Série temporal de monitorização de pacientes.
    *   `Event_Store`: Histórico de eventos de domínio para rastreabilidade.

---

### 3. Limites e Integração (Event-Driven)

Para evitar o acoplamento excessivo, utilizamos um **Event Bus** interno (Spring Events) ou RabbitMQ:

1.  **Isolamento:** O módulo de `Faturação` não acede diretamente à base de dados da `Urgência`. Ele subscreve o evento `AltaMedicaRegistada`.
2.  **Segregação de Funções (SoD):** A camada de segurança (RBAC) é aplicada no nível da API, garantindo que o perfil `Médico` não tenha permissão de escrita no módulo `Financeiro`.
3.  **Break-the-Glass:** Implementado como um *Interceptor* no Spring Security que, ao ser ativado, dispara um log de alta prioridade para o MongoDB (Auditoria) e notifica a Comissão de Ética via fila assíncrona.

---

### 4. Checklist de Conformidade

*   [x] **ACID:** Garantido pelo PostgreSQL para dados críticos (Leitos/Medicamentos).
*   [x] **Audit Trail:** Logs estruturados no MongoDB com `correlation_id`.
*   [x] **Escalabilidade:** Backend *stateless* (Redis para sessões) permitindo replicação horizontal.
*   [x] **Manutenção:** Observabilidade via Prometheus + Grafana integrada aos logs JSON.
*   [x] **Segurança:** RBAC granular integrado ao Spring Security.

Esta arquitetura permite que o hospital comece com um monólito modular de alta performance e, caso o volume de dados de um setor específico (ex: Imagiologia) cresça exponencialmente, este possa ser extraído para um microsserviço independente sem alterar o core do sistema.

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
    /urgencia        # Triagem, Admissão, Fluxo de Manchester
    /internamento    # Gestão de Leitos, Prescrição, Alta
    /mdt             # Laboratório, Imagiologia, Farmácia
    /administrativo  # RH, Compras, Financeiro, Logística
    /governanca      # Auditoria, Pareceres, Ética
  /shared
    /infrastructure  # RabbitMQ, Redis, PostgreSQL, Logging
    /security        # RBAC/ABAC, JWT, Audit Trail
    /domain          # Entidades base, Value Objects
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
*   **Objetivo:** Estabelecer a base de autenticação e trilha de auditoria.
*   **Entregáveis:**
    *   `AuthService`: Implementação de RBAC/ABAC baseado nos perfis definidos (Médico, Enfermeiro, Diretor, etc.).
    *   `AuditInterceptor`: Middleware que intercepta todas as mutações de estado e regista no `AuditTrail` (tabela imutável).
    *   `StateMachines`: Definição das máquinas de estado para pacientes e processos financeiros.

#### Fase 2: Módulos Assistenciais (Core Clínico)
*   **Objetivo:** Digitalizar a jornada do paciente.
*   **Entregáveis:**
    *   Fluxo de Urgência (Admissão -> Triagem -> Atendimento).
    *   Gestão de Leitos (Bloqueio de leitos em higienização).
    *   Prescrição Médica (Interface com `MDT` para dispensa de fármacos).

#### Fase 3: Módulos de Suporte e Governação
*   **Objetivo:** Implementar fluxos de aprovação e logística.
*   **Entregáveis:**
    *   Workflow de Compras (Segregação de funções: Solicitante vs. Aprovador).
    *   Gestão de Escalas (Integração com RH).
    *   Dashboard de BI (Conexão ao *Data Mart* analítico).

---

### 3. Responsabilidades por Domínio

| Módulo | Responsável Técnico | Regra de Negócio Crítica |
| :--- | :--- | :--- |
| **Urgência** | Dev Backend (Node/Nest) | Triagem Manchester e "Break-the-Glass" |
| **Internamento** | Dev Backend (Node/Nest) | Bloqueio de alta sem alta médica |
| **Administrativo** | Dev Backend (Node/Nest) | Segregação de funções (SoD) em compras |
| **Infraestrutura** | DevOps / SRE | Backup WAL e monitorização Prometheus |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência na Alocação de Leitos:**
    *   *Risco:* Dois enfermeiros alocarem o mesmo leito simultaneamente.
    *   *Mitigação:* Uso de transações ACID no PostgreSQL com *pessimistic locking* (`SELECT FOR UPDATE`) na tabela de leitos.
2.  **Integridade da Trilha de Auditoria:**
    *   *Risco:* Manipulação de logs por utilizadores privilegiados.
    *   *Mitigação:* Logs armazenados em tabela *Append-Only* com permissões de escrita restritas ao serviço de auditoria (sem permissão de `UPDATE` ou `DELETE`).
3.  **Latência em Consultas Complexas:**
    *   *Risco:* Relatórios de BI afetarem a performance do atendimento.
    *   *Mitigação:* Implementação de *Read Replicas* no PostgreSQL e uso de *Data Mart* para consultas analíticas pesadas.
4.  **Falha na Comunicação Assíncrona:**
    *   *Risco:* Perda de eventos entre módulos (ex: Alta Médica não notificar Higienização).
    *   *Mitigação:* Implementação do padrão **Transactional Outbox** garantindo que o evento só é enviado ao RabbitMQ se a transação do banco for confirmada.

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O log de auditoria regista o `correlation_id` e o `perfil_ativo`?
*   [ ] A regra de SoD impede que o solicitante aprove a própria compra?
*   [ ] O sistema bloqueia a administração de fármacos sem prescrição ativa?
*   [ ] Existe um *healthcheck* configurado para o RabbitMQ e Redis?
*   [ ] O acesso "Break-the-Glass" dispara um alerta para a Auditoria Interna?

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade RBAC e fluxos críticos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot / NestJS)
**Objetivo:** Validar a lógica de negócio isolada (regras de domínio e máquinas de estado).

*   **Comandos de Execução:**
    *   `mvn test` (Java) ou `npm run test` (Node.js).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 85% nas classes de serviço.
    *   Validação de transições de estado: `AGUARDANDO_TRIAGEM` → `EM_ATENDIMENTO` deve falhar se não houver um médico atribuído.
    *   Cálculo de SLA: Validar se o cronjob de alerta de equipamentos críticos dispara corretamente quando o tempo de manutenção excede o limite.
    *   Regras de RBAC: Testar métodos de serviço com diferentes contextos de utilizador (ex: Médico não deve conseguir aceder a funções de `Financeiro`).

---

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos, persistência no PostgreSQL e mensageria (RabbitMQ/Kafka).

*   **Comandos de Execução:**
    *   `mvn verify -Pintegration-tests` ou `npm run test:e2e`.
*   **Critérios de Conclusão:**
    *   **Fluxo de Stock:** A baixa de um medicamento na `Farmácia` deve disparar um evento que atualiza o stock do setor solicitante (consistência eventual).
    *   **Trilha de Auditoria:** Qualquer alteração em tabelas críticas (ex: `PrescricaoMedica`) deve gerar um registo na tabela `AuditTrail` com `user_id`, `timestamp` e `ip_origem`.
    *   **Persistência:** Verificar se o particionamento de tabelas (ex: `logs_auditoria`) ocorre conforme o volume de dados definido.
    *   **Mensageria:** Garantir que, em caso de falha no serviço de notificação, a mensagem permaneça na fila (Dead Letter Queue) para reprocessamento.

---

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os requisitos funcionais e as jornadas clínicas.

*   **Comandos de Execução:**
    *   Execução manual guiada por scripts de cenário (User Acceptance Testing - UAT).
*   **Critérios de Conclusão:**
    *   **Jornada de Urgência:** O sistema deve permitir a abertura de ficha de "Paciente Desconhecido" e, após identificação, realizar a fusão de prontuários sem perda de histórico.
    *   **Segregação de Funções (SoD):** O utilizador que solicita a compra deve ser impedido pelo sistema de aprovar o orçamento ou confirmar a receção física (bloqueio de interface).
    *   **Break-the-Glass:** O acesso a prontuários restritos em emergência deve disparar um alerta imediato na dashboard da Auditoria Interna.
    *   **Interface:** O tempo de carregamento da lista de pacientes na urgência deve ser inferior a 2 segundos em condições de carga simulada.

---

### 4. Checklist de Qualidade (QA Gate)
Antes de qualquer envio para produção, o *build* deve passar pelos seguintes critérios:

1.  **Segurança:** Nenhum teste de vulnerabilidade (SAST/DAST) pode apresentar falhas de severidade "Alta" ou "Crítica".
2.  **Auditabilidade:** 100% das transações financeiras e clínicas devem possuir rastreabilidade imutável.
3.  **Performance:** O tempo de resposta de APIs críticas (ex: `GET /paciente/{id}/prontuario`) deve estar dentro do SLA definido.
4.  **Conformidade:** O sistema deve bloquear qualquer tentativa de alta hospitalar sem o registo prévio de `Alta Médica` ou `Óbito`.

---

**Nota:** A execução destes testes deve ser automatizada via **GitHub Actions** em cada *Pull Request*. Qualquer falha nos testes unitários ou de integração impedirá automaticamente o *merge* para a branch principal.

---
