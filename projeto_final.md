# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como **Scrum Master**, analisei a documentação técnica e funcional do Sistema de Gestão Hospitalar (HIS) para definir o backlog da **Versão 0.1 (MVP)**. O foco desta versão é garantir a espinha dorsal: **Admissão, Triagem, Prontuário Eletrónico e Segurança (RBAC/Auditoria)**.

---

### Sprint 1: Fundação, Segurança e Admissão (Duração: 2 semanas)
*Objetivo: Estabelecer a infraestrutura base, autenticação e o fluxo de entrada do paciente.*

1. **US01 - Autenticação e RBAC (Alta)**
   - **História:** Como administrador de sistema, quero configurar perfis (Médico, Enfermeiro, Rececionista) para garantir que cada utilizador aceda apenas às funcionalidades da sua função.
   - **Critérios de Aceitação:**
     - Login via JWT com expiração.
     - Bloqueio de acesso a rotas não autorizadas (ex: Médico não acede ao módulo Financeiro).
     - Logs de tentativa de acesso negado.

2. **US02 - Registo de Paciente (Alta)**
   - **História:** Como rececionista, quero registar um novo paciente (ou paciente desconhecido) para iniciar o ciclo assistencial.
   - **Critérios de Aceitação:**
     - Formulário de admissão com campos obrigatórios (Nome, ID/Documento, Data Nascimento).
     - Funcionalidade "Paciente Desconhecido" para casos de emergência.
     - Geração de ID único de paciente.

3. **US03 - Abertura de Episódio de Urgência (Alta)**
   - **História:** Como rececionista, quero abrir um episódio de urgência para um paciente admitido.
   - **Critérios de Aceitação:**
     - O sistema cria um registo de episódio com estado `ADMITIDO`.
     - Validação de que um paciente não pode ter dois episódios de urgência ativos simultaneamente.

---

### Sprint 2: Fluxo Clínico e Triagem (Duração: 2 semanas)
*Objetivo: Implementar a jornada do paciente na urgência e a triagem de enfermagem.*

4. **US04 - Triagem de Enfermagem (Alta)**
   - **História:** Como enfermeiro, quero registar os sinais vitais e a queixa principal para classificar o risco do paciente.
   - **Critérios de Aceitação:**
     - Interface para input de sinais vitais (PA, FC, Temp, SatO2).
     - Seleção de nível de risco (Manchester).
     - Mudança automática do estado do episódio para `AGUARDANDO_MEDICO`.

5. **US05 - Prontuário Eletrónico - Evolução Médica (Alta)**
   - **História:** Como médico, quero registar a anamnese e evolução clínica do paciente.
   - **Critérios de Aceitação:**
     - Campo de texto para evolução.
     - Registo de data, hora e ID do médico automaticamente.
     - Imutabilidade do registo após assinatura digital.

---

### Sprint 3: Prescrição e Auditoria (Duração: 2 semanas)
*Objetivo: Garantir a segurança clínica através de prescrições e rastreabilidade.*

6. **US06 - Prescrição Médica (Alta)**
   - **História:** Como médico, quero prescrever medicação para um paciente em observação.
   - **Critérios de Aceitação:**
     - Seleção de fármaco, dosagem e via de administração.
     - Validação: O sistema impede prescrição sem episódio ativo.
     - Estado da prescrição: `PENDENTE_ADMINISTRACAO`.

7. **US07 - Trilha de Auditoria (Audit Trail) (Média)**
   - **História:** Como auditor, quero consultar o histórico de alterações de um prontuário para garantir a conformidade.
   - **Critérios de Aceitação:**
     - Registo automático de `quem`, `quando` e `o que` foi alterado.
     - Tabela de auditoria imutável no PostgreSQL.

---

### Resumo do Backlog (Priorização)

| ID | História | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| US01 | Autenticação e RBAC | Crítica | 1 |
| US02 | Registo de Paciente | Crítica | 1 |
| US03 | Abertura Episódio Urgência | Crítica | 1 |
| US04 | Triagem de Enfermagem | Alta | 2 |
| US05 | Evolução Médica | Alta | 2 |
| US06 | Prescrição Médica | Alta | 3 |
| US07 | Trilha de Auditoria | Alta | 3 |

