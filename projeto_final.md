# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** para o Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a base de autenticação, o fluxo de admissão de pacientes e a segurança transacional.

---

### Sprint 1: Infraestrutura Base e Identidade (Duração: 2 semanas)
**Objetivo:** Estabelecer o ambiente, segurança e gestão de utilizadores.

*   **US01 - Autenticação e RBAC (Controlo de Acesso):** Como administrador de sistema, quero definir perfis de utilizadores (Médico, Enfermeiro, Administrativo) para garantir que cada um aceda apenas aos dados da sua função.
    *   **Critérios de Aceitação:** Login funcional; sistema bloqueia acesso a módulos não autorizados; logs de auditoria registam cada tentativa de login.
*   **US02 - Gestão de Unidades Organizacionais:** Como administrador, quero cadastrar a estrutura hierárquica (Departamentos/Serviços) para mapear a organização hospitalar.
    *   **Critérios de Aceitação:** CRUD de unidades; hierarquia visualizada; associação de utilizadores a unidades específicas.

### Sprint 2: Admissão e Triagem (Duração: 2 semanas)
**Objetivo:** Permitir a entrada de pacientes e a classificação de risco.

*   **US03 - Admissão de Paciente (Urgência):** Como rececionista, quero registar um novo paciente (ou paciente desconhecido) para iniciar o episódio clínico.
    *   **Critérios de Aceitação:** Criação de ficha provisória; validação de campos obrigatórios; geração de `ID_Paciente` único.
*   **US04 - Triagem de Risco (Manchester):** Como enfermeiro, quero registar sinais vitais e classificar o risco do paciente para definir a prioridade de atendimento.
    *   **Critérios de Aceitação:** Registo de sinais vitais; seleção de cor de triagem; alteração do estado do episódio para `AGUARDANDO_MEDICO`.

### Sprint 3: Fluxo Clínico e Prescrição (Duração: 2 semanas)
**Objetivo:** Atendimento médico e integridade da prescrição.

*   **US05 - Atendimento Médico e Prescrição:** Como médico, quero registar a evolução clínica e prescrever medicação para o paciente.
    *   **Critérios de Aceitação:** Registo de anamnese; prescrição vinculada ao episódio; bloqueio de prescrição sem identificação do médico (assinatura digital).
*   **US06 - Administração de Medicação:** Como enfermeiro, quero visualizar as prescrições ativas e registar a administração de fármacos.
    *   **Critérios de Aceitação:** Sistema impede administração sem prescrição válida; registo de `timestamp` e `ID_Enfermeiro` na administração.

### Sprint 4: Gestão de Leitos e Alta (Duração: 2 semanas)
**Objetivo:** Gestão de internamento e encerramento de episódios.

*   **US07 - Gestão de Leitos:** Como enfermeiro-chefe, quero alocar pacientes a leitos e alterar o estado do leito (Livre, Ocupado, Higienização).
    *   **Critérios de Aceitação:** Bloqueio de alocação em leitos com estado `AGUARDANDO_HIGIENIZACAO`; atualização automática de estado após alta.
*   **US08 - Alta Médica e Administrativa:** Como médico/administrativo, quero registar a alta para encerrar o ciclo assistencial.
    *   **Critérios de Aceitação:** Sistema exige `Alta Médica` antes da `Alta Administrativa`; geração de resumo de alta.

---

### Resumo do Backlog (Priorização)

| Prioridade | ID | História de Utilizador | Sprint |
| :--- | :--- | :--- | :--- |
| **Alta** | US01 | Autenticação e RBAC | 1 |
| **Alta** | US03 | Admissão de Paciente | 2 |
| **Alta** | US04 | Triagem de Risco | 2 |
| **Média** | US05 | Atendimento e Prescrição | 3 |
| **Média** | US06 | Administração de Medicação | 3 |
| **Baixa** | US07 | Gestão de Leitos | 4 |
| **Baixa** | US08 | Alta Médica e Administrativa | 4 |

---

