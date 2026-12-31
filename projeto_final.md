# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP)** para o Sistema de Gestão Hospitalar (HIS). Esta versão foca na fundação da jornada clínica e na segurança de acesso, garantindo a conformidade com as regras de auditoria e integridade de dados.

---

### Sprint 1: Fundação, Segurança e Admissão (2 Semanas)
*Objetivo: Estabelecer a infraestrutura de autenticação e o fluxo de entrada do paciente.*

1. **US01 - Autenticação e RBAC (Alta Prioridade)**
   - **História:** Como utilizador, quero autenticar-me com o meu perfil para aceder apenas às funcionalidades permitidas pelo meu cargo.
   - **Critérios de Aceitação:**
     - Login com credenciais únicas.
     - Aplicação de RBAC (acesso restrito a módulos específicos).
     - Registo de log de acesso (Audit Trail) com ID_Utilizador e Timestamp.
2. **US02 - Admissão de Paciente (Alta Prioridade)**
   - **História:** Como rececionista, quero registar um paciente para iniciar o seu percurso clínico.
   - **Critérios de Aceitação:**
     - Criação de ficha com dados básicos (Nome, ID, Data Nascimento).
     - Opção de "Paciente Desconhecido" para casos críticos.
     - Geração de número de episódio único.

---

### Sprint 2: Triagem e Fluxo de Urgência (2 Semanas)
*Objetivo: Implementar o atendimento clínico inicial e a classificação de risco.*

3. **US03 - Triagem de Manchester (Alta Prioridade)**
   - **História:** Como enfermeiro, quero registar sinais vitais e classificar o risco do paciente.
   - **Critérios de Aceitação:**
     - Formulário de sinais vitais (Tensão, Pulso, Temperatura).
     - Seleção de cor de prioridade (Manchester).
     - Atualização automática do estado do episódio para `AGUARDANDO_MEDICO`.
4. **US04 - Atendimento Médico (Alta Prioridade)**
   - **História:** Como médico, quero evoluir o prontuário e prescrever medicação.
   - **Critérios de Aceitação:**
     - Registo de anamnese e hipótese diagnóstica.
     - Interface de prescrição com validação de campos obrigatórios.
     - Registo de auditoria em cada alteração de prescrição.

---

### Sprint 3: Gestão de Leitos e Logística de Apoio (2 Semanas)
*Objetivo: Gestão de recursos físicos e integração com serviços de suporte.*

5. **US05 - Gestão de Leitos (Média Prioridade)**
   - **História:** Como enfermeiro-chefe, quero alocar um leito a um paciente internado.
   - **Critérios de Aceitação:**
     - Visualização de mapa de leitos (Livre, Ocupado, Higienização).
     - Bloqueio de alocação em leitos com estado `AGUARDANDO_HIGIENIZACAO`.
     - Mudança de estado do leito via sistema.
6. **US06 - Requisição Interna de Stock (Média Prioridade)**
   - **História:** Como enfermeiro-chefe, quero requisitar materiais ao armazém central.
   - **Critérios de Aceitação:**
     - Formulário de requisição por setor.
     - Validação de stock disponível.
     - Notificação para a equipa de logística.

---

### Sprint 4: Alta e Auditoria (2 Semanas)
*Objetivo: Fecho do ciclo clínico e conformidade legal.*

7. **US07 - Alta Hospitalar (Alta Prioridade)**
   - **História:** Como médico, quero dar alta clínica ao paciente.
   - **Critérios de Aceitação:**
     - Validação: Só permite alta se não existirem prescrições pendentes.
     - Geração de sumário de alta.
     - Mudança de estado do leito para `AGUARDANDO_HIGIENIZACAO` automaticamente.
8. **US08 - Trilha de Auditoria (Alta Prioridade)**
   - **História:** Como auditor, quero consultar o histórico de ações críticas no sistema.
   - **Critérios de Aceitação:**
     - Relatório de logs imutáveis (quem, quando, o quê).
     - Filtro por utilizador, data e tipo de ação.

---

