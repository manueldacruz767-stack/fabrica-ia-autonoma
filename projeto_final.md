# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica (infraestrutura e segurança) e garantir o fluxo clínico básico de Urgência, que é o coração operacional de um hospital público.

---

### Sprint 1: Fundação, Segurança e Infraestrutura
**Objetivo:** Estabelecer o ambiente de desenvolvimento, autenticação e trilha de auditoria.

*   **US01: Autenticação e RBAC (Controlo de Acesso)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Login funcional para perfis (Médico, Enfermeiro, Rececionista, Admin).
        *   O sistema bloqueia acesso a módulos conforme o perfil (ex: Rececionista não acede a prontuário clínico).
        *   Uso de JWT/Redis para gestão de sessão.
*   **US02: Implementação da Trilha de Auditoria (Audit Trail)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Qualquer alteração em dados sensíveis regista `utilizador_id`, `timestamp`, `acao` e `ip_origem`.
        *   Logs estruturados em JSON centralizados.
*   **US03: Configuração de CI/CD e Ambiente Docker**
    *   **Prioridade:** Média
    *   **Critérios de Aceitação:**
        *   Pipeline no GitHub Actions executa testes unitários e análise estática.
        *   Docker Compose funcional para subir PostgreSQL, Redis e API.

---

### Sprint 2: Fluxo de Urgência (Admissão e Triagem)
**Objetivo:** Permitir a entrada do paciente e a classificação de risco.

*   **US04: Admissão de Paciente (Urgência)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Registo de paciente (com suporte a "Paciente Desconhecido").
        *   Criação de episódio de urgência com estado `ADMITIDO`.
*   **US05: Triagem de Manchester (Enfermagem)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Enfermeiro regista sinais vitais e queixa principal.
        *   Sistema atribui cor de prioridade (Manchester).
        *   Estado do episódio atualizado para `AGUARDANDO_MEDICO`.

---

### Sprint 3: Atendimento Médico e Desfecho
**Objetivo:** Permitir a consulta médica e o encerramento do episódio.

*   **US06: Prontuário Eletrónico (Atendimento Médico)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Médico visualiza histórico de triagem.
        *   Médico regista anamnese e hipótese diagnóstica.
        *   Médico prescreve medicação (validação de stock básico).
*   **US07: Desfecho Clínico (Alta/Internamento)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Médico regista o desfecho (Alta ou Pedido de Internamento).
        *   Se "Internamento", o sistema gera guia e bloqueia leito.
        *   Se "Alta", o sistema gera resumo de alta e receita.

---

### Sprint 4: Gestão de Leitos e Logística Básica
**Objetivo:** Garantir a organização física e o suporte aos cuidados.

*   **US08: Gestão de Leitos (Enfermagem)**
    *   **Prioridade:** Média
    *   **Critérios de Aceitação:**
        *   Enfermeiro-Chefe visualiza mapa de leitos (Livre/Ocupado/Higienização).
        *   Mudança de estado de leito dispara alerta para equipa de limpeza.
*   **US09: Requisição Interna de Stock**
    *   **Prioridade:** Média
    *   **Critérios de Aceitação:**
        *   Enfermeiro-Chefe solicita consumíveis ao armazém.
        *   Sistema verifica stock e regista a movimentação.

---

### Notas do Scrum Master
1.  **Critérios de Aceitação:** Todos os itens acima devem passar por testes de integração antes da marcação como "Concluído".
2.  **Qualidade:** A segregação de funções (SoD) deve ser validada em cada US que envolva aprovação (ex: Médico prescreve, Enfermeiro administra).
3.  **Observabilidade:** A partir da Sprint 1, o Prometheus deve estar a monitorizar a latência das APIs de autenticação.

**Próximos Passos:** Validar com a equipa técnica a estimativa de *story points* para a Sprint 1.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e sustentabilidade operacional.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java para o core transacional e a agilidade do Angular para a interface clínica.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura de Monólito Modular).
*   **Frontend:** Angular 17+ (TypeScript).
*   **Banco de Dados Relacional (Core):** **Supabase (PostgreSQL)**. Utilizado para toda a lógica transacional, auditoria e máquinas de estado.
*   **Banco de Dados NoSQL (Logs/Logs Clínicos):** **MongoDB Atlas**. Armazenamento de logs de auditoria não estruturados, telemetria de dispositivos médicos e histórico de sinais vitais de alta frequência.
*   **Cache/Mensageria:** Redis (Sessões e Rate Limiting) + RabbitMQ (Eventos de domínio/Outbox).
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração e alta disponibilidade.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada para garantir que o domínio clínico esteja isolado das preocupações administrativas.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Angular com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **Design System:** Componentes reutilizáveis (tabelas de triagem, formulários de prescrição) com foco em acessibilidade e atalhos de teclado.

#### B. Camada de Aplicação (API Gateway / BFF)
*   **Orquestração:** API Gateway (Nginx) para roteamento e autenticação (JWT).
*   **Segurança:** RBAC (Role-Based Access Control) integrado ao Spring Security, validando permissões em cada *endpoint*.

