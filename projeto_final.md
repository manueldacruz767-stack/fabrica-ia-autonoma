# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a espinha dorsal do **Ciclo Assistencial** e a **Segurança de Acesso (RBAC)**, fundamentais para a operação clínica segura.

---

### Sprint 1: Fundação, Identidade e Acesso
**Objetivo:** Estabelecer a infraestrutura base, autenticação e gestão de perfis (RBAC).

*   **US01: Autenticação e Gestão de Perfis (RBAC)**
    *   *Prioridade:* Alta
    *   *Critérios de Aceitação:*
        *   Login único com suporte a perfis (Médico, Enfermeiro, Administrativo).
        *   O sistema bloqueia acesso a módulos não permitidos pelo perfil.
        *   Registo de *Audit Trail* (quem acedeu e quando).
*   **US02: Registo de Paciente (Admissão)**
    *   *Prioridade:* Alta
    *   *Critérios de Aceitação:*
        *   Criação de ficha de paciente com dados básicos.
        *   Suporte a "Paciente Desconhecido" (ficha provisória).
        *   Validação de campos obrigatórios.

---

### Sprint 2: Fluxo de Urgência (Core Clínico)
**Objetivo:** Implementar o fluxo de atendimento de urgência, desde a triagem até ao desfecho.

*   **US03: Triagem de Risco (Manchester)**
    *   *Prioridade:* Alta
    *   *Critérios de Aceitação:*
        *   Registo de sinais vitais e queixa principal.
        *   Atribuição de cor de prioridade (Manchester).
        *   O sistema ordena a fila de espera médica automaticamente por prioridade.
*   **US04: Atendimento Médico e Prescrição**
    *   *Prioridade:* Alta
    *   *Critérios de Aceitação:*
        *   Médico consegue registar anamnese e evolução clínica.
        *   Interface para prescrição de medicamentos (ligada ao catálogo).
        *   Bloqueio de prescrição sem identificação do médico logado.

---

### Sprint 3: Gestão de Internamento e Logística
**Objetivo:** Controlar a ocupação hospitalar e o consumo de recursos.

*   **US05: Gestão de Leitos e Internamento**
    *   *Prioridade:* Média
    *   *Critérios de Aceitação:*
        *   Visualização do estado dos leitos (Livre, Ocupado, Higienização).
        *   Bloqueio de alocação em leitos com estado "AGUARDANDO_HIGIENIZACAO".
        *   Registo de alta médica como pré-requisito para alta administrativa.
*   **US06: Requisição Interna de Materiais**
    *   *Prioridade:* Média
    *   *Critérios de Aceitação:*
        *   Enfermeiro-Chefe solicita stock ao armazém.
        *   Sistema verifica disponibilidade e gera alerta de rutura.
        *   Registo de entrega com assinatura digital (ID do utilizador).

---

### Sprint 4: Observabilidade e Auditoria
**Objetivo:** Garantir a conformidade e a saúde do sistema.

*   **US07: Trilha de Auditoria (Audit Trail)**
    *   *Prioridade:* Alta
    *   *Critérios de Aceitação:*
        *   Qualquer alteração em dados clínicos gera um log imutável (JSON).
        *   Relatório de acessos excecionais (*Break-the-Glass*).
*   **US08: Monitorização de Saúde (Healthchecks)**
    *   *Prioridade:* Média
    *   *Critérios de Aceitação:*
        *   Dashboard no Grafana com latência de API e estado do PostgreSQL.
        *   Alertas automáticos para falhas de conexão com a base de dados.

---

### Resumo do Planeamento (Roadmap V0.1)

| Sprint | Foco | Entregáveis Principais |
| :--- | :--- | :--- |
| **S1** | Infraestrutura | Auth, RBAC, Registo de Paciente |
| **S2** | Urgência | Triagem, Fila Médica, Prescrição |
| **S3** | Internamento | Gestão de Leitos, Requisições de Stock |
| **S4** | Governação | Auditoria, Logs, Monitorização |