### Notas de Gestão
*   **Critérios de Aceitação:** Todos os desenvolvimentos devem passar por testes unitários e de integração antes da demonstração.
*   **Comunicação:** As *Daily Stand-ups* ocorrerão via canal de comunicação da fábrica para garantir o alinhamento entre as equipas de Backend (Spring Boot) e Frontend (Angular).
*   **Priorização:** A prioridade foi definida com base na criticidade assistencial (Fluxo de Urgência) e na necessidade de conformidade (Auditoria).

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Para o Sistema de Gestão Hospitalar Pública (HIS), a arquitetura deve priorizar a **resiliência, a rastreabilidade (auditoria) e a consistência transacional**, respeitando a natureza crítica do ambiente hospitalar.

### 1. Stack Tecnológica Recomendada (Proporcional e Robusta)

*   **Backend:** **Java 21 + Spring Boot 3.x**. Escolhido pela robustez em transações ACID, tipagem forte e ecossistema maduro para regras de negócio complexas.
*   **Frontend:** **Angular 18+**. Ideal para formulários complexos, tipagem rigorosa e gestão de estados em aplicações corporativas de grande escala.
*   **Persistência (Híbrida):**
    *   **Supabase (PostgreSQL):** Dados transacionais (prontuários, escalas, financeiro, inventário). Uso intensivo de *Row Level Security* (RLS) para garantir que apenas utilizadores autorizados acedam a dados sensíveis.
    *   **MongoDB Atlas:** Logs de auditoria imutáveis, telemetria de dispositivos médicos e documentos clínicos não estruturados (JSONB/BSON).
*   **Cache e Mensageria:** **Redis** (sessões e painéis de urgência) e **RabbitMQ** (comunicação assíncrona entre módulos, como o alerta de higienização de leitos).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura organiza-se para isolar o core clínico das operações de suporte, permitindo a evolução para microsserviços no futuro.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Interface otimizada para tablets (enfermagem) e desktops (médicos/admin).
*   **Componentes Reutilizáveis:** Biblioteca de UI focada em acessibilidade e atalhos de teclado.
*   **State Management:** Gestão de contexto de utilizador (RBAC) e sessão ativa.

#### B. Camada de Aplicação (API Gateway / Backend)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, Financeiro, RH, MDT).
*   **Segurança (RBAC/ABAC):** Spring Security integrado com JWT, validando permissões em cada *endpoint* baseando-se no perfil (Médico, Enfermeiro, Admin, Auditor).
*   **Máquinas de Estado:** Implementação de *State Machines* para garantir que um paciente não salta etapas (ex: `Triagem` -> `Atendimento` -> `Alta`).

#### C. Camada de Integração e Eventos
*   **Event Bus (RabbitMQ):** Desacopla a ação clínica da reação administrativa.
    *   *Exemplo:* Evento `AltaMedicaRegistada` dispara automaticamente:
        1.  `ServiçosGerais`: Alerta de higienização de leito.
        2.  `Faturação`: Início do fecho administrativo.
        3.  `Farmácia`: Verificação de devolução de medicamentos não usados.

#### D. Camada de Persistência e Dados
*   **PostgreSQL (Relacional):** Garantia de integridade referencial. Uso de *schemas* para separar domínios (ex: `schema_clinico`, `schema_financeiro`).
*   **MongoDB (NoSQL):** Armazenamento de *Audit Trail* (quem, quando, o quê). Essencial para conformidade legal e auditoria interna.

---

### 3. Limites e Regras de Segurança (SoD)

Para garantir a **Segregação de Funções (SoD)** e a integridade do sistema:

1.  **Isolamento de Dados:** O módulo de `Compras` não possui permissão de leitura nos `Prontuários Clínicos`.
2.  **Trilha de Auditoria (Audit Trail):** Qualquer alteração em registos sensíveis é capturada por um *Interceptor* no backend e persistida no MongoDB com `correlation_id` e `ip_origem`.
3.  **Break-the-Glass:** Mecanismo de emergência que permite acesso a dados restritos em situações de risco de vida, disparando uma notificação imediata para a `Auditoria Interna` e `Comissão de Ética`.
4.  **Consistência:** O sistema bloqueia a `Alta Administrativa` se não houver o registo de `Alta Médica` ou `Óbito` no módulo clínico.

---

### 4. Observabilidade e Manutenção
*   **Logs:** Estruturados em JSON, centralizados para análise via stack ELK ou Grafana Loki.
*   **Monitoramento:** Métricas de latência e saúde do sistema via **Prometheus + Grafana**, com alertas configurados para rutura de stock ou falha de integração com equipamentos laboratoriais (HL7/FHIR).

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases modulares, garantindo a integridade transacional e a rastreabilidade exigidas.

