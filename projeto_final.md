# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** do Sistema de Gestão Hospitalar (HIS). O foco desta sprint é estabelecer a espinha dorsal: autenticação, gestão de utentes e a jornada básica de urgência.

---

### Sprint 1: Fundação, Identidade e Urgência Básica
**Objetivo:** Permitir que um paciente seja admitido, triado e atendido na Urgência, garantindo a rastreabilidade inicial.

#### 1. User Story: Gestão de Acessos (RBAC)
*   **História:** Como administrador de TI, quero definir perfis de utilizador (Médico, Enfermeiro, Rececionista) para garantir que cada profissional aceda apenas às funcionalidades da sua função.
*   **Prioridade:** Alta (Bloqueante).
*   **Critérios de Aceitação:**
    *   O sistema deve validar o login via credenciais únicas.
    *   O sistema deve impedir o acesso de um Rececionista a prontuários clínicos.
    *   O sistema deve registar o `ID_Utilizador` e `Timestamp` em cada tentativa de login.

#### 2. User Story: Admissão de Paciente (Urgência)
*   **História:** Como rececionista, quero admitir um paciente (mesmo que desconhecido) para iniciar o seu percurso clínico.
*   **Prioridade:** Alta.
*   **Critérios de Aceitação:**
    *   Possibilidade de criar ficha provisória ("Paciente Desconhecido").
    *   O sistema deve gerar um número de episódio único.
    *   O estado inicial do episódio deve ser `ADMITIDO`.

#### 3. User Story: Triagem de Risco
*   **História:** Como enfermeiro, quero registar a triagem de risco (Manchester) para priorizar o atendimento médico.
*   **Prioridade:** Alta.
*   **Critérios de Aceitação:**
    *   O sistema deve permitir o registo de sinais vitais e queixa principal.
    *   O estado do episódio deve transitar automaticamente para `AGUARDANDO_MEDICO`.
    *   O sistema deve exibir a lista de pacientes ordenados por prioridade clínica.

#### 4. User Story: Atendimento Médico e Prescrição
*   **História:** Como médico, quero registar a evolução clínica e prescrever medicação para que a enfermagem possa executar o tratamento.
*   **Prioridade:** Alta.
*   **Critérios de Aceitação:**
    *   O médico deve conseguir criar uma prescrição vinculada ao episódio.
    *   A prescrição deve ficar disponível para visualização imediata no módulo de enfermagem.
    *   O estado do episódio deve transitar para `EM_ATENDIMENTO`.

#### 5. User Story: Trilha de Auditoria (Audit Trail)
*   **História:** Como auditor interno, quero que todas as ações críticas sejam registadas para garantir a conformidade legal.
*   **Prioridade:** Média (Obrigatória para conformidade).
*   **Critérios de Aceitação:**
    *   Toda a alteração de estado (ex: `ADMITIDO` -> `TRIAGEM`) deve gerar um log imutável.
    *   O log deve conter: `Utilizador`, `Ação`, `Dados Anteriores`, `Dados Novos` e `Timestamp`.

---

### Planeamento de Sprints (Roadmap Inicial)

| Sprint | Foco Principal | Entregáveis |
| :--- | :--- | :--- |
| **Sprint 1** | **Fundação** | Auth, Admissão, Triagem, Prescrição Básica, Auditoria. |
| **Sprint 2** | **Internamento** | Gestão de Leitos, Alta Médica, Higienização (Fluxo de Enfermagem). |
| **Sprint 3** | **Logística** | Requisição de stock, Farmácia, Integração com MDT (Exames). |
| **Sprint 4** | **BI e Gestão** | Dashboards de indicadores, Relatórios de Auditoria, Exportação de dados. |

---

