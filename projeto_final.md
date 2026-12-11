# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** para o Sistema de Gestão Hospitalar (HIS). O foco desta sprint é garantir a base de autenticação, o fluxo clínico de urgência e a rastreabilidade, conforme as normas de segurança e integridade exigidas.

---

### Sprint 1: Fundação, Acesso e Fluxo de Urgência
**Objetivo:** Estabelecer a infraestrutura de autenticação (RBAC) e permitir o ciclo básico de um paciente na Urgência.

#### Histórias de Utilizador

**US01: Autenticação e Controlo de Acesso (RBAC)**
*   **Prioridade:** Alta
*   **Descrição:** Como utilizador, quero autenticar-me no sistema para que as minhas ações sejam registadas e o meu perfil de acesso (Médico, Enfermeiro, Administrativo) seja respeitado.
*   **Critérios de Aceitação:**
    *   Login com credenciais únicas (utilizador/password).
    *   O sistema bloqueia acesso a módulos não autorizados conforme a matriz RBAC.
    *   O sistema regista o `ID_Utilizador` e `Timestamp` em todas as ações de escrita.

**US02: Admissão de Paciente na Urgência**
*   **Prioridade:** Alta
*   **Descrição:** Como rececionista, quero admitir um paciente na urgência para iniciar o seu registo clínico.
*   **Critérios de Aceitação:**
    *   Possibilidade de registar paciente com dados completos ou como "Indocumentado" (ficha provisória).
    *   Geração automática de um número de episódio único.
    *   O estado do episódio é definido como `ADMITIDO`.

**US03: Triagem de Risco (Manchester)**
*   **Prioridade:** Alta
*   **Descrição:** Como enfermeiro, quero registar a triagem de risco para definir a prioridade de atendimento.
*   **Critérios de Aceitação:**
    *   Registo de sinais vitais e queixa principal.
    *   Classificação de risco (Cores/Níveis).
    *   O estado do episódio transita para `AGUARDANDO_MEDICO`.

**US04: Atendimento Médico e Prescrição**
*   **Prioridade:** Alta
*   **Descrição:** Como médico, quero registar a evolução clínica e prescrever medicação.
*   **Critérios de Aceitação:**
    *   Acesso ao histórico do episódio.
    *   Interface para prescrição de fármacos (com validação de campos obrigatórios).
    *   O sistema bloqueia a prescrição se o paciente não estiver em estado `EM_ATENDIMENTO`.

**US05: Trilha de Auditoria (Audit Trail)**
*   **Prioridade:** Alta
*   **Descrição:** Como auditor, quero consultar o histórico imutável de alterações em prontuários.
*   **Critérios de Aceitação:**
    *   Registo automático de `dados_anteriores` vs `dados_novos` em cada alteração.
    *   Impossibilidade de apagar registos da tabela de auditoria.

---

### Sprint 2: Logística e Gestão de Leitos
**Objetivo:** Implementar a gestão de recursos físicos e o fluxo de internamento.

#### Histórias de Utilizador

**US06: Gestão de Leitos e Higienização**
*   **Prioridade:** Média
*   **Descrição:** Como enfermeiro-chefe, quero gerir o estado dos leitos (Livre, Ocupado, Higienização).
*   **Critérios de Aceitação:**
    *   Bloqueio de alocação de leitos em estado `AGUARDANDO_HIGIENIZACAO`.
    *   Disparo de alerta automático para a equipa de limpeza após `ALTA_MEDICA`.

**US07: Requisição Interna de Stock**
*   **Prioridade:** Média
*   **Descrição:** Como enfermeiro-chefe, quero solicitar materiais ao armazém central.
*   **Critérios de Aceitação:**
    *   Criação de requisição com itens e quantidades.
    *   Fluxo de aprovação pela Direção Técnica se o stock estiver em rutura.

---

### Planeamento de Sprints (Resumo)

| Sprint | Foco | Duração Estimada |
| :--- | :--- | :--- |
| **Sprint 1** | Base técnica, RBAC, Admissão, Triagem e Prescrição | 3 semanas |
| **Sprint 2** | Gestão de Leitos, Higienização e Requisições de Stock | 3 semanas |

