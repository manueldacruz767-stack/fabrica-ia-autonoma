# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da Versão 0.1 do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica (infraestrutura e segurança) e o ciclo assistencial básico (Admissão e Triagem), garantindo a integridade dos dados desde o primeiro dia.

---

### Sprint 1: Fundação, Segurança e Infraestrutura (Duração: 2 Semanas)
*Objetivo: Estabelecer o ambiente de desenvolvimento, a segurança base e a persistência.*

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US01 | Como Administrador, quero um sistema de autenticação RBAC para garantir que apenas utilizadores autorizados acedam ao sistema. | Alta | Login funcional; Permissões segregadas por perfil (Médico, Enfermeiro, Admin); Logout seguro. |
| US02 | Como Auditor, quero que todas as ações críticas sejam registadas numa trilha de auditoria imutável. | Alta | Registo automático de `user_id`, `timestamp`, `ação` e `IP` em todas as operações de escrita (Create/Update/Delete). |
| US03 | Como Desenvolvedor, quero uma estrutura de monólito modular com PostgreSQL configurado. | Alta | Estrutura de pastas por domínios; Migrações de base de dados automatizadas; Conexão com DB estabelecida. |

---

### Sprint 2: Ciclo Assistencial - Admissão e Triagem (Duração: 2 Semanas)
*Objetivo: Implementar o fluxo de entrada do paciente na Urgência.*

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US04 | Como Rececionista, quero admitir um paciente na Urgência para iniciar o seu registo clínico. | Alta | Criação de ficha de episódio; Suporte a "Paciente Desconhecido" (ficha provisória); Geração de número de episódio único. |
| US05 | Como Enfermeiro, quero realizar a Triagem de Manchester para definir a prioridade clínica. | Alta | Registo de sinais vitais; Seleção de cor de risco; Cálculo automático de prioridade na fila de espera. |
| US06 | Como Médico, quero visualizar a fila de espera da Urgência ordenada por prioridade (Triagem). | Alta | Dashboard de fila de espera; Ordenação por prioridade e tempo de espera; Filtro por estado (`AGUARDANDO_MEDICO`). |

---

### Sprint 3: Gestão de Recursos e Segurança Clínica (Duração: 2 Semanas)
*Objetivo: Garantir a segurança na administração de medicamentos e gestão de leitos.*

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US07 | Como Médico, quero prescrever medicação com validação de estado. | Média | Bloqueio de prescrição sem episódio ativo; Validação de campos obrigatórios (dose, via, frequência). |
| US08 | Como Enfermeiro, quero checar a administração de medicação prescrita. | Alta | Interface de "check" de medicação; Bloqueio de administração sem prescrição médica válida; Registo de hora de administração. |
| US09 | Como Enfermeiro-Chefe, quero gerir o estado dos leitos da enfermaria. | Média | Alteração de estados (`Livre`, `Ocupado`, `Higienização`); Bloqueio de alocação de leito em estado `Higienização`. |

---

### Notas de Implementação (Scrum Master)

1.  **Critérios de Aceitação:** Todos os critérios acima são verificáveis através de testes unitários ou testes de aceitação (BDD).
2.  **Qualidade:** A cada Sprint, a equipa deve garantir 80% de cobertura de testes unitários nas regras de negócio (Máquinas de Estado).
3.  **Comunicação:** As *Daily Stand-ups* serão utilizadas para identificar bloqueios nas integrações entre os módulos de Urgência e Internamento.
4.  **Observabilidade:** A partir da Sprint 1, os logs estruturados (JSON) devem ser implementados para permitir a futura integração com Prometheus/Grafana.

**Próximos Passos:**
*   Refinamento do Backlog para a Versão 0.2 (Módulos de MDT e Faturação).
*   Configuração do Pipeline de CI/CD (GitHub Actions) para garantir que cada *merge* valide a integridade do banco de dados.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente a stack recomendada.

---

### 1. Stack Tecnológica (Proporcional e Robusta)

Para garantir a manutenção preventiva e a análise crítica exigidas, a stack é composta por:

*   **Backend:** Java 21 + Spring Boot (Arquitetura Modular Monolith).
*   **Frontend:** Angular (TypeScript) para interfaces clínicas complexas.
*   **Banco Relacional (Dados Críticos):** **Supabase PostgreSQL** (ACID, JSONB para prontuários dinâmicos, particionamento para logs/sinais vitais).
*   **Banco NoSQL (Logs/Auditoria):** **MongoDB Atlas** (Armazenamento de trilhas de auditoria imutáveis e logs de telemetria).
*   **Cache/Filas:** Redis (Sessões, rate limiting, painéis de senha).
*   **Mensageria:** RabbitMQ (Comunicação assíncrona entre módulos).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura organiza-se em domínios desacoplados, garantindo que a falha em um módulo não comprometa o sistema central.

#### A. Camada de Apresentação (Frontend)
*   **Angular SPA:** Componentes reutilizáveis para prontuários, triagem e dashboards.
*   **Comunicação:** API Gateway (Nginx) para roteamento seguro e autenticação JWT.

