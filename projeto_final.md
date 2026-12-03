# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o Backlog da **Versão 0.1 (MVP - Mínimo Produto Viável)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a base de autenticação, o fluxo clínico de urgência e a gestão de leitos, pilares críticos para a operação hospitalar.

---

### Sprint 1: Fundação, Acesso e Admissão (Duração: 2 semanas)
*Objetivo: Permitir que o sistema reconheça utilizadores e inicie o atendimento de pacientes.*

1. **US01 - Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Descrição:** Como Diretor de TI, quero um sistema de login com perfis (Médico, Enfermeiro, Rececionista) para garantir que apenas utilizadores autorizados acedam aos dados.
   - **Critérios de Aceitação:**
     - Login validado via JWT/Redis.
     - O sistema bloqueia acesso a módulos conforme o perfil (ex: Rececionista não acede a prontuário clínico).
     - Registo de log de acesso (quem, quando, IP).

2. **US02 - Admissão de Paciente na Urgência**
   - **Prioridade:** Alta
   - **Descrição:** Como Rececionista, quero admitir um paciente (identificado ou desconhecido) para abrir um episódio de urgência.
   - **Critérios de Aceitação:**
     - Criação de ficha de paciente com campos obrigatórios (Nome, Data Nascimento, ID).
     - Suporte a "Paciente Desconhecido" com geração de ID provisório.
     - Estado inicial do episódio: `ADMITIDO`.

---

### Sprint 2: Fluxo Clínico de Urgência (Duração: 2 semanas)
*Objetivo: Implementar o ciclo de vida do paciente na urgência, desde a triagem até ao desfecho.*

3. **US03 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Descrição:** Como Enfermeiro, quero registar sinais vitais e classificar o risco do paciente para definir a prioridade de atendimento.
   - **Critérios de Aceitação:**
     - Registo de sinais vitais (PA, FC, Temp, SatO2).
     - Seleção de cor de prioridade (Manchester).
     - Mudança de estado do episódio para `AGUARDANDO_MEDICO`.

4. **US04 - Prontuário Médico e Prescrição**
   - **Prioridade:** Alta
   - **Descrição:** Como Médico, quero registar a evolução clínica e prescrever medicação para o paciente.
   - **Critérios de Aceitação:**
     - Campo de texto para anamnese/evolução.
     - Interface de prescrição com validação de campos (fármaco, dose, via).
     - Registo de assinatura digital do médico no documento.

---

### Sprint 3: Gestão de Leitos e Logística (Duração: 2 semanas)
*Objetivo: Gerir a ocupação hospitalar e garantir a higienização dos recursos.*

5. **US05 - Gestão de Leitos e Internamento**
   - **Prioridade:** Média
   - **Descrição:** Como Enfermeiro-Chefe, quero alocar um paciente a um leito específico para controlar a ocupação.
   - **Critérios de Aceitação:**
     - Visualização de mapa de leitos (Livre, Ocupado, Higienização).
     - Bloqueio de alocação se o leito estiver em `AGUARDANDO_HIGIENIZACAO`.
     - Mudança automática de estado do leito ao dar alta.

6. **US06 - Alta Hospitalar e Higienização**
   - **Prioridade:** Média
   - **Descrição:** Como Médico, quero dar alta clínica para que o setor de limpeza seja notificado.
   - **Critérios de Aceitação:**
     - Geração de sumário de alta.
     - Disparo de evento `AltaMedicaRegistada` para o módulo de Serviços Gerais.
     - Mudança de estado do leito para `AGUARDANDO_HIGIENIZACAO`.

---

### Resumo do Backlog (Roadmap V0.1)

| Sprint | História | Prioridade | Entrega Principal |
| :--- | :--- | :--- | :--- |
| **S1** | US01, US02 | Alta | Autenticação e Admissão |
| **S2** | US03, US04 | Alta | Triagem e Prontuário |
| **S3** | US05, US06 | Média | Gestão de Leitos e Alta |