---

### Notas do Scrum Master:
* **Critérios de Aceitação:** Todos os itens acima devem ser validados através de testes automatizados (Unitários e de Integração) antes da marcação como "Done".
* **Comunicação:** Reuniões diárias (Daily) focadas em impedimentos técnicos (ex: integração com o PostgreSQL ou configuração do Spring Security).
* **Qualidade:** A arquitetura modular (Monólito Modular) deve ser respeitada desde a Sprint 1 para evitar acoplamento entre os domínios de `Admissão` e `Clínico`.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente as diretrizes estabelecidas.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade de persistência híbrida.

*   **Backend:** Java 21 + Spring Boot (Arquitetura Modular Monolith).
*   **Frontend:** Angular (TypeScript) para interfaces complexas e formulários clínicos.
*   **Banco de Dados Relacional (Core):** **Supabase (PostgreSQL)** para garantir ACID, integridade referencial e auditoria.
*   **Banco de Dados NoSQL (Logs/Logs Clínicos):** **MongoDB Atlas** para logs de auditoria imutáveis, telemetria e dados não estruturados (ex: resultados de exames JSON).
*   **Cache e Mensageria:** Redis (Sessões/Rate Limiting) + RabbitMQ (Eventos de domínio/Outbox).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada para garantir que os domínios (Urgência, Internamento, Administrativo) sejam independentes, mas integrados via eventos.

#### A. Camada de Apresentação (Frontend)
*   **Angular:** Componentes reutilizáveis, formulários reativos para prontuários e *state management* via NgRx para fluxos clínicos.
*   **Comunicação:** API Gateway (Nginx) roteando requisições para o backend.

#### B. Camada de Aplicação (Backend - Módulos)
*   **Bounded Contexts:** Cada módulo (Urgência, Internamento, Financeiro, RH) possui o seu próprio pacote, evitando acoplamento excessivo.
*   **Máquinas de Estado:** Implementadas via Spring State Machine para garantir que um paciente só transite entre estados clínicos válidos (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).

#### C. Camada de Persistência (Híbrida)
*   **Supabase (PostgreSQL):** Armazena dados transacionais críticos (Escalas, Prescrições, Movimentação de Leitos, Dados de Pacientes).
*   **MongoDB Atlas:** Armazena trilhas de auditoria, logs de sistema e documentos clínicos semiestruturados (JSON) que não exigem joins complexos.

---

### 3. Limites e Regras de Segurança (RBAC/ABAC)

Para garantir a integridade e conformidade:

1.  **Segregação de Funções (SoD):** A camada de serviço valida o `user_id` e `role` em cada transação. O módulo de compras não possui permissão de escrita no módulo clínico.
2.  **Trilha de Auditoria:** Qualquer alteração em dados sensíveis (prescrições, movimentos financeiros) dispara um evento assíncrono para o MongoDB, registando o estado anterior, novo estado, autor do comando e IP.
3.  **Break-the-Glass:** Endpoint específico que permite acesso emergencial, registando o evento como "Acesso Excecional" com notificação imediata para a Auditoria Interna.

---

### 4. Fluxo de Comunicação (Event-Driven)

Para evitar que um módulo bloqueie outro:

*   **Exemplo de Evento:** `AltaMedicaRegistada`
    1.  **Módulo Clínico:** Publica evento no RabbitMQ.
    2.  **Módulo de Limpeza:** Consome o evento e cria uma tarefa de "Higienização de Leito".
    3.  **Módulo Administrativo:** Consome o evento para processar a "Alta Administrativa" e libertar o leito no sistema de gestão.

---

### 5. Checklist de Escalabilidade e Manutenção
*   **Stateless:** O backend não armazena sessões localmente (utiliza JWT + Redis).
*   **Particionamento:** Tabelas de auditoria e sinais vitais no PostgreSQL são particionadas por data.
*   **Healthchecks:** Endpoints de monitorização integrados ao Prometheus para alertas proativos de falhas em serviços críticos (ex: Farmácia ou Bloco Operatório).

