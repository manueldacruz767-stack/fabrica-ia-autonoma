# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.5-flash-lite_

# Backlog da Versão 0.1 — Sistema de Gestão Hospitalar Pública (HIS)

Este documento define o backlog estruturado para a **Versão 0.1** do Sistema de Gestão Hospitalar Pública (HIS), decomposto em Sprints, histórias atómicas, prioridades e critérios de aceitação verificáveis, com base na arquitetura modular monólita e nas regras de negócio assistenciais e administrativas descritas nos documentos de contexto.

---

## Estrutura de Sprints (Versão 0.1)

* **Sprint 1:** Infraestrutura Base, Autenticação, RBAC e Trilha de Auditoria (Audit Trail).
* **Sprint 2:** Módulo de Urgência e Emergência (Admissão, Triagem de Manchester e Atendimento).
* **Sprint 3:** Módulo de Internamento e Gestão de Leitos (Alocação, Prescrição e Fluxo de Higienização).
* **Sprint 4:** Módulo de Logística, Farmácia e Requisições Internas (Stock e Validação Técnica).

---

## Sprint 1: Infraestrutura Base, Autenticação, RBAC e Trilha de Auditoria

### US1.01 — Configuração do Base de Dados e Trilha de Auditoria Imutável
* **Prioridade:** Alta (Bloqueante)
* **História de Utilizador:** Como sistema, preciso de registar automaticamente todas as operações críticas numa tabela de auditoria imutável para garantir a rastreabilidade exigida pelos padrões de governança hospitalar.
* **Critérios de Aceitação:**
  * [ ] A tabela `logs_auditoria` deve registar obrigatoriamente: `utilizador_id`, `perfil_ativo`, `unidade_hospitalar`, `acao`, `dados_anteriores`, `dados_novos`, `timestamp` e `ip_origem`.
  * [ ] Nenhuma operação de escrita (INSERT, UPDATE, DELETE) nos domínios clínicos ou financeiros pode ocorrer sem o disparo do interceptador de auditoria.
  * [ ] O particionamento por data na tabela de logs deve estar ativo no PostgreSQL.

### US1.02 — Controlo de Acesso Baseado em Papéis (RBAC) e JWT
* **Prioridade:** Alta (Bloqueante)
* **História de Utilizador:** Como administrador de segurança, quero que o sistema valide tokens JWT contendo o perfil ativo do utilizador para impedir acessos indevidos a módulos restritos.
* **Critérios de Aceitação:**
  * [ ] O backend deve validar o token e extrair as permissões associadas ao perfil (ex.: `MEDICO`, `ENFERMEIRO_CHEFE`, `DIRETOR_ADMINISTRATIVO`).
  * [ ] Tentativas de acesso a endpoints não autorizados devem retornar erro HTTP 403 (Forbidden) e registar um evento de segurança na auditoria.
  * [ ] As permissões estáticas de perfis corporativos devem ser carregadas em cache (Redis) para otimizar a latência das requisições.

### US1.03 — Mecanismo de Emergência "Break-the-Glass"
* **Prioridade:** Média
* **História de Utilizador:** Como médico de urgência, quero aceder temporariamente a um prontuário restrito em situação de risco de vida iminente mediante justificação obrigatória.
* **Critérios de Aceitação:**
  * [ ] O sistema deve disponibilizar um botão de exceção que exige o preenchimento de campo de texto justificativo obrigatório.
  * [ ] O acesso excecional deve expirar automaticamente após 60 minutos.
  * [ ] A ativação do "Break-the-Glass" deve disparar um alerta assíncrono para a Auditoria Interna e Comissão de Ética.

---

## Sprint 2: Módulo de Urgência e Emergência

### US2.01 — Abertura de Episódio de Urgência (Ficha Provisória)
* **Prioridade:** Alta
* **História de Utilizador:** Como rececionista, quero abrir uma ficha de atendimento de urgência, incluindo opção para "Paciente Desconhecido", para agilizar o acolhimento de vítimas inconscientes.
* **Critérios de Aceitação:**
  * [ ] O sistema deve permitir gerar um número de episódio único e criar um registo com flag `paciente_provisorio = true` quando o utente estiver indocumentado.
  * [ ] O estado inicial do episódio deve ser configurado obrigatoriamente como `ADMITIDO`.
  * [ ] Deve existir funcionalidade futura prevista para fusão de prontuários provisórios com cadastros definitivos.

