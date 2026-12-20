# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** do Sistema de Gestão Hospitalar (HIS). O foco desta sprint é estabelecer a base de autenticação, a estrutura de dados central e o fluxo crítico de admissão e triagem.

---

### Sprint 1: Fundação e Fluxo de Admissão (Duração: 2 semanas)

**Objetivo:** Permitir que o hospital registe um paciente e realize a triagem de risco, garantindo a segurança de acesso (RBAC).

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| **US01** | Como Administrador, quero gerir utilizadores e perfis (RBAC) para garantir a segurança. | Alta | Criar utilizadores com perfis (Médico, Enfermeiro, Admin); Bloquear acesso a módulos não autorizados. |
| **US02** | Como Rececionista, quero admitir um paciente (mesmo sem documentos) para iniciar o atendimento. | Alta | Gerar ID de episódio; Permitir modo "Paciente Desconhecido"; Validar campos obrigatórios. |
| **US03** | Como Enfermeiro, quero realizar a triagem de risco (Manchester) para definir a prioridade do paciente. | Alta | Registo de sinais vitais; Seleção de cor de prioridade; Cálculo automático de tempo de espera. |
| **US04** | Como Médico, quero visualizar a fila de urgência ordenada por prioridade para atender os casos críticos. | Alta | Listagem em tempo real; Filtro por estado (`AGUARDANDO_MEDICO`); Destaque visual para prioridades altas. |

---

### Sprint 2: Prontuário e Prescrição (Duração: 2 semanas)

**Objetivo:** Implementar o núcleo clínico, permitindo a evolução do paciente e a prescrição medicamentosa.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| **US05** | Como Médico, quero registar a evolução clínica no prontuário para documentar o atendimento. | Alta | Editor de texto com histórico imutável; Assinatura digital do médico; Timestamp automático. |
| **US06** | Como Médico, quero prescrever medicamentos para o paciente. | Alta | Validação de dose; Bloqueio de prescrição sem ID de paciente; Integração com catálogo CID-10. |
| **US07** | Como Enfermeiro, quero visualizar a prescrição médica para administrar a medicação. | Alta | Lista de tarefas de medicação por paciente; Botão de "Administrado" com registo de utilizador. |

---

### Sprint 3: Gestão de Leitos e Alta (Duração: 2 semanas)

**Objetivo:** Fechar o ciclo assistencial básico com a gestão de internamento e desfecho.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| **US08** | Como Enfermeiro-Chefe, quero alocar um paciente a um leito. | Média | Mapa de leitos visual; Bloqueio de alocação em leitos "Em Higienização". |
| **US09** | Como Médico, quero dar a Alta Clínica para encerrar o episódio. | Média | Geração de sumário de alta; Bloqueio de novas prescrições após alta; Disparo de alerta para limpeza. |
| **US10** | Como Auditor, quero consultar a trilha de auditoria (Audit Trail) de qualquer ação. | Média | Log de `utilizador_id`, `acao`, `timestamp` e `dados_anteriores/novos` em formato JSON. |

---

### Notas de Implementação (Scrum Master)

1.  **Critérios de Aceitação Transversais:**
    *   **Segurança:** Todas as ações devem estar vinculadas a um `correlation_id` e registadas na tabela de auditoria.
    *   **Performance:** Tempo de resposta da interface de triagem deve ser inferior a 2 segundos.
    *   **Conformidade:** O sistema deve impedir a alta administrativa sem a prévia alta médica (bloqueio de fluxo).
2.  **Gestão de Riscos:**
    *   A prioridade foi dada ao fluxo de Urgência por ser o mais crítico para a vida do paciente.
    *   A arquitetura deve seguir o padrão de **Máquinas de Estado** para evitar que um paciente "salte" etapas (ex: ser internado sem triagem).
3.  **Próximos Passos:**
    *   Após a Versão 0.1, o backlog da Versão 0.2 focará no **Módulo de MDT (Laboratório/Farmácia)** e **Gestão de Stocks**.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente as diretrizes estabelecidas.