Esta arquitetura garante que o hospital possa crescer de forma modular, mantendo a consistência dos dados clínicos e a segurança exigida pelo setor público.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) numa abordagem de **Monólito Modular**, garantindo a separação de domínios e a integridade exigida num ambiente público.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura reflete a separação por contextos delimitados (*Bounded Contexts*):

```text
/src
  /modules
    /urgencia         # Triagem, Admissão, Fluxo de Manchester
    /internamento     # Gestão de Leitos, Prescrição, Bloco Operatório
    /mdt              # Laboratório, Imagiologia, Farmácia
    /administrativo   # RH, Financeiro, Compras, Logística
    /governacao       # Auditoria, Compliance, Dashboards
  /shared             # Kernel: Auth (RBAC), EventBus, Logger, AuditTrail
  /infrastructure     # Configuração DB, Redis, RabbitMQ, CI/CD
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
* **Objetivo:** Estabelecer a infraestrutura de autenticação, auditoria e mensageria.
* **Tarefas:**
    1. Configurar PostgreSQL com suporte a `JSONB` e `Audit Trail` (triggers de tabela).
    2. Implementar o serviço de `Auth` (RBAC/ABAC) com Redis para cache de permissões.
    3. Configurar o `EventBus` (RabbitMQ) para comunicação assíncrona entre módulos.
* **Risco:** Falha na trilha de auditoria (implicaria incumprimento legal).

#### Fase 2: Ciclo Assistencial (Urgência e Internamento)
* **Objetivo:** Permitir o fluxo de paciente desde a admissão até à alta.
* **Tarefas:**
    1. Implementar a **Máquina de Estado** para o fluxo de triagem e leitos.
    2. Desenvolver o prontuário eletrónico com versionamento de prescrições.
    3. Criar o serviço de `Higienização de Leitos` (disparado pelo evento `AltaMedica`).
* **Risco:** Concorrência na alocação de leitos (mitigação: *Pessimistic Locking* no PostgreSQL).

#### Fase 3: Suporte e Gestão (ERP Hospitalar)
* **Objetivo:** Automatizar o fluxo de compras e gestão de stocks.
* **Tarefas:**
    1. Implementar o *Workflow* de aprovação de compras com segregação de funções (SoD).
    2. Integrar o módulo de farmácia com o ciclo de prescrição médica.
* **Risco:** Rutura de stock crítico (mitigação: alertas proativos via Prometheus/Grafana).

---

### 3. Matriz de Responsabilidades (Squads)

| Módulo | Responsabilidade Principal | Tecnologia Chave |
| :--- | :--- | :--- |
| **Core/Shared** | Arquitetura, Segurança, Auditoria | Node.js/TS, Redis, JWT |
| **Assistencial** | Fluxos Clínicos, Triagem, Prontuário | NestJS, PostgreSQL |
| **Logística/Adm** | Compras, RH, Stocks, Financeiro | NestJS, RabbitMQ |
| **Governação/BI** | Auditoria, Relatórios, Dashboards | Superset, PostgreSQL (Replica) |

---

### 4. Riscos Técnicos e Mitigação

1. **Integridade Transacional:**
   * *Risco:* Inconsistência entre stock de farmácia e prescrição médica.
   * *Mitigação:* Utilizar o padrão **Transactional Outbox** para garantir que a baixa de stock e o registo da prescrição ocorram atomicamente.
2. **Performance em Consultas Complexas:**
   * *Risco:* Relatórios de gestão impactarem o atendimento clínico.
   * *Mitigação:* Utilizar uma **Réplica de Leitura** do PostgreSQL para o módulo de BI/Relatórios.
3. **Disponibilidade (Break-the-Glass):**
   * *Risco:* Bloqueio de acesso em emergências por regras de RBAC.
   * *Mitigação:* Implementar um fluxo de exceção auditado que permite acesso temporário, disparando notificação imediata para a Auditoria Interna.

---

### 5. Critérios de Verificação (Definition of Done)
* **Código:** Cobertura de testes unitários > 80% e análise estática (SonarQube) sem vulnerabilidades críticas.
* **Auditoria:** Cada ação de escrita no banco deve conter `user_id`, `timestamp` e `correlation_id` (rastreabilidade ponta a ponta).
* **Infraestrutura:** Healthchecks configurados para todos os serviços (API, DB, Redis, RabbitMQ) com alertas proativos no Grafana.
* **Segurança:** Segregação de funções validada (o utilizador que solicita a compra não pode aprovar o pagamento).

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade com o RBAC e estabilidade dos fluxos clínicos.

---

### 1. Plano de Testes Unitários (Backend - Java/Spring Boot)
**Objetivo:** Validar a lógica de negócio isolada, especialmente máquinas de estado e regras de cálculo.

*   **Comandos/Escopo:**
    *   `mvn test`: Executar testes JUnit 5 com Mockito.
    *   **Cenários Críticos:**
        *   `StateTransitionTest`: Validar se uma transição de estado (ex: `INTERNADO` -> `ALTA_MEDICA`) é permitida apenas por perfis autorizados.
        *   `PrescriptionValidationTest`: Verificar se o sistema bloqueia prescrições com dosagens fora dos limites de segurança.
        *   `AuditTrailTest`: Garantir que cada alteração de entidade gera um registo na tabela de auditoria com os dados `antes/depois`.
*   **Critério de Conclusão:** Cobertura de código mínima de 85% e 100% de sucesso nos testes de lógica de transição de estados.

---

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos, persistência no PostgreSQL e mensageria (RabbitMQ).

*   **Comandos/Escopo:**
    *   `mvn verify`: Executar testes de integração com Testcontainers (PostgreSQL/RabbitMQ).
    *   **Cenários Críticos:**
        *   `InventoryIntegrationTest`: Validar se a baixa de um medicamento na `Farmácia` dispara o evento de atualização de stock no `Armazém Central`.
        *   `RBACAccessTest`: Validar se um utilizador com perfil `Médico` recebe erro 403 ao tentar aceder ao módulo de `Finanças/Compras`.
        *   `OutboxPatternTest`: Confirmar que, em caso de falha no RabbitMQ, o evento permanece na tabela `outbox` do PostgreSQL para reprocessamento.
*   **Critério de Conclusão:** Sucesso na comunicação entre módulos desacoplados e integridade dos dados após rollback de transações distribuídas.

---

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os critérios de negócio definidos nas especificações funcionais.

*   **Cenários de Aceitação (UAT):**
    *   **Fluxo de Emergência (Break-the-Glass):** O sistema deve permitir acesso a prontuário restrito mediante justificação, disparando um alerta imediato para a `Auditoria Interna`.
    *   **Segregação de Funções (SoD):** O utilizador que solicita a compra não deve ter permissão para aprovar o empenho financeiro.
    *   **Ciclo de Higienização:** O sistema deve impedir a alocação de um paciente num leito cujo estado seja `AGUARDANDO_HIGIENIZACAO`.
*   **Critério de Conclusão:** Aprovação formal do Scrum Master em todos os fluxos descritos na "Matriz Consolidada de Permissões" (Documento: `especifica_o_funcional...md`).

---

### 4. Reporte de Bugs e Falhas
Qualquer falha detetada durante a execução dos testes deve ser reportada seguindo o padrão abaixo:

1.  **ID do Bug:** [HIS-XXX]
2.  **Severidade:** (Crítica/Alta/Média/Baixa)
3.  **Descrição:** O que ocorreu vs. O que era esperado.
4.  **Passos para Reprodução:** Comandos/ações exatas.
5.  **Evidência:** Log JSON estruturado ou *screenshot* da interface.
6.  **Status:** (Aberto/Em Correção/Pronto para Re-teste).

---

### 5. Critérios de Qualidade para Produção
O sistema só será considerado apto para produção se:
1.  **Zero bugs críticos** em fluxos assistenciais (Urgência/Internamento).
2.  **Trilha de auditoria** validada em 100% das operações de escrita.
3.  **Performance:** Latência de API < 200ms para operações de triagem/prescrição.
4.  **Segurança:** Testes de penetração (OWASP) confirmando a inexistência de acesso indevido a dados de pacientes por perfis não autorizados.

---