---

### 1. Estrutura de Ficheiros (Modular Monolith)
A estrutura segue o padrão de *Bounded Contexts* para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia          # Triagem, Admissão, Fluxo de Manchester
    /internamento      # Gestão de Leitos, Prescrição, Bloco
    /mdt               # Laboratório, Imagiologia, Farmácia
    /administrativo    # RH, Compras, Financeiro, Logística
    /governacao        # Auditoria, Jurídico, Dashboards BI
  /shared
    /infrastructure    # DB (PostgreSQL), Cache (Redis), Mensageria (RabbitMQ)
    /security          # RBAC/ABAC, JWT, Audit Trail Interceptor
    /events            # Event Bus para comunicação desacoplada
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Semanas 1-4)
* **Objetivo:** Estabelecer a base de dados, autenticação e trilha de auditoria.
* **Entregáveis:**
    * Setup do **PostgreSQL** com particionamento para `logs_auditoria`.
    * Implementação do **Middleware de Auditoria**: Intercetor que captura `user_id`, `action`, `payload` (antes/depois) e `ip`.
    * **RBAC/ABAC**: Configuração do sistema de permissões baseado nos perfis definidos (Direção, Médico, Enfermeiro, etc.).

#### Fase 2: Ciclo Assistencial (Semanas 5-12)
* **Objetivo:** Implementar o fluxo do paciente (Urgência e Internamento).
* **Entregáveis:**
    * **Máquina de Estado:** Implementação dos estados de episódio (`ADMITIDO` $\rightarrow$ `TRIAGEM` $\rightarrow$ `ATENDIMENTO` $\rightarrow$ `ALTA`).
    * **Gestão de Leitos:** Bloqueio de ocupação e integração com o módulo de higienização.
    * **Prescrição Eletrónica:** Validação de doses e interação medicamentosa (integração com base de dados CID-10/Farmacopeia).

#### Fase 3: Suporte e Logística (Semanas 13-20)
* **Objetivo:** Automatizar o fluxo de aprovação e gestão de stocks.
* **Entregáveis:**
    * **Workflow de Aprovação:** Implementação de alçadas financeiras (Regra de Negócio: `Solicitante` $\neq$ `Aprovador`).
    * **Gestão de Stocks:** Baixa automática de consumíveis via eventos de domínio (ex: `AdministracaoMedicamento` dispara `BaixaStockFarmacia`).

#### Fase 4: Observabilidade e BI (Semanas 21-24)
* **Objetivo:** Garantir a saúde do sistema e suporte à decisão.
* **Entregáveis:**
    * **Observabilidade:** Configuração de logs JSON e métricas (Prometheus) para latência de APIs.
    * **Data Mart:** Criação de réplica de leitura para o **Apache Superset** (BI).

---

### 3. Matriz de Responsabilidades (Squads)

| Squad | Responsabilidade Principal | Tecnologias Chave |
| :--- | :--- | :--- |
| **Core Clínico** | Prontuário, Triagem, Prescrições | NestJS/Fastify, PostgreSQL |
| **Logística/Admin** | Compras, RH, Stocks, Financeiro | NestJS, RabbitMQ |
| **Plataforma/DevOps** | CI/CD, Observabilidade, Segurança | Docker, Prometheus, Grafana |
| **Governação/BI** | Auditoria, Relatórios, Compliance | SQL, Apache Superset |

---

### 4. Riscos Técnicos e Mitigação

1. **Risco: Concorrência na Alocação de Leitos.**
    * *Mitigação:* Utilização de bloqueios otimistas (*Optimistic Locking*) no PostgreSQL e transações ACID estritas para evitar "overbooking" de camas.
2. **Risco: Indisponibilidade do Sistema em Emergências.**
    * *Mitigação:* Implementação do modo *Break-the-Glass* (acesso de emergência) com registo imediato e alerta prioritário para a Auditoria Interna.
3. **Risco: Performance em Consultas de Auditoria.**
    * *Mitigação:* Particionamento de tabelas por data/setor para os logs de auditoria e uso de índices parciais.
4. **Risco: Falha na Comunicação entre Módulos.**
    * *Mitigação:* Uso de *Transactional Outbox Pattern* para garantir que, se um evento de domínio for gerado, ele seja obrigatoriamente enviado ao RabbitMQ.

