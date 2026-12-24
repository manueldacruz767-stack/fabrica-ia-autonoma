# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a espinha dorsal clínica e a segurança de acesso, permitindo o fluxo básico de atendimento e a rastreabilidade necessária.

---

### Sprint 1: Fundação, Acesso e Admissão (Duração: 2 semanas)
*Objetivo: Permitir que o hospital identifique pacientes e controle quem acede ao sistema.*

1. **US01 - Autenticação e RBAC (Alta Prioridade)**
   - **História:** Como administrador de TI, quero configurar perfis de utilizadores para que cada profissional tenha acesso apenas às funcionalidades do seu cargo.
   - **Critérios de Aceitação:**
     - Login com credenciais únicas.
     - Sistema bloqueia acesso a módulos não autorizados (ex: Enfermeiro não acede ao módulo Financeiro).
     - Registo de log de acesso (quem, quando, IP).

2. **US02 - Admissão de Pacientes (Alta Prioridade)**
   - **História:** Como rececionista, quero registar um novo paciente para que ele possa entrar no fluxo de atendimento.
   - **Critérios de Aceitação:**
     - Formulário de registo com campos obrigatórios (Nome, Data Nascimento, ID/NIF).
     - Funcionalidade "Paciente Desconhecido" para casos de emergência.
     - Geração de um ID de Prontuário único.

---

### Sprint 2: Fluxo Clínico de Urgência (Duração: 2 semanas)
*Objetivo: Implementar o ciclo de vida do paciente na urgência.*

3. **US03 - Triagem de Risco (Alta Prioridade)**
   - **História:** Como enfermeiro, quero classificar o risco do paciente para definir a prioridade de atendimento médico.
   - **Critérios de Aceitação:**
     - Registo de sinais vitais e queixa principal.
     - Atribuição de cor de prioridade (Manchester).
     - Atualização automática do estado do episódio para `AGUARDANDO_MEDICO`.

4. **US04 - Prontuário Médico e Prescrição (Alta Prioridade)**
   - **História:** Como médico, quero registar a evolução clínica e prescrever medicação.
   - **Critérios de Aceitação:**
     - Interface para anamnese e hipótese diagnóstica.
     - Campo de prescrição com validação de campos obrigatórios.
     - Assinatura digital do médico no registo.

---

### Sprint 3: Execução Assistencial e Logística (Duração: 2 semanas)
*Objetivo: Fechar o ciclo de execução da prescrição e gestão de stock.*

5. **US05 - Administração de Medicação (Alta Prioridade)**
   - **História:** Como enfermeiro, quero checar a administração de medicação prescrita.
   - **Critérios de Aceitação:**
     - Visualização de lista de prescrições ativas.
     - Registo de hora de administração.
     - O sistema impede a administração sem prescrição médica válida.

6. **US06 - Requisição Interna de Stock (Média Prioridade)**
   - **História:** Como enfermeiro-chefe, quero solicitar materiais ao armazém para repor o stock do setor.
   - **Critérios de Aceitação:**
     - Criação de requisição interna.
     - Notificação para a equipa de Logística/Farmácia.
     - Atualização do estado do pedido (Pendente, Aprovado, Entregue).

---

### Sprint 4: Auditoria e Governação (Duração: 2 semanas)
*Objetivo: Garantir a conformidade legal e a integridade dos dados.*

7. **US07 - Trilha de Auditoria (Alta Prioridade)**
   - **História:** Como auditor interno, quero consultar o histórico de alterações de qualquer prontuário.
   - **Critérios de Aceitação:**
     - Registo imutável de `utilizador_id`, `acao`, `dados_anteriores`, `dados_novos` e `timestamp`.
     - Relatório de exportação de auditoria em formato legível.

8. **US08 - Funcionalidade "Break-the-Glass" (Alta Prioridade)**
   - **História:** Como médico de urgência, quero aceder a dados restritos em emergência de vida ou morte.
   - **Critérios de Aceitação:**
     - Botão de acesso de emergência com campo de justificativa obrigatória.
     - Disparo de alerta automático para a Auditoria Interna e Comissão de Ética.

---

### Resumo do Backlog V0.1