### Notas do Scrum Master
1.  **Critérios de Aceitação:** Todos os critérios acima são testáveis via interface (Angular/React) e via validação de logs de auditoria.
2.  **Comunicação:** As daily meetings focarão na dependência entre o módulo de Triagem (Enfermagem) e o módulo de Atendimento (Médico).
3.  **Qualidade:** A implementação de *Unit Tests* para a Máquina de Estados (State Machine) do paciente é obrigatória nesta sprint para evitar inconsistências no fluxo clínico.

---

## arquiteto

_Modelo: gemini-3.5-flash-lite_

# Arquitetura de Software e Stack Tecnológica — Sistema de Gestão Hospitalar Pública (HIS)

## 1. Stack Tecnológica Simples e Proporcional

Para atender aos requisitos de consistência transacional, auditoria imutável, alta disponibilidade e manutenibilidade de um hospital público, adota-se a seguinte stack, em alinhamento rigoroso com a arquitetura híbrida obrigatória:

* **Backend:** **Node.js com TypeScript e NestJS**
  * *Justificativa:* Arquitetura modular nativa por injeção de dependência, excelente suporte a tipagem estrita para domínios clínicos complexos e facilidade de integração com microsserviços ou monólitos modulares.
* **Frontend:** **Angular (TypeScript) com Angular Material**
  * *Justificativa:* Padronização corporativa forte, formulários reativos complexos (prontuários e prescrições) e componentes visuais prontos para painéis hospitalares e tabelas de alta densidade.
* **Banco de Dados Relacional Principal:** **Supabase PostgreSQL**
  * *Justificativa:* Garante propriedades ACID estritas para alocação de leitos, transações financeiras, escalas de turno e controle rigoroso de estoque de medicamentos controlados. Suporta particionamento de tabelas e JSONB para formulários dinâmicos.
* **Banco de Dados NoSQL / Logs:** **MongoDB Atlas**
  * *Justificativa:* Armazenamento performático de logs estruturados de auditoria imutável (`Audit Trail`), rastreio de requisições por `correlation_id` e dados de telemetria de equipamentos biomédicos.
* **Cache, Sessões e Filas Rápidas:** **Redis**
  * *Justificativa:* Gestão de sessões, controle de permissões (RBAC) em memória, painéis de senhas/chamadas da urgência em tempo real e *rate limiting*.
* **Mensageria Assíncrona:** **RabbitMQ** (ou padrão *Transactional Outbox* no PostgreSQL)
  * *Justificativa:* Comunicação desacoplada entre módulos (ex.: eventos de alta médica disparando a limpeza de leitos e faturamento).
* **Infraestrutura e DevOps:** **Docker, Docker Compose e Nginx** (com deploy em orquestração containerizada).

---

## 2. Arquitetura em Camadas (Monólito Modular)

O sistema adota uma **Arquitetura de Monólito Modular orientada a Eventos**, garantindo limites claros entre os domínios (Bounded Contexts) e preparando o sistema para futura extração de microsserviços se necessário.

```
+-----------------------------------------------------------------+
|                       FRONTEND (Angular)                        |
|   (Módulos: Urgência, Ambulatório, Internamento, ERP, Admin)    |
+-----------------------------------------------------------------+
                                 |
                                 v (HTTPS / JWT)
+-----------------------------------------------------------------+
|               API GATEWAY / LOAD BALANCER (Nginx)               |
+-----------------------------------------------------------------+
                                 |
                                 v
+-----------------------------------------------------------------+
|                  BACKEND CORE (NestJS - Modulado)               |
|                                                                 |
|  +--------------------+  +-----------------------------------+  |
|  | Contexto Clínico   |  | Contexto Logístico / Financeiro   |  |
|  | (Urgência/Intern.) |  | (Farmácia/Compras/RH)             |  |
|  +--------------------+  +-----------------------------------+  |
|  +--------------------+  +-----------------------------------+  |
|  | Contexto Governação|  | Contexto de Auditoria             |  |
|  +--------------------+  +-----------------------------------+  |
+-----------------------------------------------------------------+
         |                                 |                |
         v                                 v                v
+------------------+             +------------------+  +-----------+
| Supabase         |             | MongoDB Atlas    |  | Redis     |
| PostgreSQL       |             | (Logs & Audits)  |  | (Cache)   |
| (ACID / Relac.)  |             +------------------+  +-----------+
+------------------+             
         ^
         | (Eventos Assíncronos)
+------------------+
| RabbitMQ         |
+------------------+
```