### 1. Stack Tecnológica Recomendada
Para garantir um equilíbrio entre robustez corporativa e agilidade de manutenção:

*   **Backend:** Java 21 + Spring Boot (Modular Monolith).
*   **Frontend:** Angular (TypeScript) para interfaces complexas e tipadas.
*   **Persistência Relacional:** Supabase (PostgreSQL) – Foco em ACID, integridade de prontuários e transações financeiras.
*   **Persistência NoSQL/Logs:** MongoDB Atlas – Armazenamento de logs de auditoria, telemetria e documentos clínicos não estruturados.
*   **Cache/Filas:** Redis (Sessões, rate limiting e cache de catálogos).
*   **Mensageria:** RabbitMQ (Comunicação assíncrona entre módulos).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por **Bounded Contexts** (Contextos Delimitados), garantindo que a lógica de negócio de cada área seja isolada.

#### Camada de Apresentação (Frontend)
*   **Angular SPA:** Interfaces baseadas em componentes, utilizando *Reactive Forms* para formulários clínicos complexos.
*   **Comunicação:** API Gateway (Nginx) roteando requisições para os módulos específicos.

#### Camada de Aplicação (Backend - Spring Boot)
*   **Módulos (Bounded Contexts):**
    *   `Urgencia/Ambulatorio`: Gestão de episódios e triagem.
    *   `Internamento/Bloco`: Gestão de leitos e escalas.
    *   `MDT`: Integração com exames e farmácia.
    *   `Admin/Financeiro`: Gestão de RH, compras e aprovações.
    *   `Governação`: Auditoria e relatórios.
*   **Padrão de Comunicação:** Eventos de domínio (ex: `AltaMedicaRegistada` dispara `HigienizacaoLeito`).

#### Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):** Tabelas transacionais (`Pacientes`, `Prescricoes`, `MovimentacoesFinanceiras`). Uso de *Row Level Security* (RLS) para controle de acesso granular.
*   **MongoDB Atlas:** Coleções de `AuditTrail` (imutáveis) e logs de sistema, permitindo alta performance em leitura de histórico.

---

### 3. Limites e Regras de Segurança (RBAC/ABAC)

Para garantir a integridade e conformidade:

1.  **Segregação de Funções (SoD):** O código deve impedir que o mesmo utilizador inicie e aprove o mesmo processo financeiro. A validação é feita via *Interceptors* no Spring Security.
2.  **Trilha de Auditoria:** Qualquer alteração em dados sensíveis (prontuários, prescrições) dispara um evento para o MongoDB, registando o `correlation_id`, `utilizador_id` e o *payload* da alteração.
3.  **Break-the-Glass:** Fluxo de exceção monitorizado que permite acesso a dados restritos em emergências, disparando alerta imediato para a Auditoria Interna.
4.  **Máquinas de Estado:** Implementadas via *Spring State Machine* para garantir que um paciente não salte etapas (ex: não pode haver `Alta Administrativa` sem `Alta Médica`).

---

### 4. Estratégia de Escalabilidade
*   **Stateless:** A aplicação não armazena estado de sessão localmente; utiliza JWT armazenado no Redis para autenticação.
*   **Escalabilidade Horizontal:** O monólito modular permite que, caso o módulo de `Urgência` sofra sobrecarga, ele seja extraído para um microsserviço independente sem alterar o core do sistema.
*   **Data Mart Analítico:** Consultas pesadas de BI (Apache Superset) são direcionadas a uma réplica de leitura do PostgreSQL, preservando a performance do ambiente transacional.

Esta arquitetura garante que o hospital tenha um sistema previsível, seguro e capaz de evoluir conforme as necessidades clínicas e administrativas.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A organização do repositório seguirá o padrão de domínios para garantir o desacoplamento:

```text
/src
  /modules
    /urgencia        # Fluxo de triagem e atendimento agudo
    /internamento    # Gestão de leitos, cirurgias e alta
    /mdt             # Laboratório, Imagiologia e Farmácia
    /administrativo  # RH, Finanças, Compras e Logística
    /governacao      # Auditoria, Jurídico e BI
  /shared
    /auth            # RBAC/ABAC e JWT
    /audit           # Interceptor de trilha de auditoria
    /events          # EventBus (RabbitMQ/Outbox)
  /config            # Configurações de infraestrutura
```

---

### 2. Plano de Implementação por Fases

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer a base de autenticação, auditoria e comunicação entre módulos.
*   **Entregáveis:**
    *   Setup do **PostgreSQL** com particionamento de tabelas (`audit_logs`).
    *   Implementação do **Middleware de Auditoria**: Interceptor que captura `user_id`, `action`, `old_value`, `new_value`.
    *   Configuração do **RBAC**: Middleware que valida permissões baseadas na matriz do documento de especificação.

#### Fase 2: Ciclo Assistencial - Urgência e Triagem (Sprint 3-5)
*   **Objetivo:** Implementar a jornada do paciente agudo.
*   **Entregáveis:**
    *   Máquina de Estado: `ADMITIDO` $\rightarrow$ `TRIAGEM` $\rightarrow$ `ATENDIMENTO`.
    *   Endpoint de "Break-the-Glass": Acesso emergencial com log de auditoria obrigatório.
    *   Integração com Redis para painel de senhas em tempo real.

#### Fase 3: Ciclo Assistencial - Internamento e MDT (Sprint 6-8)
*   **Objetivo:** Gestão de leitos e prescrições.
*   **Entregáveis:**
    *   Módulo de Leitos: Bloqueio de alocação em leitos `AGUARDANDO_HIGIENIZACAO`.
    *   Fluxo de Prescrição: Validação de dose/interação (MDT) e baixa automática em stock.
    *   Eventos de Domínio: `AltaMedicaRegistada` dispara `HigienizacaoLeito`.

#### Fase 4: Ciclo de Suporte - Administrativo e Financeiro (Sprint 9-11)
*   **Objetivo:** Implementar a segregação de funções (SoD).
*   **Entregáveis:**
    *   Workflow de Compras: Validação de alçadas (Direção Administrativa vs. Direção Geral).
    *   Integração com Auditoria Interna: Relatórios de conformidade e verificação de dotação orçamental.

---

### 3. Matriz de Responsabilidades (Squads)

| Equipa | Responsabilidade Principal | Foco Técnico |
| :--- | :--- | :--- |
| **Core Backend** | Infraestrutura, Auth, Auditoria | Node.js/Fastify, PostgreSQL, Redis |
| **Squad Clínico** | Urgência, Internamento, MDT | Máquinas de estado, Integração HL7/FHIR |
| **Squad Admin** | Financeiro, Compras, RH | Workflows de aprovação, Integração ERP |
| **Squad DevOps** | CI/CD, Observabilidade, Backup | Docker, Kubernetes, Prometheus/Grafana |

---

### 4. Riscos Técnicos e Mitigação

1.  **Risco: Concorrência na Alocação de Leitos**
    *   *Mitigação:* Utilizar transações ACID rigorosas no PostgreSQL com `SELECT FOR UPDATE` para evitar que dois pacientes sejam alocados na mesma cama simultaneamente.
2.  **Risco: Gargalo de Performance em Relatórios**
    *   *Mitigação:* Implementar a estratégia de **Data Mart Analítico** (Réplica de leitura) para que consultas pesadas de BI não degradem a performance do atendimento clínico.
3.  **Risco: Falha na Consistência de Dados (Eventual Consistency)**
    *   *Mitigação:* Utilizar o padrão **Transactional Outbox** para garantir que eventos (ex: `AltaMedica`) sejam publicados no RabbitMQ apenas se a transação no banco for confirmada.