### US2.02 — Triagem de Risco (Classificação de Manchester)
* **Prioridade:** Alta
* **História de Utilizador:** Como enfermeiro, quero registar os sinais vitais e classificar o risco do paciente na urgência para determinar a prioridade na fila de atendimento médico.
* **Critérios de Aceitação:**
  * [ ] O formulário de triagem deve obrigar o registo de queixa principal e sinais vitais (frequência cardíaca, pressão arterial, saturação, temperatura).
  * [ ] O sistema deve aplicar a codificação de cores padrão (Vermelho, Laranja, Amarelo, Verde, Azul).
  * [ ] A transição de estado do episódio deve avançar de `AGUARDANDO_TRIAGEM` para `AGUARDANDO_MEDICO`, ordenando a fila por prioridade clínica e hora de chegada.

### US2.03 — Atendimento Médico de Urgência e Prescrição
* **Prioridade:** Alta
* **História de Utilizador:** Como médico, quero registar a anamnese, hipóteses diagnósticas e emitir prescrições no prontuário do paciente em atendimento.
* **Critérios de Aceitação:**
  * [ ] O médico deve conseguir transacionar o estado do episódio para `EM_ATENDIMENTO` e posteriormente para `AGUARDANDO_EXAMES_OU_MEDICACAO`.
  * [ ] Nenhuma prescrição de medicamento pode ser finalizada sem a assinatura digital/eletrónica do médico autenticado.
  * [ ] A prescrição deve gerar eventos assíncronos (via mensageria) para a Farmácia e para a Enfermagem (aprazamento).

---

## Sprint 3: Módulo de Internamento e Gestão de Leitos

### US3.01 — Alocação de Leito e Controlo de Estados
* **Prioridade:** Alta
* **História de Utilizador:** Como enfermeiro-chefe, quero alocar um leito disponível a um paciente com guia de internamento, garantindo que o leito esteja limpo e adequado ao género/isolamento.
* **Critérios de Aceitação:**
  * [ ] O sistema deve bloquear a alocação de leitos que possuam o estado `AGUARDANDO_HIGIENIZACAO` ou `OCUPADO`.
  * [ ] A alocação bem-sucedida deve transacionar o estado do leito para `OCUPADO` e atualizar o episódio do paciente para `INTERNADO_ATIVO`.
  * [ ] A gestão de leitos deve refletir em tempo real no dashboard operacional da enfermagem.

### US3.02 — Ciclo Diário de Prescrição e Checagem de Enfermagem
* **Prioridade:** Alta
* **História de Utilizador:** Como enfermeiro, quero visualizar a prescrição médica ativa e registar a administração de medicamentos (checagem) para assegurar o seguimento terapêutico.
* **Critérios de Aceitação:**
  * [ ] As prescrições médicas de internamento devem ter validade lógica padrão de 24 horas, exigindo renovação pelo médico responsável.
  * [ ] O enfermeiro deve registar a hora exata da administração de cada fármaco na folha de controlo.
  * [ ] O sistema deve bloquear a administração de medicamentos caso não exista prescrição médica ativa correspondente (SoD / Regra de Segurança).

### US3.03 — Processo de Alta Hospitalar e Higienização de Leito
* **Prioridade:** Alta
* **História de Utilizador:** Como médico, quero emitir a alta clínica para encerrar o internamento e notificar automaticamente os serviços gerais para higienização do leito.
* **Critérios de Aceitação:**
  * [ ] O registo de `ALTA_MEDICA` deve bloquear novas prescrições no prontuário e gerar o sumário de alta.
  * [ ] Após a conclusão da alta administrativa, o sistema deve alterar automaticamente o estado do leito para `AGUARDANDO_HIGIENIZACAO`.
  * [ ] A equipa de limpeza deve receber um alerta no sistema e poder registar a conclusão da higienização, retornando o leito ao estado `LIVRE`.

---

## Sprint 4: Módulo de Logística, Farmácia e Requisições Internas