---

## 3. Limites Claros entre Componentes

1. **Camada de Apresentação (Frontend Angular):**
   * Isola a interface do utilizador por perfis (RBAC). Um rececionista não visualiza componentes de prescrição médica; um médico não acede a módulos de contabilidade.
2. **Camada de Aplicação e Domínio (Backend NestJS):**
   * **Módulos Independentes:** Cada bounded context (Urgência, Ambulatório, Internamento, MDT, Administrativo, Governação) possui a sua própria estrutura de controladores, serviços e entidades, impedindo acoplamento direto indevido.
   * **Regras de Negócio e Máquinas de Estado:** Validação estrita de transições (ex: impedir alta administrativa sem alta médica prévia).
3. **Camada de Persistência Híbrida (Supabase PostgreSQL + MongoDB Atlas):**
   * **Supabase PostgreSQL:** Responsável exclusivamente por dados relacionais críticos que exigem integridade transacional (pacientes, leitos, prescrições, escalas, ordens de compra).
   * **MongoDB Atlas:** Responsável por registos de logs de auditoria imutáveis, rastreio de eventos do sistema e dados semi-estruturados de integrações laboratoriais.
4. **Camada de Transversais (Redis, RabbitMQ, Prometheus/Grafana):**
   * Gestão de cache para validação instantânea de permissões RBAC.
   * Enfileiramento de mensagens para alertas críticos e integração assíncrona entre farmácia, armazém e assistência.

---

## programador

_Modelo: gemini-3.5-flash-lite_

# Plano de Implementação: Sistema de Gestão Hospitalar Pública (HIS)

Este plano traduz a arquitetura de **Monólito Modular orientado a Eventos (Modular Monolith + Event-Driven)** e os requisitos do Hospital Público num cronograma estruturado, modular e auditável.

---

## 1. Estrutura de Diretórios e Módulos (Backend / Node.js + TypeScript / NestJS ou Fastify)

A organização do código reflete estritamente os **Bounded Contexts** do hospital, garantindo baixo acoplamento e alta coesão.

```text
src/
├── core/                        # Infraestrutura transversal e utilitários globais
│   ├── database/                # Configuração PostgreSQL e migrações (Prisma ou TypeORM)
│   ├── messaging/               # Configuração RabbitMQ / Transactional Outbox
│   ├── security/                # Middleware RBAC/ABAC, JWT, Criptografia
│   └── audit/                   # Interceptor global de Audit Trail Imutável
├── modules/
│   ├── urgencia/                # Módulo A: Triagem de Manchester, Ficha Provisória, Episódios
│   ├── ambulatorio/             # Módulo B: Agendamento, Check-in, Pré-consulta
│   ├── internamento/            # Módulo C: Gestão de Leitos, Enfermarias, Bloco, Alta
│   ├── mdt/                     # Módulo D: Laboratório, Imagiologia, Farmácia
│   ├── erp/                     # Módulo E: RH, Finanças, Compras, Logística, Serviços Gerais
│   └── governacao/              # Módulo F: Auditoria, Assessoria Jurídica, Conselho de Administração
└── main.ts                      # Ponto de entrada da aplicação (Bootstrap)
```

---

## 2. Ordem de Implementação por Fases (Milestones)

### Fase 1: Fundação, Segurança e Auditoria (Core Transversal)
* **Objetivo:** Estabelecer a base de segurança, persistência e trilha de auditoria obrigatória.
* **Ficheiros Principais:**
  * `src/core/database/schema.prisma` (Modelos base, partições iniciais).
  * `src/core/security/rbac.guard.ts` (Matriz de permissões baseada nos 8 perfis do HIS).
  * `src/core/audit/audit-trail.interceptor.ts` (Registo automático de utilizador, IP, alteração e `correlation_id`).