4.  **Risco: Acesso Indevido a Dados Sensíveis**
    *   *Mitigação:* Implementar **ABAC (Attribute-Based Access Control)**, onde o acesso ao prontuário é validado não apenas pelo perfil, mas pela relação médico-paciente (ex: o médico só vê o prontuário se o paciente estiver na sua ala).

---

### 5. Verificação de Qualidade
*   **Testes Unitários:** Obrigatórios para todas as regras de negócio (ex: transições de máquinas de estado).
*   **Testes de Integração:** Validação do fluxo completo de compras (Solicitação $\rightarrow$ Aprovação $\rightarrow$ Receção).
*   **Logs:** Todos os logs devem ser estruturados em JSON para ingestão automática no stack de observabilidade.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade com as regras de negócio (RBAC) e resiliência dos fluxos críticos.

---

### 1. Plano de Testes Unitários (Nível de Componente)
**Objetivo:** Validar a lógica de negócio isolada (serviços, entidades e máquinas de estado).

*   **Comandos/Ações:**
    *   Executar `mvn test` (Java/Spring) ou `npm run test` (Node/NestJS) com cobertura mínima de 80%.
    *   Validar transições de estados na `StateMachine` (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
    *   Testar validadores de regras de negócio (ex: impedir alta sem sumário clínico).
*   **Critérios de Conclusão:**
    *   100% de sucesso nos testes de lógica de transição de estado.
    *   Testes de unidade para todas as classes de serviço de cálculo de SLA e validação de permissões (RBAC).

### 2. Plano de Testes de Integração (Nível de Módulo)
**Objetivo:** Validar a comunicação entre módulos (ex: Urgência -> Farmácia -> Logística) e persistência.

*   **Comandos/Ações:**
    *   Testar o fluxo de `Transactional Outbox`: Simular falha na mensageria (RabbitMQ/Kafka) e verificar se o evento é reprocessado após a normalização.
    *   Validar a persistência no PostgreSQL: Executar testes de integridade referencial em operações de "Alta Administrativa" vs "Alta Médica".
    *   Testar a API de Auditoria: Verificar se cada alteração em prontuário gera um registo imutável na tabela de `AuditTrail`.
*   **Critérios de Conclusão:**
    *   Sucesso na comunicação assíncrona entre módulos sem perda de mensagens.
    *   Validação de que o `correlation_id` é mantido em todo o rastreio da requisição.

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Garantir que o sistema atende aos requisitos operacionais e de segurança.

*   **Comandos/Ações (Cenários de Teste):**
    *   **Teste de SoD (Segregação de Funções):** Tentar realizar uma compra com perfil de "Enfermeiro-Chefe" e verificar o bloqueio de acesso (403 Forbidden).
    *   **Teste de Emergência ("Break-the-Glass"):** Simular acesso a prontuário restrito por um médico em situação de urgência; verificar se o sistema exige justificativa e dispara alerta para a Auditoria.
    *   **Teste de Fluxo de Leito:** Tentar alocar um paciente em leito com estado `AGUARDANDO_HIGIENIZACAO` e verificar o bloqueio do sistema.
*   **Critérios de Conclusão:**
    *   Cumprimento estrito da Matriz de Permissões (RBAC) definida no documento de especificação.
    *   Aprovação do Scrum Master nos fluxos de "Alta Hospitalar" e "Requisição de Materiais".

---

### 4. Checklist de Reporte de Bugs
Qualquer falha detetada deve ser reportada seguindo o padrão:
1.  **ID do Caso de Teste:** (Ex: TC-URG-001)
2.  **Passos Reproduzíveis:** (Sequência de cliques/chamadas API)
3.  **Resultado Esperado:** (Conforme especificação funcional)
4.  **Resultado Obtido:** (Erro ou comportamento divergente)
5.  **Severidade:** (Crítica/Alta/Média/Baixa)

**Nota:** A execução destes testes deve ocorrer em ambiente de *Staging* espelhado (Docker Compose), garantindo que as métricas de observabilidade (Prometheus/Grafana) estejam ativas para monitorizar o impacto das cargas de teste.

---