### US4.01 — Requisição Interna de Medicamentos e Consumíveis
* **Prioridade:** Média
* **História de Utilizador:** Como enfermeiro-chefe, quero criar uma requisição interna de reposição de stock para o meu setor para garantir o abastecimento de insumos básicos.
* **Critérios de Aceitação:**
  * [ ] O pedido deve ser submetido especificando os itens e quantidades necessárias para o setor solicitante.
  * [ ] O sistema deve verificar a disponibilidade imediata no stock central da Farmácia/Armazém.
  * [ ] Caso haja stock, o sistema deve dar baixa automática no armazém central e gerar uma guia de transferência pendente de confirmação de receção pelo setor.

### US4.02 — Validação Técnica de Pedidos em Rutura
* **Prioridade:** Média
* **História de Utilizador:** Como diretor clínico, quero validar tecnicamente requisições de materiais ou medicamentos em rutura de stock para autorizar o encaminhamento para compra.
* **Critérios de Aceitação:**
  * [ ] Pedidos com stock insuficiente no armazém devem ser encaminhados automaticamente para a fila de aprovação técnica da Direção Clínica ou de Enfermagem.
  * [ ] O parecer técnico aprovado deve transacionar o documento para a alçada da Direção Administrativa e Financeira (Workflow de Compras).
  * [ ] Todas as aprovações devem registar o utilizador, data, hora e parecer na trilha de auditoria.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade de dados híbridos:

*   **Backend:** Java 21 + Spring Boot (Arquitetura Modular Monolith).
*   **Banco de Dados Relacional:** **Supabase (PostgreSQL)** – Gestão de prontuários, transações financeiras e escalas (ACID).
*   **Banco de Dados NoSQL/Logs:** **MongoDB Atlas** – Logs de auditoria, telemetria clínica e documentos clínicos dinâmicos (JSONB/BSON).
*   **Cache/Mensageria:** Redis (Sessões/Rate Limiting) + RabbitMQ (Eventos de domínio).
*   **Frontend:** Angular (TypeScript) – Padronização corporativa e formulários complexos.
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração e escalabilidade.

---

### 2. Arquitetura em Camadas (Modular Monolith)
A aplicação será dividida em módulos independentes dentro do mesmo *deployable*, comunicando-se via eventos para garantir o desacoplamento.

#### A. Camada de Apresentação (Frontend)
*   **UI/UX:** Componentes reutilizáveis (Angular Material) para triagem, prontuário e dashboards.
*   **Segurança:** Autenticação via JWT com RBAC (Role-Based Access Control) integrado ao Spring Security.

#### B. Camada de Aplicação (Backend - Módulos)
*   **Bounded Contexts:**
    *   `Urgencia/Ambulatorio`: Gestão de episódios e triagem.
    *   `Internamento/Bloco`: Gestão de leitos e escalas cirúrgicas.
    *   `MDT`: Integração com laboratório e farmácia.
    *   `Gestao/ERP`: RH, Financeiro e Logística.
    *   `Auditoria`: Serviço transversal de registo imutável.