---

### Notas de Implementação (Scrum Master)
1.  **Segregação de Funções:** Em todas as histórias, garantir que o utilizador que prescreve (Médico) não é o mesmo que dispensa o fármaco (Farmacêutico/Enfermeiro).
2.  **Qualidade:** Todos os critérios de aceitação devem ser validados via testes de integração automatizados antes da conclusão da sprint.
3.  **Comunicação:** Reuniões diárias (Daily Scrum) focadas nos impedimentos técnicos de integração entre os módulos de Urgência e o Armazém.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo as diretrizes de arquitetura híbrida e modular.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java para o core transacional e a flexibilidade do PostgreSQL para a consistência clínica.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Banco de Dados Relacional (Core):** Supabase (PostgreSQL) – Gestão de prontuários, escalas, transações financeiras e estoque.
*   **Banco de Dados NoSQL/Logs:** MongoDB Atlas – Logs de auditoria, telemetria de dispositivos médicos e histórico de sinais vitais de alta frequência.
*   **Cache/Mensageria:** Redis (Sessões e Rate Limiting) + RabbitMQ (Eventos de domínio/Outbox).
*   **Frontend:** Angular 17+ (TypeScript) – Foco em formulários reativos e tipagem forte para prontuários.
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por **Bounded Contexts** (domínios), garantindo que a lógica de negócio de um setor não polua a de outro.

#### A. Camada de Apresentação (UI)
*   **Angular SPA:** Componentes desacoplados por módulo (Urgência, Internamento, Administrativo).
*   **Comunicação:** API RESTful protegida por JWT (RBAC/ABAC).

#### B. Camada de Aplicação (API Gateway / BFF)
*   **Spring Cloud Gateway:** Centraliza autenticação, roteamento e *rate limiting*.
*   **Segurança:** Integração com Spring Security para validação de perfis (RBAC) e *Break-the-Glass* (acesso de emergência).

#### C. Camada de Domínio (Core de Negócio)
*   **Módulos Independentes:**
    *   `ClinicalCore`: Gestão de pacientes, triagem e prescrições.
    *   `AdministrativeCore`: Gestão de compras, RH e financeiro.
    *   `LogisticsCore`: Gestão de stocks e farmácia.
*   **State Machines:** Implementadas via Spring Statemachine para garantir que um paciente só transite de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO` seguindo o protocolo.

#### D. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):** Tabelas relacionais com `Row Level Security` (RLS) para garantir que apenas utilizadores autorizados acedam a dados de pacientes específicos.
*   **MongoDB:** Armazenamento de documentos JSON para logs de auditoria imutáveis e telemetria de sensores (sinais vitais).

---

### 3. Limites e Regras de Integração

Para evitar o acoplamento excessivo, aplicamos as seguintes restrições:

1.  **Comunicação Assíncrona:** Módulos comunicam-se via **Eventos de Domínio**. Exemplo: Quando o módulo `Internamento` regista uma `AltaMedica`, publica um evento no RabbitMQ. O módulo `ServiçosGerais` consome este evento para disparar a tarefa de `HigienizacaoLeito`.
2.  **Segregação de Funções (SoD):** A camada de serviço valida a permissão do utilizador antes de qualquer operação. O `FinancialService` não tem acesso direto às tabelas de `ClinicalRecords`.
3.  **Audit Trail:** Qualquer alteração em dados sensíveis é interceptada por um *Aspect* (AOP) do Spring, que envia o log estruturado para o MongoDB, garantindo conformidade legal e rastreabilidade.
4.  **Data Mart Analítico:** Consultas pesadas de BI (Apache Superset) são direcionadas a uma réplica de leitura do PostgreSQL, isolando o tráfego transacional do tráfego analítico.

---

### 4. Checklist de Escalabilidade
*   [ ] **Stateless:** APIs não mantêm estado de sessão local (uso de Redis).
*   [ ] **Particionamento:** Tabelas de logs e sinais vitais particionadas por data no PostgreSQL.
*   [ ] **Observabilidade:** Logs centralizados com `correlation_id` para rastreio ponta a ponta entre módulos.
*   [ ] **Resiliência:** Implementação de *Circuit Breaker* (Resilience4j) em chamadas externas (ex: integração com laboratórios externos).

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza a construção do Sistema de Gestão Hospitalar (HIS) seguindo a arquitetura de **Monólito Modular** com foco em resiliência, auditoria e conformidade clínica.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura reflete a separação por domínios (*Bounded Contexts*) para garantir o desacoplamento lógico.

```text
/src
  /modules
    /urgencia        # Triagem, Admissão, Fluxo de Manchester
    /ambulatorio     # Agendamento, Consultas
    /internamento    # Gestão de Leitos, Bloco Operatório, UCI
    /mdt             # Laboratório, Imagiologia, Farmácia
    /administrativo  # RH, Compras, Financeiro, Logística
    /governanca      # Auditoria, Jurídico, Dashboards BI
  /shared
    /infrastructure  # RabbitMQ, Redis, PostgreSQL, Logging
    /security        # RBAC/ABAC, JWT, Audit Trail
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Configuração:** Setup de projeto (NestJS/TypeScript ou Spring Boot), Docker Compose e PostgreSQL.
*   **Segurança:** Implementação do middleware de **RBAC/ABAC** e o serviço de **Audit Trail Imutável** (interceptadores que capturam `user_id`, `action`, `old_value`, `new_value`).
*   **Infra:** Configuração do Redis para cache de sessões e permissões.