**Notas de Implementação:**
- **Critério de Aceitação Transversal:** Todas as ações de escrita (prescrições, altas, triagens) devem gerar uma entrada na tabela de **Audit Trail** (implicando `utilizador_id`, `timestamp` e `dados_anteriores/novos`).
- **Comunicação:** O uso de eventos (RabbitMQ/Outbox) é obrigatório para a transição entre estados de leito e notificações de limpeza.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do Frontend moderno, garantindo escalabilidade e facilidade de manutenção.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) com Angular Material (componentização robusta para formulários clínicos).
*   **Banco de Dados Relacional:** **Supabase (PostgreSQL)**. Utilização de *Row Level Security* (RLS) para garantir que cada unidade hospitalar ou perfil só aceda aos dados pertinentes.
*   **Banco NoSQL/Logs:** **MongoDB Atlas**. Armazenamento de logs de auditoria imutáveis, documentos clínicos dinâmicos (JSONB/BSON) e telemetria de dispositivos médicos.
*   **Cache e Mensageria:** Redis (sessões e rate limiting) + RabbitMQ (eventos de domínio e integração assíncrona).
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração e alta disponibilidade.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é desenhada para permitir que, no futuro, módulos críticos (como Urgência) sejam extraídos para microsserviços sem alterar o core do sistema.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Interface otimizada para tablets e desktops.
*   **State Management:** NgRx para gestão de estados complexos (ex: triagem em tempo real).
*   **Comunicação:** API Gateway (Nginx) para roteamento e autenticação (JWT).

#### B. Camada de Aplicação (Backend Core)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, Logística, RH, Financeiro).
*   **Domain Events:** Comunicação interna via `ApplicationEventPublisher` do Spring para desacoplamento (ex: `AltaMedicaRegistada` dispara `HigienizacaoLeito`).
*   **Segurança:** Spring Security com RBAC (Role-Based Access Control) e ABAC (Attribute-Based Access Control) para políticas de "Break-the-Glass".

#### C. Camada de Persistência (Dados)
*   **PostgreSQL (Supabase):** Dados transacionais (pacientes, prescrições, escalas, financeiro). Uso de *schemas* para segregação lógica por departamento.
*   **MongoDB:** Logs de auditoria (Immutable Audit Trail) e dados não estruturados de exames laboratoriais.

---

### 3. Limites e Regras de Integração

Para garantir a integridade do sistema, definimos os seguintes limites:

1.  **Isolamento de Domínio:** Nenhum módulo acede diretamente ao banco de dados de outro. A comunicação é feita via **Eventos de Domínio** ou **APIs internas** protegidas.
2.  **Segregação de Funções (SoD):** A camada de serviço valida a permissão do utilizador antes de qualquer transação. Exemplo: O módulo de `Compras` não tem permissão de escrita no módulo de `Prontuário Médico`.
3.  **Trilha de Auditoria (Audit Trail):** Implementada via *Aspect-Oriented Programming* (AOP) no Spring, interceptando todas as chamadas de escrita e persistindo os metadados (quem, quando, o quê, IP) no MongoDB.
4.  **Consistência:** Uso de transações distribuídas (Saga Pattern) apenas quando necessário para garantir que uma baixa de estoque na farmácia ocorra simultaneamente à administração do medicamento.

---

### 4. Diagrama de Fluxo de Dados (Resumo)

1.  **Entrada:** Utilizador (Médico/Enfermeiro) autentica via Gateway.
2.  **Processamento:** O módulo de `Urgência` processa a triagem e publica o evento `PacienteTriado`.
3.  **Reação:** O módulo de `Internamento` consome o evento e atualiza o estado do leito no PostgreSQL.
4.  **Auditoria:** O interceptor de auditoria envia os detalhes da transação para o MongoDB Atlas de forma assíncrona.
5.  **Observabilidade:** Métricas de performance são enviadas para o Prometheus/Grafana para monitorização preventiva.