### Notas de Implementação (Scrum Master)
1.  **Critérios de Aceitação Transversais:** Todas as histórias devem incluir o registo na **Trilha de Auditoria** (Audit Trail) conforme definido na arquitetura.
2.  **Qualidade:** A cada Sprint, a equipa deve validar a conformidade com a **Segregação de Funções (SoD)**; nenhum utilizador deve conseguir realizar ações de prescrição e dispensação simultaneamente.
3.  **Comunicação:** As *Daily Scrum* focarão nos bloqueios de integração entre os módulos de Enfermagem e Farmácia/Logística.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do Frontend moderno, garantindo escalabilidade e facilidade de manutenção.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) – ideal para formulários complexos e tipagem forte.
*   **Persistência (Relacional):** **Supabase (PostgreSQL)** – Gestão de dados transacionais, auditoria e integridade ACID.
*   **Persistência (NoSQL/Logs):** **MongoDB Atlas** – Armazenamento de logs de auditoria imutáveis, telemetria e documentos clínicos não estruturados.
*   **Cache/Filas:** Redis (Sessões e Painéis em tempo real) + RabbitMQ (Mensageria assíncrona entre módulos).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por **Bounded Contexts** (Domínios), garantindo que a lógica de um módulo não contamine o outro.

#### A. Camada de Apresentação (Frontend)
*   **Interface:** SPA (Single Page Application) com Angular.
*   **Componentização:** Componentes reutilizáveis para prontuários, tabelas de triagem e dashboards de gestão.
*   **Segurança:** JWT (JSON Web Tokens) com RBAC (Role-Based Access Control) injetado via *Route Guards*.