* **Responsabilidade:** Equipa de Backend / Arquitetura.
* **Risco Técnico:** Incompatibilidade na imutabilidade das tabelas de auditoria. *Mitigação:* Uso de *append-only tables* ou *triggers* restritivas no PostgreSQL.

### Fase 2: Núcleo Clínico — Urgência e Ambulatório (Módulos A e B)
* **Objetivo:** Implementar os fluxos de admissão, triagem e atendimento programado.
* **Ficheiros Principais:**
  * `src/modules/urgencia/controllers/triagem.controller.ts`
  * `src/modules/urgencia/services/maquina-estado-urgencia.service.ts` (Controle estrito de estados: `ADMITIDO` $\rightarrow$ `EM_TRIAGEM` $\rightarrow$ `EM_ATENDIMENTO`)
  * `src/modules/ambulatorio/services/agendamento.service.ts`
* **Responsabilidade:** Desenvolvedores Full-Stack Sénior (Python/Node.js).
* **Risco Técnico:** Conflitos de concorrência na atribuição de senhas ou vagas de atendimento. *Mitigação:* Isolamento de transações ACID com bloqueio pessimista (`SELECT ... FOR UPDATE`) no PostgreSQL.

### Fase 3: Internamento, Bloco Operatório e MDT (Módulos C e D)
* **Objetivo:** Gestão de camas, prescrições médicas (validade de 24h) e integração com exames/farmácia.
* **Ficheiros Principais:**
  * `src/modules/internamento/services/leito.service.ts` (Estados: `LIVRE`, `OCUPADO`, `AGUARDANDO_HIGIENIZACAO`)
  * `src/modules/internamento/services/prescricao.service.ts` (Validação de obrigatoriedade de prescrição para enfermagem)
  * `src/modules/mdt/services/dispensacao-farmacia.service.ts`
* **Responsabilidade:** Desenvolvedores Backend e Especialistas de Integração.
* **Risco Técnico:** Erros na administração de medicamentos por falta de sincronização em tempo real. *Mitigação:* Uso de filas rápidas (Redis) para alertas críticos e eventos assíncronos via mensageria.

### Fase 4: ERP Hospitalar e Governação (Módulos E e F)
* **Objetivo:** Automatizar fluxos de compras, aprovação por alçadas financeiras e conformidade legal.
* **Ficheiros Principais:**
  * `src/modules/erp/services/workflow-compras.service.ts` (Segregação de funções: quem solicita não aprova).
  * `src/modules/erp/services/aladas-financeiras.service.ts` (Rotas para Alçada 1 vs Alçada 2 / Conselho de Administração).
  * `src/modules/governacao/services/break-the-glass.service.ts` (Gestão de acessos excecionais de emergência).
* **Responsabilidade:** Desenvolvedores Backend e Analistas de Negócio.
* **Risco Técnico:** Aprovadores sem dotação orçamental válida. *Mitigação:* Validação prévia síncrona com o módulo de Contabilidade antes de avançar o estado da requisição.

---

## 3. Riscos Técnicos Globais e Mitigações

| Risco Técnico | Impacto | Estratégia de Mitigação |
| :--- | :--- | :--- |
| **Indisponibilidade da Base de Dados Principal** | Crítico (Paragem do atendimento) | Configuração de réplica de leitura no PostgreSQL e arquitetura *stateless* no backend. |
| **Falha na Comunicação Assíncrona (Mensageria)** | Alto (Perda de alertas críticos e integração MDT) | Implementação do padrão *Transactional Outbox* para garantir que eventos de domínio só são disparados após confirmação da transação ACID na base de dados. |
| **Acesso Indevido a Dados Clínicos Sensíveis** | Crítico (Violação de privacidade/LGPD) | Aplicação estrita de RBAC/ABAC no nível da API e auditoria obrigatória de qualquer consulta a prontuários. |