#### Fase 2: Ciclo Assistencial (Sprint 3-6)
*   **Módulo Urgência:** Implementação da Máquina de Estado do Paciente (`ADMITIDO` -> `TRIAGEM` -> `MEDICO`).
*   **Módulo Internamento:** Gestão de leitos (bloqueios de higienização e alocação).
*   **MDT:** Integração básica para pedidos de exames e dispensa de fármacos.

#### Fase 3: Ciclo de Suporte e Governança (Sprint 7-10)
*   **Workflows:** Implementação dos fluxos de aprovação (Requisições -> Validação Técnica -> Financeiro).
*   **BI/Analytics:** Configuração da réplica de leitura para o Apache Superset.
*   **Observabilidade:** Implementação de logs estruturados (JSON) e dashboards Prometheus/Grafana.

---

### 3. Responsabilidades por Domínio

| Módulo | Responsável Técnico | Regra de Negócio Crítica |
| :--- | :--- | :--- |
| **Assistencial** | Dev Backend (Clínico) | Bloqueio de alta sem sumário clínico. |
| **Financeiro/Logística** | Dev Backend (ERP) | Segregação de funções (SoD) na compra. |
| **Segurança/Audit** | Tech Lead / Arquiteto | Imutabilidade dos logs de auditoria. |
| **Infra/DevOps** | SysAdmin / SRE | Disponibilidade (Healthchecks e Backups). |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência na Alocação de Leitos:**
    *   *Risco:* Dois enfermeiros alocarem o mesmo leito simultaneamente.
    *   *Mitigação:* Uso de **Locking Otimista** (versão de registo) no PostgreSQL ou transações ACID rigorosas.
2.  **Sobrecarga do Banco Transacional:**
    *   *Risco:* Relatórios de BI lentificarem o atendimento clínico.
    *   *Mitigação:* Uso obrigatório de **Réplica de Leitura** para consultas analíticas.
3.  **Falha na Trilha de Auditoria:**
    *   *Risco:* Alteração de dados clínicos sem registo.
    *   *Mitigação:* Implementação de *Database Triggers* ou *Interceptors* de nível de aplicação que impedem o `UPDATE` sem o contexto de auditoria.
4.  **Indisponibilidade de Serviços Críticos:**
    *   *Risco:* Queda da rede afetar a triagem na urgência.
    *   *Mitigação:* Estratégia de *Graceful Degradation* e cache local (Redis) para dados essenciais de pacientes.

---