#### B. Camada de Aplicação (Backend - Spring Boot)
*   **API Gateway/Controller:** Ponto de entrada único com validação de segurança.
*   **Service Layer:** Onde residem as **Máquinas de Estado** (ex: transições de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO`).
*   **Event Publisher:** Dispara eventos de domínio (ex: `AltaMedicaRegistada`) para o RabbitMQ, desacoplando o core clínico dos serviços de suporte (Limpeza, Faturação).

#### C. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):** Tabelas transacionais (`Pacientes`, `Episodios`, `Prescricoes`, `Stock`). Uso intensivo de *Row Level Security* (RLS) para garantir que apenas o setor autorizado aceda aos dados.
*   **MongoDB Atlas:** Coleção de `AuditLogs` (toda ação no sistema é um documento imutável) e `DocumentosClinicos` (JSONs dinâmicos de exames).

---

### 3. Limites e Regras de Segurança (SoD)

Para cumprir a **Segregação de Funções (SoD)** e a **Trilha de Auditoria**, aplicamos os seguintes limites:

1.  **Isolamento de Domínio:** O módulo de `Compras/Financeiro` não tem acesso direto às tabelas de `Prontuário Clínico`. A comunicação ocorre apenas via eventos assíncronos.
2.  **Trilha de Auditoria (Audit Trail):** Qualquer alteração em dados sensíveis (prescrições, movimentos de stock, escalas) dispara um *Interceptor* que grava o estado anterior/novo no MongoDB, garantindo conformidade legal.
3.  **Break-the-Glass:** Implementado como um *Decorator* de segurança no serviço de acesso a dados. Se um médico aceder a um registo fora da sua ala, o sistema exige uma justificativa textual que é enviada diretamente para a `Auditoria Interna`.
4.  **Consistência:** O uso de transações distribuídas (ou padrão *Outbox* com RabbitMQ) garante que, se um medicamento for prescrito, a baixa no stock da farmácia seja garantida, evitando inconsistências.

---

### 4. Resumo da Estrutura de Comunicação

| Fluxo | Mecanismo | Objetivo |
| :--- | :--- | :--- |
| **Comando Clínico** | API REST (Síncrono) | Garantir resposta imediata na triagem/prescrição. |
| **Notificações/Alertas** | RabbitMQ (Assíncrono) | Avisar enfermagem/limpeza sobre mudanças de estado. |
| **Logs de Auditoria** | MongoDB (Assíncrono) | Rastreabilidade total sem impactar a performance do banco principal. |
| **Dashboard BI** | Réplica de Leitura (Postgres) | Consultas analíticas sem travar o sistema operacional. |

Esta arquitetura garante que o sistema hospitalar seja **previsível, auditável e altamente disponível**, respeitando as hierarquias e as necessidades críticas de um ambiente público.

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
    /urgencia          # Fluxo de Triagem e Atendimento Agudo
    /ambulatorio       # Consultas Externas e Agendamentos
    /internamento      # Gestão de Leitos, Bloco e UCI
    /mdt               # Laboratório, Imagiologia e Farmácia
    /administrativo    # RH, Compras, Finanças e Logística
    /governacao        # Auditoria, Jurídico e BI
  /shared
    /infrastructure    # Database, Redis, RabbitMQ, Logger
    /security          # RBAC/ABAC, JWT, Audit Trail
    /utils             # Máquinas de Estado, Validações
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
*   **Objetivo:** Estabelecer a infraestrutura de autenticação e auditoria imutável.
*   **Tarefas:**
    *   Configuração do PostgreSQL com *Row Level Security* (RLS) para isolamento por unidade hospitalar.
    *   Implementação do middleware de **Audit Trail**: Intercetor que regista toda a mutação de dados (`user_id`, `action`, `payload_diff`).
    *   Setup do Redis para gestão de sessões e *rate limiting*.

#### Fase 2: Ciclo Assistencial (Core Clínico)
*   **Objetivo:** Implementar a jornada do paciente (Urgência e Internamento).
*   **Tarefas:**
    *   Desenvolvimento da **Máquina de Estado** para episódios clínicos (`ADMITIDO` -> `TRIAGEM` -> `ALTA`).
    *   Módulo de Prescrição Médica com validação de interações (integração com MDT).
    *   Gestão de Leitos com bloqueio de estado (ex: `AGUARDANDO_HIGIENIZACAO`).

#### Fase 3: Ciclo Administrativo e Logístico (Suporte)
*   **Objetivo:** Garantir a conformidade financeira e gestão de stocks.
*   **Tarefas:**
    *   Workflow de aprovação de compras (Alçadas de aprovação).
    *   Segregação de Funções (SoD): Impedir que o solicitante de stock seja o aprovador financeiro.
    *   Integração com o módulo de Manutenção Preventiva (Engenharia Clínica).

#### Fase 4: Observabilidade e BI
*   **Objetivo:** Garantir a saúde do sistema e suporte à decisão.
*   **Tarefas:**
    *   Configuração de logs estruturados (JSON) com `correlation_id`.
    *   Dashboards no Apache Superset para KPIs (Tempo de espera, Taxa de ocupação).

---

### 3. Responsabilidades por Módulo

| Módulo | Responsabilidade Técnica | Regra Crítica |
| :--- | :--- | :--- |
| **Segurança** | Implementação de RBAC/ABAC | *Break-the-Glass* (acesso emergencial com auditoria). |
| **Clínico** | Máquinas de Estado | Bloqueio de alta sem sumário clínico. |
| **Financeiro** | Workflow de Aprovação | Parecer jurídico obrigatório em compras de alto valor. |
| **Logística** | Gestão de Stocks | Baixa automática de fármacos na dispensa. |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência na Alocação de Leitos:**
    *   *Risco:* Dois utilizadores alocarem o mesmo leito simultaneamente.
    *   *Mitigação:* Uso de transações ACID no PostgreSQL com *pessimistic locking* (`SELECT FOR UPDATE`).
2.  **Integridade da Trilha de Auditoria:**
    *   *Risco:* Manipulação de logs por utilizadores privilegiados.
    *   *Mitigação:* Logs armazenados em tabela imutável com *trigger* de banco de dados e envio assíncrono para servidor de logs externo (WORM).
3.  **Latência em Consultas Complexas:**
    *   *Risco:* Relatórios de BI impactarem a performance do atendimento.
    *   *Mitigação:* Utilização de **Réplica de Leitura** (Read Replica) para consultas analíticas e relatórios.
4.  **Falha na Mensageria:**
    *   *Risco:* Perda de eventos críticos (ex: Alerta de UCI).
    *   *Mitigação:* Implementação do padrão **Transactional Outbox** para garantir que o evento só seja enviado se a transação no banco for confirmada.

---

### 5. Verificação de Conformidade
*   **Unitários:** Testes de transição de estados (Máquinas de Estado).
*   **Integração:** Testes de fluxo de aprovação (SoD).
*   **Segurança:** Testes de penetração focados em escalada de privilégios (RBAC).

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela **Garantia de Qualidade (QA)**, apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), desenhado para garantir a integridade dos dados, a conformidade com as regras de negócio (RBAC) e a resiliência do sistema.

---

### 1. Plano de Testes Unitários (Nível de Componente)
Foco: Validar a lógica de negócio isolada (serviços, entidades e máquinas de estado).

*   **Comandos/Ações:**
    *   Executar `mvn test` (Java/Spring) ou `npm test` (Node/NestJS).
    *   Validar transições de estados (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`).
    *   Testar regras de validação de campos (ex: CPF, validade de prescrição, limites de stock).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80%.
    *   Zero falhas em testes de lógica de domínio.
    *   Validação de exceções (ex: tentar alocar leito ocupado deve disparar erro específico).