**Nota do Scrum Master:** Os critérios de aceitação foram desenhados para serem testáveis via testes de integração e testes de aceitação (BDD). A segregação de funções (SoD) será validada em cada *pull request* de funcionalidade que envolva transações financeiras ou clínicas.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do Frontend moderno, mantendo a persistência híbrida conforme a skill oficial.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) para interfaces complexas e tipagem forte.
*   **Banco Relacional (Dados Críticos):** **Supabase (PostgreSQL)** para gestão de prontuários, escalas, financeiro e auditoria (ACID).
*   **Banco NoSQL (Logs/Logs Clínicos):** **MongoDB Atlas** para armazenamento de logs de auditoria, sinais vitais em alta frequência e documentos clínicos não estruturados.
*   **Cache/Mensageria:** Redis (Sessões/Filas rápidas) + RabbitMQ (Eventos de domínio/Integrações).
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração e escalabilidade.

---

### 2. Desenho da Arquitetura em Camadas

A arquitetura é organizada para garantir o desacoplamento entre as regras de negócio e a persistência.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Angular com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **State Management:** NgRx para gerir estados complexos de formulários clínicos.
*   **Comunicação:** Axios/Fetch com interceptadores para gestão de JWT e tratamento de erros globais.

#### B. Camada de Aplicação (Backend - Modular Monolith)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, Financeiro, RH).
*   **API Gateway:** Ponto único de entrada para autenticação (RBAC/ABAC) e rate limiting.
*   **Event Bus:** Comunicação assíncrona entre módulos via RabbitMQ (ex: `AltaMedicaRegistada` -> `LimpezaLeito`).