#### C. Camada de Domínio (Backend Modular)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, MDT, Financeiro, RH).
*   **Comunicação:** Eventos assíncronos via RabbitMQ para garantir que, por exemplo, uma `AltaMedica` dispare automaticamente a `HigienizacaoLeito` sem acoplamento direto.
*   **Máquinas de Estado:** Implementação rigorosa de transições de estado (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`) via Spring State Machine.

#### D. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):**
    *   Tabelas transacionais (Pacientes, Prescrições, Escalas, Financeiro).
    *   Uso de `JSONB` para formulários clínicos dinâmicos.
    *   Particionamento de tabelas para auditoria e logs de sistema.
*   **MongoDB Atlas:**
    *   Logs de auditoria imutáveis (Audit Trail).
    *   Dados de telemetria de equipamentos médicos (IoT hospitalar).

---

### 3. Limites e Regras de Segurança

*   **Segregação de Funções (SoD):** A arquitetura impede, via código (Service Layer), que o mesmo perfil que solicita uma compra (Administrativo) seja o que a aprova (Direção).
*   **Break-the-Glass:** Implementação de um *interceptor* global que, ao detetar acesso a dados clínicos sensíveis fora do contexto de atendimento, exige justificativa obrigatória, registando o evento no MongoDB com nível de alerta crítico.
*   **Auditoria:** Cada alteração em entidades críticas (Prescrições, Movimentações Financeiras) gera um evento que é persistido no MongoDB, garantindo uma trilha imutável.

---

### 4. Checklist de Escalabilidade e Manutenção

| Componente | Estratégia |
| :--- | :--- |
| **Escalabilidade** | Backend *stateless* permitindo replicação horizontal de instâncias. |
| **Observabilidade** | Logs estruturados (JSON) enviados ao ELK Stack ou Grafana Loki. |
| **Disponibilidade** | *Healthchecks* automatizados em todos os módulos; *Circuit Breaker* (Resilience4j) para integrações externas. |
| **Integridade** | Uso de transações ACID no PostgreSQL para garantir que o stock nunca fique negativo. |

Esta arquitetura garante que o sistema seja resiliente o suficiente para o ambiente crítico de um hospital público, mantendo a facilidade de manutenção de um monólito modular.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Fases de Implementação

#### Fase 1: Fundação e Infraestrutura (Sprints 1-2)
*   **Objetivo:** Estabelecer o ambiente de desenvolvimento, CI/CD e a base de dados.
*   **Entregáveis:**
    *   Setup do repositório (Monorepo ou estrutura de módulos).
    *   Configuração do Docker Compose (PostgreSQL, Redis, RabbitMQ).
    *   Implementação do módulo de **Autenticação e RBAC** (JWT + Redis).
    *   Configuração do *Audit Trail* (Middleware global para logs imutáveis).

#### Fase 2: Módulos Core (Sprints 3-6)
*   **Objetivo:** Suportar o Ciclo Assistencial e a Jornada do Paciente.
*   **Entregáveis:**
    *   Módulo de Admissão/Triagem (Fluxo de Urgência).
    *   Módulo de Prontuário Eletrónico (Prescrição Médica e Evolução).
    *   Módulo de Gestão de Leitos (Máquina de Estado: `Livre` $\rightarrow$ `Ocupado` $\rightarrow$ `Higienização`).

#### Fase 3: Logística e Suporte (Sprints 7-9)
*   **Objetivo:** Integrar o Ciclo Administrativo e Financeiro.
*   **Entregáveis:**
    *   Módulo de Farmácia e Armazém (Gestão de Stocks e Requisições).
    *   Workflow de Compras (Alçadas de aprovação e integração com Finanças).
    *   Módulo de RH (Escalas de turnos e assiduidade).

#### Fase 4: Governação e Observabilidade (Sprints 10+)
*   **Objetivo:** Auditoria, BI e monitorização.
*   **Entregáveis:**
    *   Dashboards de BI (Apache Superset).
    *   Monitorização (Prometheus + Grafana).
    *   Relatórios de conformidade e trilha de auditoria.

---

### 2. Estrutura de Ficheiros (Exemplo: Módulo de Urgência)

```text
/src/modules/urgencia/
  ├── domain/
  │   ├── models/episodio.ts
  │   ├── events/triagem-registada.ts
  │   └── services/triagem-service.ts
  ├── application/
  │   ├── use-cases/admitir-paciente.ts
  │   └── dtos/admissao-dto.ts
  ├── infrastructure/
  │   ├── persistence/episodio-repository.ts
  │   └── controllers/urgencia-controller.ts
  └── interfaces/
      └── http/routes.ts
```

---

### 3. Matriz de Responsabilidades (Squads)

| Squad | Responsabilidade | Tecnologias |
| :--- | :--- | :--- |
| **Core Clínico** | Prontuário, Triagem, Prescrição | Node.js/Fastify, PostgreSQL |
| **Logística/Admin** | Compras, Stocks, RH, Financeiro | Node.js/NestJS, RabbitMQ |
| **Infra/DevOps** | CI/CD, Observabilidade, Segurança | Docker, Prometheus, Grafana |
| **Frontend** | Interfaces de Triagem/Médica/Admin | Angular/React + TypeScript |

---

### 4. Riscos Técnicos e Mitigação

1. **Risco: Concorrência na Alocação de Leitos**
   * *Mitigação:* Utilizar transações ACID rigorosas no PostgreSQL e bloqueios otimistas (*versioning*) para evitar que dois pacientes sejam alocados na mesma cama simultaneamente.
2. **Risco: Performance em Consultas de Auditoria**
   * *Mitigação:* Particionamento de tabelas por data no PostgreSQL para logs de auditoria e uso de uma réplica de leitura para relatórios pesados.
3. **Risco: Falha na Comunicação Assíncrona (Event-Driven)**
   * *Mitigação:* Implementação do padrão *Transactional Outbox* para garantir que, se um evento (ex: `AltaMedica`) for disparado, a mensagem no RabbitMQ seja garantida mesmo em caso de falha temporária da rede.
4. **Risco: Acesso Indevido (Break-the-Glass)**
   * *Mitigação:* Implementar um *interceptor* que deteta acesso a dados sensíveis, exigindo a inserção de um motivo (justificação) e disparando imediatamente um alerta para a Auditoria Interna.

---

### 5. Regras de Ouro para o Programador
* **Clean Code:** Toda a lógica de negócio deve residir na camada de *Domain*, nunca nos *Controllers*.
* **Imutabilidade:** Registos de auditoria nunca devem ser editados ou apagados.
* **Segurança:** O RBAC deve ser validado em cada endpoint; nunca confiar apenas na UI.
* **Observabilidade:** Todo erro deve incluir um `correlation_id` para rastreio entre módulos.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA) deste sistema, apresento o plano estruturado para validar a integridade, a segurança e a conformidade do Sistema de Gestão Hospitalar (HIS).

---

### 1. Plano de Testes Unitários (Backend - Spring Boot / Node.js)
Foco: Validação isolada das regras de negócio e máquinas de estado.

*   **Comandos de Execução:**
    *   `mvn test` (Java) ou `npm test` (Node.js).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em classes de domínio.
    *   Validação de transições de estados (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO` deve falhar se o utilizador não tiver perfil de médico).
    *   Testes de exceção para fluxos proibidos (ex: tentativa de alta sem registo de alta médica).