| Sprint | Prioridade | História | Foco |
| :--- | :--- | :--- | :--- |
| 1 | Alta | Autenticação/RBAC | Segurança |
| 1 | Alta | Admissão | Identificação |
| 2 | Alta | Triagem | Fluxo Clínico |
| 2 | Alta | Prontuário | Registo Clínico |
| 3 | Alta | Administração Med. | Assistência |
| 3 | Média | Requisição Stock | Logística |
| 4 | Alta | Auditoria | Conformidade |
| 4 | Alta | Break-the-Glass | Ética/Segurança |

**Nota:** Todos os critérios de aceitação devem ser validados através de testes unitários e de integração antes da conclusão de cada Sprint. A comunicação entre agentes será feita via eventos de domínio (ex: `PrescricaoCriada` -> `NotificacaoEnfermagem`).

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente a stack recomendada.

### 1. Stack Tecnológica (Proporcional e Robusta)

Para garantir a manutenção preventiva e a análise crítica, a stack é composta por:

*   **Backend:** Java 21 + Spring Boot (Arquitetura Modular Monolith).
*   **Frontend:** Angular (TypeScript) para interfaces clínicas complexas.
*   **Persistência (Relacional):** **Supabase (PostgreSQL)** para dados transacionais (ACID), auditoria e prontuários.
*   **Persistência (NoSQL/Logs):** **MongoDB Atlas** para logs de auditoria, telemetria e dados não estruturados (ex: laudos médicos dinâmicos).
*   **Cache/Mensageria:** Redis (Sessões/Rate Limiting) + RabbitMQ (Event-Driven/Outbox Pattern).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é dividida em domínios (Bounded Contexts) que comunicam via eventos, garantindo que o sistema não se torne um "big ball of mud".

#### A. Camada de Apresentação (Frontend)
*   **Angular:** Aplicação SPA com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **UI/UX:** Componentes reutilizáveis com design system focado em acessibilidade e alta performance.

#### B. Camada de Aplicação e Domínio (Backend)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, MDT, Financeiro, RH).
*   **Máquinas de Estado:** Implementadas via Spring State Machine para garantir que um paciente não salte de "Admitido" para "Alta" sem passar pelos estados clínicos obrigatórios.
*   **Segurança (RBAC/ABAC):** Spring Security com JWT, validando permissões em cada *endpoint* baseando-se no perfil do utilizador.

#### C. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):** Armazena o "Core" do negócio: Pacientes, Prescrições, Escalas, Movimentações de Stock e Faturação.
*   **MongoDB Atlas:** Armazena o "Audit Trail" (trilha de auditoria imutável) e logs de sistema, permitindo consultas rápidas sobre quem alterou o quê e quando.

---

### 3. Limites e Comunicação (Event-Driven)

Para manter o desacoplamento, utilizamos o padrão **Transactional Outbox**:

1.  **Ação:** O médico regista uma "Alta Médica" no PostgreSQL.
2.  **Evento:** O sistema insere um registo na tabela `outbox` na mesma transação ACID.
3.  **Processamento:** Um *Relay* lê a tabela `outbox` e publica o evento `AltaMedicaRegistada` no **RabbitMQ**.
4.  **Reação:** Os módulos de `Higienização` (Serviços Gerais) e `Faturação` (Administrativo) consomem o evento e atualizam os seus estados automaticamente.

---

### 4. Estratégia de Segurança e Auditoria

*   **Audit Trail:** Toda alteração em dados sensíveis (prontuários, prescrições, aprovações financeiras) é capturada por *Interceptors* do Spring e persistida no **MongoDB Atlas** com `correlation_id`, `user_id` e `timestamp`.
*   **Segregação de Funções (SoD):** A arquitetura impede, via código, que o mesmo utilizador que solicita uma compra de alto valor seja o que a aprova, validando o perfil contra a matriz de permissões.
*   **Break-the-Glass:** Endpoint específico para emergências que, ao ser acionado, suspende temporariamente restrições de acesso, disparando um alerta prioritário para a Auditoria Interna.

---

### 5. Resumo da Estrutura de Deploy