Esta arquitetura garante que o sistema seja **previsível, auditável e altamente disponível**, requisitos fundamentais para a gestão de um hospital público.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura reflete os domínios de negócio para garantir desacoplamento:

```text
/src
  /modules
    /urgencia        # Fluxo de Triagem e Atendimento
    /internamento    # Gestão de Leitos e Bloco
    /mdt             # Laboratório, Imagiologia e Farmácia
    /administrativo  # RH, Compras, Financeiro
    /governanca      # Auditoria, Pareceres, Ética
  /shared
    /infrastructure  # RabbitMQ, PostgreSQL, Redis
    /security        # RBAC/ABAC, JWT, Audit Trail
    /utils           # Máquinas de Estado, Validações
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Configurar o core de autenticação, auditoria e infraestrutura.
*   **Entregáveis:**
    *   Setup do PostgreSQL com particionamento (tabelas de auditoria).
    *   Middleware de **Audit Trail** (interceptador que captura `user_id`, `action`, `old_value`, `new_value`).
    *   Configuração do RBAC (Role-Based Access Control) baseado na matriz de permissões.
*   **Risco:** Falha na captura de logs em transações críticas. *Mitigação:* Uso de *Transactional Outbox Pattern*.

#### Fase 2: Ciclo Assistencial (Sprint 3-6)
*   **Objetivo:** Implementar a jornada do paciente (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquinas de Estado para episódios (`ADMITIDO` -> `TRIAGEM` -> `ATENDIMENTO`).
    *   Gestão de Leitos (bloqueio de alocação em leitos "sujos").
    *   Integração com Redis para painéis de triagem em tempo real.
*   **Risco:** Concorrência na alocação de leitos. *Mitigação:* Bloqueios otimistas (`versioning`) no PostgreSQL.

#### Fase 3: Ciclo Administrativo e Logístico (Sprint 7-10)
*   **Objetivo:** Implementar fluxos de aprovação e compras.
*   **Entregáveis:**
    *   Workflow de aprovação por alçada (Direção Financeira vs. Conselho).
    *   Segregação de Funções (SoD): Validação de que o requisitante não é o aprovador.
    *   Módulo de Farmácia (baixa automática via prescrição médica).
*   **Risco:** Rutura de stock por falha de comunicação entre módulos. *Mitigação:* Eventos de domínio (`MedicamentoPrescrito` dispara `VerificarStock`).

#### Fase 4: Governação e BI (Sprint 11-12)
*   **Objetivo:** Auditoria, relatórios e conformidade.
*   **Entregáveis:**
    *   Dashboard de KPIs (Superset).
    *   Relatórios de conformidade para Auditoria Interna.
    *   Funcionalidade "Break-the-Glass" (acesso de emergência com alerta).

---

### 3. Responsabilidades por Perfil (Implementação)

| Perfil | Responsabilidade Técnica |
| :--- | :--- |
| **Backend (Node.js/TS)** | Implementação das Máquinas de Estado e lógica de negócio (Services). |
| **Frontend (Angular)** | Formulários reativos complexos e validação de permissões de UI. |
| **DevOps** | Configuração de CI/CD, monitorização (Prometheus) e backups WAL. |
| **Arquiteto** | Garantir a integridade do padrão *Modular Monolith* e regras de SoD. |

---

### 4. Riscos Técnicos e Mitigação

1.  **Inconsistência de Dados:**
    *   *Risco:* Falha na sincronização entre o módulo de Farmácia e o de Enfermagem.
    *   *Mitigação:* Uso de transações distribuídas ou padrão *Outbox* com RabbitMQ para garantir que a baixa de stock ocorra apenas se a prescrição for validada.
2.  **Performance em Consultas de Auditoria:**
    *   *Risco:* Tabelas de log gigantescas degradando a performance.
    *   *Mitigação:* Particionamento de tabelas por data (mensal/anual) no PostgreSQL.
3.  **Acesso Indevido (Segurança):**
    *   *Risco:* Quebra de RBAC em módulos críticos.
    *   *Mitigação:* Testes unitários obrigatórios para cada *endpoint* validando o contexto de permissão do utilizador.
4.  **Indisponibilidade:**
    *   *Risco:* Falha no Redis afetando o painel de senhas.
    *   *Mitigação:* Configuração de Redis em modo *Sentinel* (Alta Disponibilidade).

---

### 5. Verificação de Conformidade
*   **Critério de Aceite 1:** Nenhuma ação de "Compra" pode ser concluída sem um parecer de "Auditoria" ou "Jurídico" quando o valor excede a alçada.
*   **Critério de Aceite 2:** O sistema deve impedir a administração de fármacos sem uma prescrição médica ativa e assinada digitalmente.
*   **Critério de Aceite 3:** Todos os logs de auditoria devem ser imutáveis e exportáveis para o módulo de Governação.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade RBAC e fluxos críticos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot/Node.js)
**Objetivo:** Validar a lógica de negócio isolada (regras de transição de estado e cálculos).

*   **Comandos/Cenários:**
    *   `test_state_machine_transition`: Validar se o estado `INTERNADO` não permite transição direta para `ALTA_ADMINISTRATIVA` sem passar por `ALTA_MEDICA`.
    *   `test_rbac_permission_denied`: Verificar se um perfil `ENFERMEIRO` recebe erro 403 ao tentar aceder a endpoints de `FINANCAS`.
    *   `test_medication_dosage_logic`: Validar cálculos de dosagem contra limites máximos definidos no CID-10/Protocolos.
*   **Critérios de Conclusão:** 100% de cobertura nos serviços de domínio; falha imediata em caso de violação de regras de negócio.

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos e a persistência de dados (PostgreSQL/RabbitMQ).

*   **Comandos/Cenários:**
    *   `test_outbox_pattern_event`: Simular `AltaMedicaRegistada` e verificar se o evento é persistido na tabela `outbox` e consumido pelo módulo de `HigienizacaoLeito`.
    *   `test_database_transaction_integrity`: Simular falha de rede durante a baixa de stock na `Farmacia` e verificar se a `PrescricaoMedica` não é confirmada (Rollback ACID).
    *   `test_audit_trail_logging`: Executar uma alteração de dados e verificar a criação automática do registo na tabela `logs_auditoria` com `correlation_id`.
*   **Critérios de Conclusão:** Sucesso na propagação de eventos assíncronos; integridade garantida em cenários de falha parcial.

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os critérios de negócio definidos nas especificações.

*   **Cenários de Aceitação (UAT):**
    *   **Fluxo de Emergência (Break-the-Glass):** O sistema deve permitir acesso a prontuário restrito mediante input de justificativa, disparando alerta para a `Auditoria Interna`.
    *   **Segregação de Funções (SoD):** O utilizador que solicita a compra não deve ter permissão para aprovar o pagamento no mesmo fluxo (validar via interface).
    *   **Disponibilidade de Leito:** O sistema deve bloquear a alocação de um leito com estado `AGUARDANDO_HIGIENIZACAO` até que o serviço de limpeza confirme a conclusão.
*   **Critérios de Conclusão:** Aprovação formal do Scrum Master baseada na execução bem-sucedida dos fluxos de ponta a ponta (E2E).

---

### 4. Checklist de Qualidade (QA Gate)
Antes de qualquer *merge* para o ambiente de produção, os seguintes critérios devem ser verificados:

1.  **Segurança:** Nenhum log contém dados sensíveis (PII/PHI) em texto claro.
2.  **Observabilidade:** Todos os erros críticos disparam alertas via Prometheus/Grafana.
3.  **Performance:** Consultas de relatórios (BI) não impactam a latência do banco transacional (uso de réplicas de leitura).
4.  **Auditoria:** 100% das ações de escrita possuem registo imutável na trilha de auditoria.

**Nota:** Qualquer falha nos testes de aceitação (UAT) resultará em *blocker* imediato para o *deploy* em ambiente de produção.

---