### 2. Plano de Testes de Integração
Foco: Comunicação entre módulos, persistência e mensageria.

*   **Comandos de Execução:**
    *   `docker-compose up -d` (subir ambiente com PostgreSQL, Redis e RabbitMQ).
    *   `mvn verify` ou `npm run test:integration`.
*   **Critérios de Conclusão:**
    *   **Transactional Outbox:** Garantir que o evento `AltaMedicaRegistada` é persistido no banco e enviado ao RabbitMQ atomicamente.
    *   **RBAC/ABAC:** Validar que um `Enfermeiro` não consegue aceder a endpoints de `Finanças` (HTTP 403).
    *   **Auditoria:** Verificar se cada operação de escrita gera um registo na tabela `logs_auditoria` com `correlation_id` e `utilizador_id`.

### 3. Plano de Testes de Aceitação (Scrum Master / Funcional)
Foco: Validação do fluxo de jornada do paciente e regras de negócio críticas.

*   **Cenários de Aceitação (Critérios):**
    1.  **Triagem de Risco:** O sistema deve bloquear a fila médica se a triagem não contiver a classificação de Manchester.
    2.  **Segregação de Funções (SoD):** O utilizador que solicita a compra não pode ser o mesmo que aprova o empenho financeiro (validar via interface).
    3.  **Break-the-Glass:** Simular acesso de emergência a prontuário restrito; o sistema deve gerar um alerta imediato para a Auditoria Interna.
    4.  **Integridade de Leitos:** Impedir a alocação de paciente em leito com estado `AGUARDANDO_HIGIENIZACAO`.

### 4. Checklist de Garantia de Qualidade (QA)
Antes de qualquer envio para produção, os seguintes itens devem ser validados:

| Item | Critério de Aceitação |
| :--- | :--- |
| **Audit Trail** | Todos os campos alterados devem estar registados com `valor_anterior` e `valor_novo`. |
| **Máquina de Estado** | Impossibilidade de saltar estados (ex: `INTERNADO` para `ALTA_ADMINISTRATIVA` sem `ALTA_MEDICA`). |
| **Performance** | Latência de leitura de prontuário < 200ms em ambiente de carga. |
| **Segurança** | Nenhum endpoint de negócio exposto sem token JWT válido e verificação de escopo. |

---

**Nota de QA:** A execução destes testes é obrigatória em ambiente de *Staging* antes da promoção para produção. Qualquer falha nos testes de aceitação bloqueia automaticamente o *deploy*.

---