#### B. Camada de Aplicação (Backend - Spring Boot)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, MDT, Administrativo, Governação).
*   **State Machines:** Implementação de máquinas de estado para fluxos clínicos (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
*   **Event-Driven:** Uso de *Domain Events* para disparar ações entre módulos (ex: `AltaMedicaRegistada` -> `HigienizacaoLeito`).

#### C. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):**
    *   Tabelas transacionais: Pacientes, Prescrições, Escalas, Estoque.
    *   Uso de **JSONB** para formulários clínicos variáveis por especialidade.
*   **MongoDB Atlas:**
    *   **Audit Trail:** Registo imutável de todas as ações sensíveis (`utilizador_id`, `acao`, `timestamp`, `ip`).
    *   Logs de observabilidade e telemetria de equipamentos médicos.

---

### 3. Limites de Componentes e Segurança

Para garantir a integridade e a segregação de funções (SoD):

1.  **Isolamento de Domínio:** Cada módulo possui o seu próprio esquema de banco de dados (quando possível) ou prefixo de tabela, evitando acoplamento direto entre o módulo Financeiro e o Clínico.
2.  **RBAC/ABAC:** Spring Security configurado com *Role-Based Access Control* e *Attribute-Based Access Control* para validar permissões de acesso a prontuários (ex: "Break-the-Glass" em emergências).
3.  **Transactional Outbox:** Garantia de que eventos (ex: notificação de alerta crítico) sejam disparados apenas se a transação no PostgreSQL for concluída com sucesso.
4.  **Segregação de Leitura/Escrita:** Consultas pesadas de BI são direcionadas para uma réplica de leitura do PostgreSQL, preservando a performance do atendimento clínico.

---

### 4. Checklist de Verificação da Arquitetura

*   [ ] **Consistência:** O PostgreSQL garante ACID para alocação de leitos e movimentação de medicamentos? **Sim.**
*   [ ] **Auditoria:** O MongoDB Atlas armazena a trilha de auditoria de forma segregada e imutável? **Sim.**
*   [ ] **Escalabilidade:** O backend é *stateless* e utiliza Redis para sessões? **Sim.**
*   [ ] **Manutenção:** A arquitetura permite extrair módulos para microsserviços no futuro? **Sim.**
*   [ ] **Segurança:** A segregação de funções (SoD) está implementada na camada de serviço? **Sim.**

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura do projeto deve garantir o isolamento por domínios (`Bounded Contexts`):

```text
/src
  /modules
    /urgencia          # Fluxo de Triagem e Atendimento
    /internamento      # Gestão de Leitos e Escalas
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

#### Fase 1: Fundação e Segurança (Sprint 0-2)
*   **Objetivo:** Estabelecer a base técnica, autenticação e trilha de auditoria.
*   **Ficheiros:** `auth.service.ts`, `audit.interceptor.ts`, `database.config.ts`.
*   **Responsabilidade:** Arquiteto de Software e Tech Lead.
*   **Risco:** Falha na implementação do RBAC granular.

#### Fase 2: Ciclo Assistencial (Core Clínico)
*   **Objetivo:** Implementar a jornada do paciente (Urgência e Internamento).
*   **Ficheiros:** `patient.entity.ts`, `triage.machine.ts`, `bed.management.service.ts`.
*   **Responsabilidade:** Desenvolvedores Backend (Node.js/NestJS).
*   **Risco:** Inconsistência na alocação de leitos (concorrência). *Mitigação:* Uso de transações ACID no PostgreSQL.

#### Fase 3: Logística e Suporte (ERP Hospitalar)
*   **Objetivo:** Fluxo de compras, aprovações e stock.
*   **Ficheiros:** `procurement.workflow.ts`, `inventory.service.ts`, `approval.engine.ts`.
*   **Responsabilidade:** Desenvolvedores Backend e Analistas de Negócio.
*   **Risco:** Violação da Segregação de Funções (SoD). *Mitigação:* Implementação de `Guard Clauses` baseadas no perfil do utilizador.

#### Fase 4: Observabilidade e BI
*   **Objetivo:** Monitorização proativa e relatórios gerenciais.
*   **Ficheiros:** `prometheus.metrics.ts`, `superset.config.yaml`, `log.json.formatter.ts`.
*   **Responsabilidade:** DevOps e Engenheiros de Dados.

---

### 3. Matriz de Responsabilidades Técnicas

| Módulo | Perfil de Acesso | Regra de Negócio Crítica |
| :--- | :--- | :--- |
| **Urgência** | Enfermeiro/Médico | Triagem de Manchester (Prioridade) |
| **Internamento** | Enfermeiro-Chefe | Bloqueio de leito "Em Higienização" |
| **Farmácia/MDT** | Farmacêutico/Técnico | Validação de prescrição médica |
| **Financeiro** | Diretor Adm/Fin | Alçada de aprovação (SoD) |
| **Auditoria** | Auditor Interno | Acesso leitura (Logs imutáveis) |

---

### 4. Riscos Técnicos e Mitigação

1.  **Risco de Performance (Consultas Pesadas):**
    *   *Mitigação:* Utilizar **Réplicas de Leitura** para relatórios (BI) e **Redis** para cache de catálogos (CID-10, tabelas de procedimentos).
2.  **Risco de Integridade de Dados (Concorrência):**
    *   *Mitigação:* Implementar **Máquinas de Estado** rigorosas para episódios clínicos e leitos, evitando transições inválidas (ex: `ALTA` sem `ALTA_ADMINISTRATIVA`).
3.  **Risco de Segurança (Acesso Indevido):**
    *   *Mitigação:* Implementar **Audit Trail** imutável em todos os *endpoints* de escrita. Qualquer alteração em dados clínicos deve registar o `correlation_id` e o `ip_origem`.
4.  **Risco de Indisponibilidade (Falha de Comunicação):**
    *   *Mitigação:* Uso de **Mensageria (RabbitMQ)** para eventos assíncronos (ex: `AltaMedicaRegistada` -> `HigienizacaoLeito`), garantindo que o sistema continue operacional mesmo se um módulo estiver lento.

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O log de auditoria regista `utilizador_id`, `acao` e `timestamp`?
*   [ ] O fluxo de aprovação financeira respeita a segregação de funções (SoD)?
*   [ ] O sistema impede a alocação de leitos não higienizados?
*   [ ] As métricas de latência estão a ser enviadas para o Prometheus?
*   [ ] Existe um mecanismo de "Break-the-Glass" para emergências clínicas?

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional e conformidade com os fluxos definidos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot / Node.js)
**Objetivo:** Validar a lógica de negócio isolada (regras de transição de estado e cálculos).

*   **Comandos/Cenários:**
    *   `test_state_machine_transition`: Validar se o estado de um episódio clínico não transita de `AGUARDANDO_TRIAGEM` diretamente para `ALTA_MEDICA` (deve falhar).
    *   `test_rbac_permission_check`: Validar se um utilizador com perfil `Médico` consegue aceder ao endpoint de `Prescrição` e se o perfil `Administrativo` recebe erro `403 Forbidden`.
    *   `test_stock_calculation`: Validar se a baixa de stock de medicamentos na Farmácia é matematicamente correta após uma administração.
*   **Critério de Conclusão:** 100% de cobertura nos serviços de domínio e 0 falhas em testes de lógica de negócio.

---

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos e a persistência de dados (PostgreSQL/RabbitMQ).

*   **Comandos/Cenários:**
    *   `test_event_driven_alta_medica`: Simular `AltaMedicaRegistada`. Verificar se o evento dispara automaticamente a atualização do estado do leito para `HIGIENIZACAO_TERMINAL` no módulo de Serviços Gerais.
    *   `test_transactional_outbox`: Simular falha de rede após gravação no banco. Verificar se a mensagem de notificação (ex: alerta de rutura de stock) é reenviada via RabbitMQ após a estabilização.
    *   `test_audit_trail_persistence`: Executar uma alteração de prescrição e verificar se a tabela de auditoria registou: `utilizador_id`, `timestamp`, `dados_anteriores` e `dados_novos`.
*   **Critério de Conclusão:** Sucesso na comunicação assíncrona entre módulos e integridade dos logs de auditoria no PostgreSQL.

---

### 3. Plano de Testes de Aceitação (UAT - Scrum Master)
**Objetivo:** Validar se o sistema cumpre os critérios de negócio definidos nas especificações.

*   **Cenários de Aceitação:**
    *   **Fluxo de Emergência (Break-the-Glass):** O sistema deve permitir acesso a prontuário restrito mediante justificação obrigatória e disparar alerta imediato para a Auditoria Interna.
    *   **Segregação de Funções (SoD):** O utilizador que solicita a compra não deve ter permissão para aprovar o empenho financeiro.
    *   **Bloqueio de Fluxo:** O sistema deve impedir a alocação de um paciente num leito com estado `AGUARDANDO_HIGIENIZACAO`.
*   **Critério de Conclusão:** Aprovação formal do Scrum Master em todos os fluxos críticos (Urgência, Internamento e Compras).

---

### 4. Estratégia de Reporte de Bugs
Qualquer falha detetada durante a execução dos testes deve ser reportada seguindo o padrão:

1.  **ID do Bug:** [HIS-XXX]
2.  **Severidade:** (Crítica, Alta, Média, Baixa)
3.  **Passos para Reprodução:** (Comandos ou ações UI)
4.  **Resultado Esperado:** (Conforme especificação)
5.  **Resultado Obtido:** (Comportamento real)
6.  **Evidência:** (Log JSON ou Print de erro)

---

### 5. Checklist de Qualidade (QA Gate)
Antes de qualquer *deploy* para ambiente de produção, o sistema deve passar por:
*   [ ] **Análise Estática:** SonarQube (ou similar) sem vulnerabilidades críticas.
*   [ ] **Testes de Carga:** Simulação de 100 acessos simultâneos ao módulo de Urgência sem latência superior a 200ms.
*   [ ] **Auditoria:** Verificação de que todos os acessos sensíveis geraram registo na tabela de auditoria.
*   [ ] **Validação de RBAC:** Teste cego de permissões para garantir que nenhum perfil acede a dados de outro domínio (ex: RH não acede a Prontuários).

---