#### C. Camada de Domínio e Regras
*   **Máquinas de Estado:** Implementadas via Spring State Machine para garantir que um paciente não salte etapas (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
*   **Transactional Outbox:** Garante que eventos (ex: `AltaMedicaRegistada`) sejam persistidos no PostgreSQL e enviados ao RabbitMQ atomicamente.

#### D. Camada de Dados (Híbrida)
*   **PostgreSQL (Supabase):** Tabelas relacionais para entidades críticas (Pacientes, Médicos, Leitos, Prescrições).
*   **MongoDB Atlas:** Armazenamento de logs de auditoria detalhados e prontuários dinâmicos que não exigem esquema rígido.

---

### 3. Limites e Integrações (Segregação de Funções)

Para cumprir a regra de **Segregação de Funções (SoD)**:

1.  **Isolamento de Contexto:** O módulo de `Compras` não possui acesso direto às tabelas de `Prontuário Clínico`. A comunicação ocorre apenas via APIs internas ou eventos.
2.  **Trilha de Auditoria:** Qualquer alteração em dados sensíveis (financeiros ou clínicos) dispara um evento para o serviço de `Auditoria`, que escreve no MongoDB com `correlation_id`, `user_id` e `timestamp`.
3.  **Break-the-Glass:** Endpoint de emergência que, ao ser acionado, eleva o nível de permissão do utilizador temporariamente, disparando um alerta imediato para a `Auditoria Interna`.

---

### 4. Observabilidade e Manutenção
*   **Logs:** Estruturados em JSON, centralizados para análise rápida.
*   **Monitoramento:** Prometheus para métricas de latência e Grafana para visualização de KPIs (tempo de espera, taxa de ocupação de leitos).
*   **Healthchecks:** Endpoints `/actuator/health` do Spring Boot monitorados pelo K8s para reinicialização automática de instâncias degradadas.

Esta arquitetura garante que o sistema seja **previsível** (crucial para a clínica), **auditorável** (crucial para o público) e **escalável** (crucial para o crescimento hospitalar).

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A organização do código seguirá o padrão de domínios para garantir o desacoplamento:

```text
/src
  /modules
    /urgencia          # Fluxo de triagem e atendimento agudo
    /internamento      # Gestão de camas, bloco e UCI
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

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer a base transacional e o controlo de acesso.
*   **Entregáveis:**
    *   Configuração do PostgreSQL com *Row Level Security* (RLS) para isolamento por unidade.
    *   Implementação do Middleware de **RBAC/ABAC** (Baseado nos perfis definidos na especificação).
    *   Sistema de **Audit Trail** (Intercetores que registam toda a mutação de dados).
*   **Risco:** Falha na granularidade das permissões. *Mitigação:* Testes unitários de autorização para cada endpoint.

#### Fase 2: Ciclo Assistencial (Sprint 3-6)
*   **Objetivo:** Implementar a jornada do paciente (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquina de Estados para Episódios (Urgência) e Leitos (Internamento).
    *   Integração com Redis para painéis de triagem em tempo real.
    *   Módulo de Prescrição Médica com validação de regras de negócio.
*   **Risco:** Conflito de alocação de leitos. *Mitigação:* Uso de transações ACID no PostgreSQL com bloqueio pessimista (`SELECT FOR UPDATE`).

#### Fase 3: Ciclo de Apoio e Logística (Sprint 7-9)
*   **Objetivo:** Gestão de recursos e consumos internos.
*   **Entregáveis:**
    *   Workflow de requisição de materiais (Enfermaria -> Farmácia/Armazém).
    *   Módulo de compras com alçadas de aprovação (Workflow Financeiro).
    *   Integração assíncrona (RabbitMQ) para alertas de rutura de stock.
*   **Risco:** Quebra de stock por falta de rastreabilidade. *Mitigação:* Implementar *Transactional Outbox* para garantir que a baixa de stock e o registo de auditoria ocorram atomicamente.

#### Fase 4: Governação e Observabilidade (Sprint 10+)
*   **Objetivo:** Auditoria, BI e estabilidade.
*   **Entregáveis:**
    *   Dashboards (Superset) conectados à réplica de leitura.
    *   Logs estruturados (JSON) e monitorização (Prometheus/Grafana).
    *   Funcionalidade "Break-the-Glass" com alerta imediato à Auditoria.

---

### 3. Responsabilidades por Módulo

| Módulo | Responsabilidade Principal | Regra Crítica |
| :--- | :--- | :--- |
| **Segurança** | Gestão de Identidade e Auditoria | Imutabilidade dos logs de auditoria. |
| **Assistencial** | Prontuário e Prescrição | Bloqueio de alta sem registo médico. |
| **Logística** | Gestão de Stocks e Compras | Segregação de funções (SoD). |
| **Governação** | BI e Auditoria | Anonimização de dados para relatórios. |

---

### 4. Riscos Técnicos e Mitigação

1.  **Integridade de Dados em Alta Concorrência:**
    *   *Risco:* Concorrência na alocação de leitos ou dispensação de fármacos.
    *   *Mitigação:* Utilização rigorosa de transações ACID e *Optimistic Locking* nas tabelas de inventário.
2.  **Performance em Relatórios:**
    *   *Risco:* Consultas de BI degradarem a performance do sistema clínico.
    *   *Mitigação:* Implementação de *Read Replicas* no PostgreSQL e uso de *Data Marts* para relatórios pesados.
3.  **Falha na Comunicação Assíncrona:**
    *   *Risco:* Perda de eventos (ex: pedido de higienização de leito não chega à limpeza).
    *   *Mitigação:* Implementação do padrão *Transactional Outbox* para garantir que o evento só é enviado se a transação local for confirmada.
4.  **Segurança de Acesso:**
    *   *Risco:* Acesso indevido a dados sensíveis de pacientes.
    *   *Mitigação:* Auditoria *per-request* e bloqueio de acesso a dados clínicos por perfis administrativos (exceto quando em auditoria).

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O log de auditoria regista o `ID_Utilizador` e `IP` em todas as operações de escrita?
*   [ ] O fluxo de aprovação financeira respeita a hierarquia de alçadas?
*   [ ] Existe um teste de stress para a alocação de leitos simultânea?
*   [ ] A funcionalidade "Break-the-Glass" dispara o alerta para a Auditoria Interna?
*   [ ] Os logs estão centralizados e em formato JSON?

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional e conformidade com os fluxos definidos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot/Node.js)
**Objetivo:** Validar a lógica de negócio isolada (regras de transição de estados e cálculos).

*   **Comandos/Ações:**
    *   `mvn test` (Java) ou `npm test` (Node.js) focando em `Service` e `Domain Entities`.
    *   Testar a transição de estados da `MaquinaDeEstadoPaciente` (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
    *   Validar regras de alçada financeira (ex: `verificarAlcadaAprovacao(valor, perfil)`).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em classes de domínio.
    *   Nenhum teste de lógica de negócio falhando.
    *   Validação de exceções para transições de estado inválidas (ex: tentar dar alta sem registo de desfecho).

---

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos e persistência (PostgreSQL, RabbitMQ, Redis).

*   **Comandos/Ações:**
    *   **Fluxo de Stock:** Simular `RequisiçãoInterna` -> `VerificaçãoStock` -> `BaixaNoArmazem`.
    *   **Fluxo de Auditoria:** Executar uma operação de escrita e verificar se o `AuditTrail` registou o `utilizador_id`, `acao` e `timestamp` na tabela de auditoria.
    *   **Mensageria:** Disparar evento `AltaMedicaRegistada` e verificar se a fila de `HigienizacaoLeito` recebeu a mensagem.
*   **Critérios de Conclusão:**
    *   Persistência de dados confirmada em ambiente de teste (rollback automático após teste).
    *   Sucesso na comunicação assíncrona (RabbitMQ/Kafka) com confirmação de entrega.
    *   Verificação de integridade referencial (ACID) em transações complexas.

---

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os critérios de negócio do HIS.

*   **Comandos/Ações:**
    *   **Cenário "Break-the-Glass":** Simular acesso a prontuário restrito por um médico em emergência e verificar se o sistema bloqueia o acesso sem justificação obrigatória.
    *   **Segregação de Funções (SoD):** Tentar aprovar uma compra com o mesmo utilizador que a solicitou (deve ser bloqueado pelo sistema).
    *   **Fluxo de Triagem:** Validar se a classificação de Manchester altera a prioridade na fila de espera médica.
*   **Critérios de Conclusão:**
    *   O sistema impede ações não autorizadas conforme a matriz RBAC.
    *   O fluxo de trabalho (Workflow) segue rigorosamente a hierarquia de aprovações (Nível 1 a 4).
    *   Interface de utilizador (Angular/React) apresenta os estados de leitos e prioridades conforme o design visual definido.

---

### 4. Reporte de Bugs e Qualidade
Para qualquer falha detetada, o reporte deve conter obrigatoriamente:
1.  **ID do Caso de Teste:** Referência ao módulo (ex: `URG-001`).
2.  **Passos de Reprodução:** Sequência exata de ações.
3.  **Resultado Esperado vs. Obtido:** Comparação com a especificação funcional.
4.  **Nível de Severidade:** (Crítico - Bloqueia atendimento; Alto - Erro funcional; Médio - UI/UX; Baixo - Estético).

**Nota:** Nenhuma funcionalidade será enviada para produção sem a evidência de que os testes de integração e aceitação foram concluídos com sucesso e aprovados pelo Scrum Master.

---