*   **Containerização:** Docker Compose para ambiente de desenvolvimento; Kubernetes para produção.
*   **CI/CD:** GitHub Actions para testes unitários, integração e análise estática (SonarQube).
*   **Escalabilidade:** Backend *stateless* permite o escalonamento horizontal das instâncias Spring Boot conforme a carga de acessos do hospital.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do **Sistema de Gestão Hospitalar (HIS)** seguindo uma abordagem de **Monólito Modular**, garantindo a separação de domínios e a integridade transacional exigida.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura reflete os *Bounded Contexts* definidos, facilitando a extração futura para microsserviços.

```text
/src
  /modules
    /urgencia          # Triagem, Admissão, Fluxo de Manchester
    /ambulatorio       # Consultas, Agendamentos
    /internamento      # Gestão de Leitos, Bloco Operatório
    /mdt               # Laboratório, Imagiologia, Farmácia
    /administrativo    # RH, Financeiro, Compras, Logística
    /governacao        # Auditoria, Compliance, Dashboards
  /shared
    /infrastructure    # Database, Redis, RabbitMQ, Logger
    /security          # RBAC/ABAC, JWT, Auth
    /audit             # Interceptor de trilha de auditoria
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Semanas 1-3)
*   **Setup:** Configuração do NestJS/Fastify com TypeScript.
*   **Core:** Implementação do módulo de autenticação RBAC/ABAC.
*   **Audit Trail:** Criação do *decorator* de auditoria que intercepta todas as mutações de dados e regista no PostgreSQL.
*   **Infra:** Docker Compose com PostgreSQL (com particionamento) e Redis.

#### Fase 2: Ciclo Assistencial - Urgência e Internamento (Semanas 4-8)
*   **Máquinas de Estado:** Implementação das transições de estados (`AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
*   **Gestão de Leitos:** Lógica de bloqueio de leitos e integração com o módulo de higienização.
*   **Prescrição:** Validação de prescrição médica (bloqueio de administração sem prescrição válida).

#### Fase 3: Ciclo de Suporte - Logística e Financeiro (Semanas 9-12)
*   **Workflows:** Implementação das alçadas de aprovação (Regra de Negócio: quem solicita não aprova).
*   **Mensageria:** Configuração do RabbitMQ para notificações críticas (ex: rutura de stock, alertas de SLA).

#### Fase 4: Governação e BI (Semanas 13-14)
*   **Data Mart:** Configuração da réplica de leitura para o Apache Superset.
*   **Logs:** Centralização de logs estruturados (JSON) para monitorização via Grafana.

---

### 3. Responsabilidades por Perfil (Mapeamento Técnico)

| Perfil | Responsabilidade no Código |
| :--- | :--- |
| **Backend (Node.js)** | Implementação de *Services* (Regras de Negócio), *Guards* (RBAC) e *Interceptors* (Auditoria). |
| **Frontend (Angular)** | Formulários reativos, *State Management* (NgRx) e componentes de visualização de prioridade. |
| **DevOps** | Configuração de CI/CD (GitHub Actions), *Healthchecks* e estratégia de *Disaster Recovery* (WAL Archiving). |

---

### 4. Riscos Técnicos e Mitigação

1. **Concorrência em Leitos/Stocks:**
   * *Risco:* Dois utilizadores alocarem o mesmo leito ou consumirem o último item de stock simultaneamente.
   * *Mitigação:* Uso de **bloqueios otimistas (optimistic locking)** no PostgreSQL e transações ACID rigorosas.

2. **Performance em Consultas Complexas:**
   * *Risco:* Relatórios de gestão impactarem a performance do atendimento clínico.
   * *Mitigação:* Utilização de **Réplica de Leitura** para consultas pesadas (BI) e índices parciais no PostgreSQL.

3. **Integridade da Trilha de Auditoria:**
   * *Risco:* Manipulação de logs de auditoria por utilizadores privilegiados.
   * *Mitigação:* Logs armazenados em tabela imutável com permissões restritas (apenas *append*), com sincronização para armazenamento externo (WORM).

4. **Falha no "Break-the-Glass":**
   * *Risco:* Bloqueio de acesso em emergências.
   * *Mitigação:* Implementação de *override* de segurança com registo obrigatório de justificação, disparando alerta imediato para a Auditoria Interna.