### 5. Critérios de Verificação (Definition of Done)
*   **Audit Trail:** Toda ação sensível gera um registo na tabela `audit_logs` com `correlation_id`.
*   **RBAC:** O acesso a endpoints de "Alta Médica" ou "Compra" é negado se o perfil do utilizador não estiver na matriz de permissões.
*   **Observabilidade:** Logs JSON estão a ser centralizados e métricas de latência estão visíveis no Grafana.
*   **Integridade:** Testes de integração cobrem as transições de estado (ex: não é possível passar de `AGUARDANDO_TRIAGEM` para `ALTA_MEDICA` sem passar pelo médico).

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como **QA (Garantia de Qualidade)**, apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade dos dados, conformidade com as regras de negócio (RBAC) e resiliência da arquitetura modular.

---

### 1. Plano de Testes Unitários (Nível de Componente)
**Objetivo:** Validar a lógica de negócio isolada (ex: Máquinas de Estado, cálculos de triagem, validações de input).

*   **Comandos de Execução:**
    *   `mvn test` (Java/Spring Boot) ou `npm run test:unit` (NestJS/Node).
*   **Critérios de Aceitação:**
    *   Cobertura de código mínima de 80% em classes de domínio.
    *   Validação de transições de estados (ex: `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO` deve falhar se não houver registo de sinais vitais).
    *   Cálculos de dosagem medicamentosa devem retornar erro para valores fora dos limites de segurança definidos.

### 2. Plano de Testes de Integração (Nível de Módulo)
**Objetivo:** Garantir que a comunicação entre módulos (ex: Urgência -> Farmácia -> Logística) e a persistência no PostgreSQL ocorram sem falhas.

*   **Comandos de Execução:**
    *   `mvn verify` (Spring Boot) ou `npm run test:e2e` (NestJS).
*   **Critérios de Aceitação:**
    *   **Transactional Outbox:** Verificar se o evento `AltaMedicaRegistada` persiste na tabela de eventos e é consumido pelo `RabbitMQ` para disparar a `HigienizacaoLeito`.
    *   **Consistência ACID:** Simular concorrência na alocação de leitos; o sistema deve impedir que dois pacientes ocupem a mesma cama simultaneamente.
    *   **RBAC/ABAC:** Tentar aceder a endpoints de `Direção Geral` com perfil `Enfermeiro` deve resultar em `HTTP 403 Forbidden`.

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o fluxo funcional cumpre as jornadas clínicas e administrativas descritas na especificação.

*   **Cenários de Aceitação (User Stories):**
    1.  **Fluxo de Urgência:** O sistema deve bloquear a "Alta Administrativa" se não existir um registo de "Alta Médica" ou "Óbito" no prontuário.
    2.  **Segregação de Funções (SoD):** O utilizador que solicita a compra de insumos não pode ser o mesmo que aprova o empenho financeiro.
    3.  **Break-the-Glass:** Em caso de emergência, o acesso a histórico clínico restrito deve gerar um log de auditoria imediato com `flag_emergencia: true` e notificar a Auditoria Interna.
*   **Critérios de Conclusão:**
    *   Todos os fluxos críticos (Admissão -> Triagem -> Prescrição -> Alta) devem ser concluídos sem erros de integridade.
    *   O `Audit Trail` deve conter todos os campos obrigatórios (`utilizador_id`, `acao`, `timestamp`, `ip_origem`) para cada alteração de estado.

### 4. Checklist de Reporte de Bugs
Qualquer falha detetada deve ser reportada com os seguintes metadados obrigatórios:
*   **Severidade:** (Crítica, Alta, Média, Baixa).
*   **Módulo:** (ex: Internamento, Farmácia, Financeiro).
*   **Passos para Reprodução:** Sequência exata de ações no sistema.
*   **Comportamento Esperado vs. Atual:** Descrição clara da divergência.
*   **Evidência:** Log estruturado (JSON) ou screenshot do erro (se interface).

---

**Nota de QA:** A execução destes testes deve ser integrada no pipeline de CI/CD (GitHub Actions). Nenhuma alteração de código será promovida para o ambiente de *Staging* sem a aprovação do relatório de cobertura de testes e a validação dos critérios de aceitação do Scrum Master.

---