### 2. Plano de Testes de Integração (Nível de Fluxo)
Foco: Validar a comunicação entre módulos, persistência e mensageria.

*   **Comandos/Ações:**
    *   **Fluxo de Stock:** Simular `Requisição Interna` -> `Verificação de Stock` -> `Baixa no Armazém`.
    *   **Fluxo de Auditoria:** Realizar uma alteração de prontuário e verificar se o registo na tabela `audit_trail` foi criado com `correlation_id`.
    *   **Mensageria:** Publicar evento `AltaMedicaRegistada` no RabbitMQ/Kafka e verificar se o serviço de `HigienizacaoLeito` consome a mensagem.
*   **Critérios de Conclusão:**
    *   Consistência ACID garantida em transações de banco de dados.
    *   Sucesso na comunicação assíncrona entre módulos desacoplados.
    *   Logs estruturados (JSON) gerados corretamente para cada operação de integração.

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
Foco: Validar se o sistema cumpre as necessidades operacionais e as regras RBAC.

*   **Comandos/Ações:**
    *   **RBAC (Segregação de Funções):** Tentar realizar uma "Alta Administrativa" com perfil de "Médico" (deve ser negado).
    *   **Break-the-Glass:** Simular acesso de emergência a prontuário restrito e verificar se o alerta foi enviado à Auditoria Interna.
    *   **Fluxo Clínico:** Executar o ciclo completo: Admissão -> Triagem -> Prescrição -> Administração -> Alta.
*   **Critérios de Conclusão:**
    *   O sistema bloqueia ações não autorizadas conforme a "Matriz de Permissões".
    *   O fluxo de "Break-the-Glass" gera o log de auditoria obrigatório.
    *   Interface de triagem reflete a prioridade correta (Manchester) em tempo real.

---

### 4. Relatório de Bugs e Falhas (Protocolo de Report)
Qualquer falha detetada deve ser reportada seguindo o template abaixo:

| Campo | Descrição |
| :--- | :--- |
| **ID/Título** | Breve descrição da falha (ex: BUG-001: Falha na baixa de stock). |
| **Severidade** | Crítica (Bloqueante), Alta (Funcional), Média (Usabilidade), Baixa (Estética). |
| **Passos** | Sequência exata de ações para reproduzir o erro. |
| **Resultado Esperado** | O que a regra de negócio define. |
| **Resultado Obtido** | Comportamento real do sistema (incluir stacktrace se houver). |
| **Evidência** | ID do log, print da tela ou payload da API. |

---

### 5. Verificação de Qualidade (Checklist de Envio)
Antes de qualquer envio para produção, o sistema deve passar por:
1. **Análise Estática (SonarQube):** Sem *code smells* críticos ou vulnerabilidades de segurança (OWASP).
2. **Healthchecks:** Todos os serviços (Redis, Postgres, RabbitMQ) devem estar com status `UP`.
3. **Auditoria:** Verificação de que não há registos de acesso indevido nos logs de auditoria durante a fase de testes.

**Nota:** A execução destes testes é mandatória antes da promoção de qualquer *release* para o ambiente de *Staging* ou *Produção*.

---