---

### 5. Verificação de Conformidade
* **Checklist de Auditoria:** Cada funcionalidade só será considerada "Pronta" se o `Audit Trail` registar corretamente a ação.
* **Segregação de Funções (SoD):** Testes automatizados (Unitários/Integração) devem validar que utilizadores com perfil `Compras` não conseguem aceder a funções de `Aprovação Financeira`.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Para garantir a robustez e a conformidade do **Sistema de Gestão Hospitalar (HIS)**, apresento o plano de testes estruturado conforme a metodologia de Garantia de Qualidade (QA).

---

### 1. Plano de Testes Unitários (Nível de Componente)
Foco na lógica de negócio isolada (serviços, entidades e validadores).

*   **Escopo:**
    *   **Máquinas de Estado:** Validar transições de estados de pacientes (ex: `INTERNADO` -> `ALTA_MEDICA`).
    *   **Regras de RBAC:** Verificar se utilizadores sem permissão (ex: Enfermeiro) não conseguem aceder a funções de Direção (ex: Aprovação de Orçamento).
    *   **Cálculos de Stock:** Validar baixa de inventário e alertas de rutura.
*   **Comandos de Execução:**
    *   `mvn test` (Java/Spring) ou `npm run test:unit` (Node/NestJS).
*   **Critérios de Conclusão:**
    *   Cobertura de código (*Code Coverage*) mínima de 80%.
    *   Zero falhas em testes de lógica de transição de estados.

---

### 2. Plano de Testes de Integração (Nível de Módulo)
Foco na comunicação entre módulos, persistência e mensageria.

*   **Escopo:**
    *   **Fluxo de Requisição:** Validar se a `Requisição Interna` (Setor) dispara o evento para a `Logística` e atualiza o estado no PostgreSQL.
    *   **Mensageria (Outbox/RabbitMQ):** Garantir que o evento `AltaMedicaRegistada` é consumido pelo módulo de `Higienização`.
    *   **Persistência:** Verificar se a trilha de auditoria (*Audit Trail*) é escrita em todas as operações de escrita (INSERT/UPDATE).
*   **Comandos de Execução:**
    *   `mvn verify` (Spring Boot) ou `npm run test:e2e` (NestJS).
*   **Critérios de Conclusão:**
    *   Sucesso na comunicação assíncrona entre módulos (sem perda de mensagens).
    *   Persistência correta dos logs de auditoria com `correlation_id` preservado.

---

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
Foco na jornada do utilizador e conformidade com os processos hospitalares.

*   **Cenários Críticos (User Stories):**
    1.  **Break-the-Glass:** Médico acede a prontuário restrito em emergência; sistema deve permitir acesso e disparar alerta para Auditoria.
    2.  **Segregação de Funções (SoD):** O utilizador que solicita a compra não pode ser o mesmo que aprova o pagamento.
    3.  **Fluxo de Alta:** O sistema deve bloquear a `Alta Administrativa` se não existir `Alta Médica` registada.
*   **Critérios de Conclusão:**
    *   Validação manual ou automatizada (Cucumber/Gherkin) dos fluxos descritos na documentação funcional.
    *   Aprovação formal do Scrum Master após demonstração do fluxo *end-to-end* em ambiente de *staging*.

---

### 4. Checklist de Reporte de Bugs
Qualquer falha detetada deve ser reportada com a seguinte estrutura:

1.  **ID/Título:** (Ex: BUG-001: Falha na transição de estado de leito).
2.  **Severidade:** (Crítica, Alta, Média, Baixa).
3.  **Passos para Reproduzir:** (Sequência exata de cliques/chamadas API).
4.  **Resultado Esperado:** (Conforme especificação funcional).
5.  **Resultado Obtido:** (O que aconteceu no sistema).
6.  **Evidência:** (Log JSON ou print de tela).

---

### 5. Estratégia de Observabilidade (QA Pós-Deploy)
*   **Monitorização:** Verificar dashboards no **Grafana** para latência de APIs e erros 5xx.
*   **Alertas:** Garantir que o Prometheus dispara alertas se o tempo de resposta das transações de triagem exceder o SLA definido.
*   **Auditoria:** Revisão semanal dos logs de auditoria para identificar tentativas de acesso não autorizado ou violações de SoD.

---