#### C. Camada de Domínio (Regras de Negócio)
*   **State Machines:** Implementação rigorosa para fluxos clínicos (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
*   **Audit Trail:** Interceptor global que captura mudanças de estado e persiste no **MongoDB Atlas**.

#### D. Camada de Persistência (Dados)
*   **Supabase (PostgreSQL):** Tabelas relacionais para dados que exigem integridade transacional (Pacientes, Prescrições, Escalas, Contabilidade).
*   **MongoDB Atlas:** Coleções para dados flexíveis e logs de auditoria (Audit Logs, Sinais Vitais, Formulários Dinâmicos).

---

### 3. Limites e Segregação de Responsabilidades

Para garantir a segurança e a conformidade (SoD - Segregation of Duties):

1.  **Isolamento de Contexto:** O módulo financeiro não tem acesso direto às tabelas de prontuário clínico; a comunicação é feita via eventos ou APIs internas protegidas.
2.  **RBAC/ABAC:** O controlo de acesso é validado na camada de API Gateway e reforçado na camada de serviço, garantindo que apenas perfis autorizados (ex: Médico) assinem documentos clínicos.
3.  **Auditoria Imutável:** Toda alteração em dados sensíveis é registada no MongoDB com `correlation_id`, `user_id` e `timestamp`, garantindo a rastreabilidade exigida por auditorias hospitalares.
4.  **Contingência:** O sistema implementa o padrão *Break-the-Glass* (acesso de emergência), onde o acesso a dados restritos gera um alerta imediato para a Auditoria Interna.

---

### 4. Resumo da Estrutura de Comunicação
*   **Síncrona (REST/gRPC):** Utilizada para consultas de leitura e operações que exigem resposta imediata (ex: consulta de stock).
*   **Assíncrona (RabbitMQ):** Utilizada para processos de longa duração ou integração entre departamentos (ex: pedido de exames, alertas de manutenção, notificações de alta).

Esta arquitetura permite que o hospital comece com um monólito modular de fácil gestão e, caso um serviço (como a Urgência) exija escala massiva, possa ser extraído para um microsserviço independente sem alterar a lógica de negócio central.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A organização do projeto seguirá o padrão de domínios para garantir o desacoplamento:

```text
/src
  /modules
    /urgencia          # Triagem, Admissão, Fluxo de Manchester
    /internamento      # Gestão de Leitos, Prescrição, Alta
    /mdt               # Laboratório, Imagiologia, Farmácia
    /administrativo    # RH, Compras, Finanças, Logística
    /governanca        # Auditoria, Pareceres Jurídicos, Dashboards
  /shared
    /infrastructure    # Database, RabbitMQ, Redis, Logging
    /security          # RBAC/ABAC, JWT, Audit Trail
    /events            # Event Bus (Domain Events)
```

---

### 2. Plano de Implementação por Fases

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Configurar o esqueleto, autenticação e trilha de auditoria.
*   **Entregáveis:**
    *   Setup do PostgreSQL com `JSONB` e `Audit Trail` (triggers de auditoria).
    *   Implementação do middleware de **RBAC/ABAC** (baseado na matriz do documento de especificação).
    *   Configuração do Redis para cache de permissões e sessões.
*   **Responsabilidade:** Arquiteto de Software / Backend Lead.

#### Fase 2: Módulos Core (Sprint 3-6)
*   **Objetivo:** Implementar o Ciclo Assistencial (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquinas de Estado para episódios (`ADMITIDO` -> `TRIAGEM` -> `ATENDIMENTO`).
    *   Gestão de Leitos (bloqueios de higienização).
    *   Sistema de prescrição médica com validação de interações.
*   **Responsabilidade:** Equipa de Backend (Node.js/TypeScript).

#### Fase 3: Logística e Integração (Sprint 7-9)
*   **Objetivo:** Fluxo de consumo interno e MDT.
*   **Entregáveis:**
    *   Integração com RabbitMQ para eventos de `AltaMedicaRegistada` (dispara `HigienizacaoLeito`).
    *   Módulo de Farmácia e Armazém (baixa automática de stock).
*   **Responsabilidade:** Equipa de Backend e Engenharia de Dados.

#### Fase 4: Governação e BI (Sprint 10+)
*   **Objetivo:** Relatórios, Auditoria e Dashboards.
*   **Entregáveis:**
    *   Data Mart para Apache Superset (segregado do transacional).
    *   Painéis de KPIs (Tempo de espera, Taxa de ocupação).
*   **Responsabilidade:** Equipa de BI / DevOps.

---

### 3. Matriz de Responsabilidades (RACI)

| Atividade | Direção Clínica | Direção Admin | TI / Dev | Auditoria |
| :--- | :---: | :---: | :---: | :---: |
| Definição de Protocolos | R | - | A | I |
| Aprovação de Compras | I | R | A | C |
| Monitorização de Logs | I | I | R | C |
| Validação de Acessos | C | C | A | R |

*(R: Responsável, A: Aprovador, C: Consultado, I: Informado)*

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência na Alocação de Leitos:**
    *   *Risco:* Dois utilizadores alocarem o mesmo leito simultaneamente.
    *   *Mitigação:* Uso de transações `SERIALIZABLE` no PostgreSQL e *locking* otimista na aplicação.
2.  **Performance em Consultas de Auditoria:**
    *   *Risco:* A tabela de `audit_trail` crescer exponencialmente.
    *   *Mitigação:* Particionamento de tabelas por data (mensal/anual) no PostgreSQL.
3.  **Falha na Entrega de Eventos Críticos:**
    *   *Risco:* Perda de eventos (ex: pedido de urgência não chegar à farmácia).
    *   *Mitigação:* Implementação do padrão **Transactional Outbox** para garantir que o evento só é enviado se a transação de banco for concluída.
4.  **Acesso Indevido (Break-the-Glass):**
    *   *Risco:* Abuso da funcionalidade de emergência.
    *   *Mitigação:* Logs imutáveis e notificação imediata à Auditoria Interna via sistema de alertas (Prometheus/Grafana).

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O código segue a tipagem estrita (TypeScript).
*   [ ] Toda ação de escrita altera a tabela de `Audit Trail`.
*   [ ] O módulo possui testes unitários e de integração cobrindo as Máquinas de Estado.
*   [ ] O log gerado é estruturado (JSON) e contém `correlation_id`.
*   [ ] A segregação de funções (SoD) foi validada na camada de serviço.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade, conformidade e segurança exigidas pelo contexto hospitalar.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot / NestJS)
**Objetivo:** Validar a lógica de negócio isolada (regras de transição de estados, cálculos de stock e permissões).

*   **Comandos/Ações:**
    *   `mvn test` (Java) ou `npm run test` (Node.js).
    *   Testar a **Máquina de Estados**: Validar se um episódio de urgência transita corretamente de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO` e se a transição para `ALTA_MEDICA` é bloqueada sem prescrição.
    *   Testar **Regras de RBAC**: Validar se um perfil `Médico` consegue aceder ao prontuário, mas é bloqueado ao tentar aceder ao módulo de `Contabilidade`.
*   **Critérios de Conclusão:**
    *   Cobertura de código (Code Coverage) mínima de 85%.
    *   Zero falhas em testes de lógica de negócio crítica (ex.: cálculo de dosagem, validação de alçadas).

---

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos (ex.: Prescrição Médica -> Farmácia -> Stock) e a persistência de dados.

*   **Comandos/Ações:**
    *   `docker-compose up -d` (Subir ambiente com PostgreSQL e RabbitMQ).
    *   **Fluxo de Consumo:** Simular a criação de uma `Prescrição Médica` e verificar se o evento `MedicacaoPrescrita` dispara a reserva de stock na `Farmácia` via mensageria.
    *   **Trilha de Auditoria:** Realizar uma alteração de dados de paciente e consultar a tabela `logs_auditoria` para verificar se o `utilizador_id`, `timestamp` e `dados_anteriores/novos` foram gravados corretamente.
*   **Critérios de Conclusão:**
    *   Sucesso na comunicação assíncrona (RabbitMQ/Kafka) sem perda de mensagens.
    *   Consistência ACID garantida pelo PostgreSQL em transações de alocação de leitos (evitar *race conditions*).

---

### 3. Plano de Testes de Aceitação (Scrum Master / Usuário)
**Objetivo:** Validar se o sistema cumpre os critérios de negócio definidos nas especificações funcionais.

*   **Cenários de Aceitação:**
    *   **Break-the-Glass:** O utilizador com perfil `Médico` tenta aceder a um prontuário restrito. O sistema deve permitir o acesso, mas forçar a inserção de uma justificativa e disparar alerta para a `Auditoria Interna`.
    *   **Fluxo de Alta:** Validar se o botão "Alta Administrativa" permanece desabilitado enquanto o estado do episódio não for `ALTA_MEDICA_DADA`.
    *   **Segregação de Funções (SoD):** Tentar realizar uma compra de alto valor com um utilizador que não possua a permissão de `Diretor Administrativo` ou `Diretor Geral`.
*   **Critérios de Conclusão:**
    *   Validação positiva do Scrum Master em todos os fluxos de jornada do paciente.
    *   Conformidade total com a **Matriz de Permissões** definida no documento de especificação.

---

### 4. Reporte de Bugs e Falhas
Qualquer falha detetada será reportada com o seguinte padrão:

1.  **ID do Bug:** [HIS-XXX]
2.  **Severidade:** (Crítica/Alta/Média/Baixa)
3.  **Descrição:** O que ocorreu vs. O que era esperado.
4.  **Passos para Reprodução:** Lista numerada de ações.
5.  **Evidência:** Log JSON ou *screenshot* da interface.
6.  **Status:** (Aberto/Em Correção/Pronto para Re-teste).

---

### 5. Checklist de Qualidade antes de Produção
*   [ ] Auditoria imutável ativa e a gravar todos os acessos.
*   [ ] Testes de carga (Prometheus) indicando latência aceitável em consultas de prontuário.
*   [ ] Validação de que nenhum perfil administrativo consegue prescrever medicação.
*   [ ] Testes de restauração de backup (Disaster Recovery) realizados com sucesso.

---