---

### 5. Checklist de Verificação (Definition of Done)
- [ ] O módulo possui testes unitários e de integração (cobertura > 80%).
- [ ] A trilha de auditoria regista o `correlation_id` e o `perfil_ativo`.
- [ ] O fluxo de negócio respeita a máquina de estados definida.
- [ ] O endpoint está protegido por RBAC conforme a matriz de permissões.
- [ ] Logs estruturados em formato JSON estão a ser emitidos.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA) do Sistema de Gestão Hospitalar (HIS), apresento o plano de testes estruturado para garantir a integridade, conformidade e segurança dos fluxos críticos definidos.

---

### 1. Plano de Testes Unitários (Backend - Java/Spring Boot)
Focados na lógica de negócio isolada (serviços e máquinas de estado).

*   **Comandos de Execução:** `mvn test` (ou `gradle test`).
*   **Escopo:**
    *   **Máquinas de Estado:** Validar transições de estados (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
    *   **Regras de Negócio:** Validar cálculos de prioridade (Triagem de Manchester) e validação de prescrições.
    *   **RBAC:** Testar se as permissões de acesso negam operações indevidas (ex: Enfermeiro tentando realizar Alta Médica).
*   **Critérios de Conclusão:**
    *   Cobertura de código (Code Coverage) mínima de 80%.
    *   Zero falhas em testes de lógica de transição de estado.

### 2. Plano de Testes de Integração
Focados na comunicação entre módulos, persistência e mensageria.

*   **Comandos de Execução:** `mvn verify -Pintegration-tests`.
*   **Escopo:**
    *   **Persistência:** Validar transações ACID no PostgreSQL (ex: garantir que a baixa de stock e o registo de administração ocorram atomicamente).
    *   **Mensageria:** Verificar se o evento `AltaMedicaRegistada` dispara corretamente as notificações para `HigienizacaoLeito` via RabbitMQ.
    *   **Auditoria:** Confirmar se cada operação de escrita gera um registo na tabela de `Audit Trail` com os campos obrigatórios (`user_id`, `timestamp`, `ip`).
*   **Critérios de Conclusão:**
    *   Sucesso na comunicação entre serviços (Mock de APIs externas/HL7).
    *   Integridade dos dados após falha simulada na rede (verificação de *Transactional Outbox*).

### 3. Plano de Testes de Aceitação (Scrum Master)
Validação dos fluxos funcionais conforme os critérios de negócio.

*   **Comandos de Execução:** Execução de scripts via Cypress ou Selenium (`npm run test:e2e`).
*   **Escopo (Fluxos Críticos):**
    *   **Fluxo de Urgência:** Simular admissão, triagem, prescrição e desfecho.
    *   **Fluxo de Compras:** Validar a segregação de funções (SoD): o utilizador que solicita não pode ser o que aprova.
    *   **Break-the-Glass:** Simular acesso de emergência a prontuário restrito e verificar o disparo de alerta para auditoria.
*   **Critérios de Conclusão:**
    *   Cumprimento 100% dos fluxos definidos no documento de especificação funcional.
    *   Validação do Scrum Master de que as interfaces respeitam o código visual de prioridade e estados.

---

### 4. Checklist de Qualidade (Bug Reporting)
Antes de qualquer envio para produção, os seguintes itens devem ser verificados:

1.  **Segurança:** O token JWT contém as claims de `unidade_hospitalar` e `perfil_ativo`?
2.  **Auditoria:** A trilha de auditoria está a capturar o `correlation_id` para rastreio ponta a ponta?
3.  **Performance:** As queries de leitura pesadas estão a ser direcionadas para a réplica de leitura?
4.  **Usabilidade:** Os atalhos de teclado para receção e triagem estão funcionais conforme o requisito de baixa carga cognitiva?

**Nota:** Qualquer falha detetada nestes testes deve ser reportada no sistema de *Issue Tracking* (ex: Jira/GitHub Issues) com o nível de severidade (Crítico, Alto, Médio, Baixo) e o *stack trace* correspondente.

---