---

## qa

_Modelo: gemini-3.5-flash-lite_

# Plano de Qualidade e Testes (QA) — Sistema de Gestão Hospitalar (HIS)

Este plano define os testes unitários, de integração e de aceitação para o Sistema de Gestão Hospitalar Pública (HIS), assegurando a integridade transacional, o cumprimento das regras RBAC, a rastreabilidade (Audit Trail) e a estabilidade dos fluxos assistenciais e administrativos.

---

## 1. Escopo de Testes Unitários

Os testes unitários validam a lógica de negócio isolada, focando-se em componentes críticos de domínio (Java/Spring Boot).

* **Áreas de Foco:**
  * Máquinas de Estado (transições de episódios de urgência, ambulatório e internamento).
  * Validações de prescrições médicas e regras de aprazamento de enfermagem.
  * Cálculos de alçadas de aprovação financeira.
* **Comandos de Execução:**
  ```bash
  mvn test -Dtest=*UnitTest
  ```
* **Critérios de Conclusão:**
  * Cobertura de código mínima de **85%** nas classes de domínio e serviços core.
  * Zero falhas em testes unitários automatizados no pipeline de CI/CD.

---

## 2. Escopo de Testes de Integração

Os testes de integração validam a comunicação entre os módulos, persistência relacional (PostgreSQL), mensageria (RabbitMQ) e cache (Redis).

* **Áreas de Foco:**
  * **Trilha de Auditoria (Audit Trail):** Validar se interceptadores registam automaticamente `utilizador_id`, `perfil_ativo`, `acao` e `timestamp` em operações sensíveis.
  * **Segregação de Funções (SoD):** Validar bloqueios quando um perfil tenta executar ações fora do seu escopo RBAC (ex.: perfil administrativo a tentar prescrever medicamentos).
  * **Transacionalidade e Outbox:** Validar consistência ACID em alocações de leitos e baixa de stock em farmácia.
* **Comandos de Execução:**
  ```bash
  mvn verify -Dtest=*IntegrationTest
  ```
* **Critérios de Conclusão:**
  * Sucesso na execução de testes de integração com base de dados simulada (Testcontainers PostgreSQL).
  * Validação de fluxos assíncronos e mensageria sem perda de mensagens de alerta crítico.

---

## 3. Escopo de Testes de Aceitação e Funcionais

Os testes de aceitação validam se os fluxos operacionais cumprem os critérios do Scrum Master e as especificações funcionais do hospital.

* **Áreas de Foco:**
  * **Fluxo de Urgência:** Admissão de paciente indocumentado, triagem de Manchester, atendimento médico e prescrição.
  * **Fluxo de Internamento:** Alocação de leito, rotina de enfermagem, prescrição de 24h e bloqueio de alta administrativa sem alta médica registada.
  * **Contingência "Break-the-Glass":** Validação do acesso excecional a prontuários restritos com geração automática de alerta para a Auditoria Interna.
* **Comandos de Execução:**
  ```bash
  npm run test:e2e
  ```
* **Critérios de Conclusão:**
  * Aprovação de 100% dos cenários de teste de aceitação definidos nos critérios de fecho de sprint.
  * Validação de conformidade com os papéis e restrições da Matriz RBAC.

---

## 4. Relato de Bugs e Bloqueios

* **Procedimento de Registo:** Qualquer falha detetada deve ser registada no sistema de gestão de incidências com os campos: `Módulo`, `Severidade` (Crítica, Alta, Média, Baixa), `Passos para Reproduzir` e `correlation_id` (se aplicável).
* **Regra de Envio para Produção:** Nenhum build pode avançar para o ambiente de produção caso existam bugs abertos classificados como *Críticos* (afetando integridade clínica, segurança de dados ou transações financeiras) ou falhas nos testes automatizados de CI/CD.

---
