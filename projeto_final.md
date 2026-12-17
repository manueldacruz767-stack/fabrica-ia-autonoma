# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog para a **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação de segurança (RBAC/Auditoria) e o fluxo clínico básico de Urgência, garantindo a integridade dos dados desde o primeiro dia.

---

### Sprint 1: Fundação, Segurança e Infraestrutura (Duração: 2 semanas)
*Objetivo: Estabelecer o ambiente, autenticação e trilha de auditoria.*

1. **US01 - Autenticação e Gestão de Acessos (RBAC)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** 
     - Utilizador consegue autenticar-se via login/password.
     - O sistema bloqueia o acesso a módulos baseados no perfil (Médico, Enfermeiro, Administrativo).
     - O sistema utiliza JWT armazenado via Redis para controlo de sessão.

2. **US02 - Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Toda operação de escrita (POST/PUT/DELETE) regista: `user_id`, `timestamp`, `tabela`, `dados_anteriores`, `dados_novos` e `ip_origem`.
     - Logs são imutáveis e armazenados em tabela dedicada no PostgreSQL.

3. **US03 - Configuração de CI/CD e Observabilidade**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Pipeline no GitHub Actions executa testes unitários a cada push.
     - Prometheus/Grafana configurados para monitorizar latência e erros HTTP 5xx.

---

### Sprint 2: Fluxo Clínico de Urgência - Parte I (Duração: 2 semanas)
*Objetivo: Admissão e Triagem de pacientes.*

4. **US04 - Admissão de Pacientes na Urgência**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Rececionista consegue abrir episódio de urgência (incluindo modo "Paciente Desconhecido").
     - Sistema gera um ID de episódio único e estado inicial `ADMITIDO`.

5. **US05 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Enfermeiro regista sinais vitais e queixa principal.
     - Sistema atribui cor de prioridade (Manchester) e altera estado para `AGUARDANDO_MEDICO`.
     - Bloqueio de triagem sem preenchimento obrigatório de sinais vitais.

---

### Sprint 3: Fluxo Clínico de Urgência - Parte II (Duração: 2 semanas)
*Objetivo: Atendimento Médico e Desfecho.*

6. **US06 - Atendimento Médico e Prescrição**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico visualiza fila de espera ordenada por prioridade (Manchester).
     - Médico regista evolução clínica e prescreve medicação (validação de stock via Farmácia).
     - Sistema altera estado para `EM_ATENDIMENTO`.

7. **US07 - Desfecho do Episódio (Alta/Internamento)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico regista desfecho (Alta ou Pedido de Internamento).
     - Se Alta: Sistema gera sumário clínico.
     - Se Internamento: Sistema dispara evento para `Gestão de Leitos`.

---

### Sprint 4: Gestão de Leitos e Logística Básica (Duração: 2 semanas)
*Objetivo: Gestão de ativos e encerramento de ciclo.*

8. **US08 - Gestão de Leitos e Higienização**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Enfermeiro-Chefe aloca paciente em leito disponível.
     - Ao dar alta, o sistema bloqueia o leito automaticamente para `AGUARDANDO_HIGIENIZACAO`.
     - Serviços Gerais recebem alerta para limpar o leito.

9. **US09 - Requisição Interna de Stock**
   - **Prioridade:** Baixa
   - **Critérios de Aceitação:**
     - Enfermeiro-Chefe cria requisição de consumíveis (ex: luvas, soro).
     - Sistema verifica stock central e gera guia de entrega.

---

### Notas de Implementação (Scrum Master)
*   **Critérios de Aceitação Transversais:** Qualquer funcionalidade que envolva dados clínicos deve respeitar o RBAC definido no documento de "Especificação Funcional".
*   **Comunicação:** A equipa de Backend deve garantir que os eventos de domínio (ex: `AltaMedicaRegistada`) sejam publicados no RabbitMQ para consumo pelos módulos de Logística e Limpeza.
*   **Qualidade:** Nenhum código será considerado "Done" sem a cobertura de testes unitários > 80% e validação de segurança contra injeção de SQL (PostgreSQL).

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente as diretrizes estabelecidas.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java para o core transacional e a agilidade do Angular para a interface clínica.

*   **Backend:** Java 21 + Spring Boot 3.x (Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript).
*   **Banco de Dados Relacional (Core):** Supabase (PostgreSQL) para garantir ACID em prontuários e transações financeiras.
*   **Banco de Dados NoSQL (Logs/Auditoria):** MongoDB Atlas para trilha de auditoria imutável e logs de sistema.
*   **Cache/Mensageria:** Redis (Sessões/Rate Limiting) e RabbitMQ (Eventos de domínio/Assincronismo).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por **Bounded Contexts** (Módulos), garantindo que as regras de negócio de cada área sejam isoladas, mas integradas via eventos.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Angular com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **State Management:** NgRx para gerir estados complexos de formulários clínicos e escalas.
*   **UI Kit:** Componentes padronizados seguindo diretrizes de acessibilidade e alta performance.

#### B. Camada de Aplicação (Backend)
*   **API Gateway/Controller:** Ponto único de entrada com autenticação JWT e RBAC.
*   **Service Layer:** Contém as Máquinas de Estado (ex: transições de `Triagem` para `Internamento`).
*   **Domain Layer:** Regras de negócio puras, sem dependência de infraestrutura.

#### C. Camada de Persistência (Dados)
*   **PostgreSQL (Supabase):** Tabelas relacionais para pacientes, prescrições, escalas e financeiro. Uso de `JSONB` para prontuários clínicos dinâmicos.
*   **MongoDB Atlas:** Armazena o *Audit Trail* (logs de quem acessou o quê e quando) e logs de erro estruturados.

---

### 3. Limites e Comunicação entre Componentes

Para garantir que o sistema não se torne um "Big Ball of Mud", aplicamos as seguintes restrições:

1.  **Desacoplamento por Eventos:** O módulo de `Internamento` não chama diretamente o módulo de `Farmácia`. Ele publica um evento `PacienteInternado` no **RabbitMQ**, que é consumido pela Farmácia para reserva de stock.
2.  **Segregação de Leitura e Escrita (CQRS Leve):** Consultas pesadas de BI são direcionadas para uma réplica de leitura do PostgreSQL, protegendo a performance do atendimento clínico.
3.  **Audit Trail Imutável:** Qualquer alteração em dados sensíveis (prescrições, movimentos financeiros) dispara um *hook* que persiste o estado anterior e novo no **MongoDB**, garantindo a conformidade legal.

---

### 4. Checklist de Segurança e Performance

*   **Segurança (RBAC/ABAC):** Implementação de Spring Security com controle granular. O acesso a dados clínicos sensíveis requer *contexto de atendimento* (o médico só vê o paciente que está sob sua responsabilidade ou em emergência).
*   **Performance:** Uso de Redis para cache de catálogos (CID-10, tabelas de procedimentos) e controle de sessões.
*   **Manutenção Preventiva:** Jobs agendados (Spring Batch) para verificar expiração de certificados, lotes de medicamentos e integridade de backups no PostgreSQL.

Esta arquitetura permite que, caso o módulo de `Urgência` precise de escala massiva no futuro, ele possa ser extraído do monólito para um microsserviço independente sem alterar a lógica dos demais módulos.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o sistema hospitalar (HIS) em fases modulares, garantindo a integridade dos dados e a conformidade com as regras de negócio e de auditoria estabelecidas.

---

### 1. Estrutura de Ficheiros e Módulos (Arquitetura Modular)
A estrutura segue o padrão de **Monólito Modular**, onde cada domínio é um diretório independente com a sua própria lógica de negócio.

```text
/src
  /modules
    /urgencia (Fluxo A)
    /ambulatorio (Fluxo B)
    /internamento (Fluxo C)
    /mdt (Laboratório/Farmácia)
    /administrativo (RH/Financeiro/Logística)
    /governacao (Auditoria/Relatórios)
  /shared
    /infrastructure
      /database (PostgreSQL/TypeORM/Prisma)
      /messaging (RabbitMQ/Outbox)
      /cache (Redis)
    /security (RBAC/ABAC/JWT)
    /audit (Audit Trail Interceptor)
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
*   **Objetivo:** Estabelecer a base de autenticação, autorização (RBAC) e trilha de auditoria.
*   **Ficheiros:** `auth.service.ts`, `audit.interceptor.ts`, `rbac.guard.ts`.
*   **Ação:** Implementar o *middleware* de auditoria que captura `user_id`, `action`, `entity` e `timestamp` em todas as transações de escrita.

#### Fase 2: Gestão de Identidade e Admissão
*   **Objetivo:** Registo de pacientes e abertura de episódios.
*   **Ficheiros:** `patient.entity.ts`, `episode.service.ts`, `state-machine.ts`.
*   **Ação:** Implementar a Máquina de Estado para o fluxo de Urgência (`ADMITIDO` -> `TRIAGEM` -> `ATENDIMENTO`).

#### Fase 3: Módulos Assistenciais (Core Clínico)
*   **Objetivo:** Prescrição, triagem e execução de exames.
*   **Ficheiros:** `prescription.service.ts`, `triage.service.ts`, `mdt.controller.ts`.
*   **Ação:** Integração com RabbitMQ para disparar eventos de `PrescriçãoCriada` para a Farmácia/MDT.

#### Fase 4: Gestão de Recursos e Logística
*   **Objetivo:** Gestão de leitos, estoque e compras.
*   **Ficheiros:** `bed-management.service.ts`, `inventory.service.ts`, `procurement.workflow.ts`.
*   **Ação:** Implementar o fluxo de "Break-the-Glass" e bloqueios condicionais (ex: impedir alta sem alta médica).

---

### 3. Responsabilidades por Perfil (Mapping Técnico)

| Perfil | Responsabilidade Técnica | Acesso ao Sistema |
| :--- | :--- | :--- |
| **Direção Geral** | Dashboards de BI (Superset) | Leitura (Analytics) |
| **Médico** | Prontuário, Prescrição, Alta | Escrita (Clínica) |
| **Enfermeiro** | Sinais vitais, Escalas, Medicação | Escrita (Assistencial) |
| **Admin/Financeiro** | Compras, RH, Logística | Escrita (Administrativa) |
| **Auditor** | Logs de Auditoria, Pareceres | Leitura (Auditoria) |

---

### 4. Riscos Técnicos e Mitigação

1.  **Risco: Inconsistência de Dados em Transações Críticas.**
    *   *Mitigação:* Uso rigoroso de transações ACID do PostgreSQL e padrão *Transactional Outbox* para garantir que eventos de mensageria (RabbitMQ) só ocorram se a transação de banco for confirmada.
2.  **Risco: Latência na Auditoria.**
    *   *Mitigação:* Processamento assíncrono da trilha de auditoria (logs estruturados JSON) para não bloquear o *thread* principal da API.
3.  **Risco: Acesso Indevido a Dados Sensíveis (LGPD/GDPR).**
    *   *Mitigação:* Implementação de RBAC granular e *masking* de dados em logs de erro. Auditoria obrigatória para qualquer acesso a prontuários fora do contexto do paciente.
4.  **Risco: Falha de Disponibilidade em Equipamentos Vitais.**
    *   *Mitigação:* Monitorização proativa com Prometheus/Grafana e *healthchecks* em cada módulo (módulo de urgência isolado do administrativo).

---

### 5. Verificação de Conformidade
*   **Audit Trail:** Cada registo na base de dados deve conter `created_by` e `updated_by` vinculados ao `session_id`.
*   **Segregação de Funções:** O sistema deve validar que o `user_id` que solicitou a compra não é o mesmo que a aprova (configurado via `WorkflowEngine`).
*   **Continuidade:** Backups diários com testes de restauração trimestrais (WAL Archiving).

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade com o RBAC e estabilidade dos fluxos clínicos.

---

### 1. Testes Unitários (Nível de Componente)
**Objetivo:** Validar a lógica isolada de cada módulo (Bounded Contexts).

*   **Comandos/Ações:**
    *   `npm test` ou `./gradlew test` (execução de suítes de teste com cobertura mínima de 80%).
    *   Testar **Máquinas de Estado**: Validar transições proibidas (ex: tentar passar de `AGUARDANDO_TRIAGEM` para `ALTA_MEDICA` sem passar por `EM_ATENDIMENTO`).
    *   Testar **Regras de Negócio**: Validar cálculos de stock mínimo e validação de formatos de prescrição médica.
*   **Critérios de Conclusão:**
    *   100% de sucesso nos testes de transição de estados.
    *   Cobertura de código > 80% (Branch Coverage).
    *   Ausência de *hardcoding* em regras de alçadas financeiras.

---

### 2. Testes de Integração (Nível de Fluxo)
**Objetivo:** Validar a comunicação entre módulos e a persistência de dados.

*   **Comandos/Ações:**
    *   **Fluxo de Prescrição:** Validar se a `PrescriçãoMédica` (Módulo Clínico) dispara a baixa automática no `Stock` (Módulo Farmácia) via RabbitMQ/Eventos.
    *   **Trilha de Auditoria:** Verificar se cada operação de escrita (POST/PUT/DELETE) gera um registo imutável na tabela de `AuditTrail` com `user_id` e `timestamp`.
    *   **RBAC:** Tentar aceder a endpoints de `Direção Geral` com perfil de `Enfermeiro` (deve retornar HTTP 403 Forbidden).
*   **Critérios de Conclusão:**
    *   Sucesso na integração entre o módulo de `Internamento` e o módulo de `Serviços Gerais` (Higienização de leito após alta).
    *   Consistência ACID garantida pelo PostgreSQL em transações de alocação de leitos concorrentes.
    *   Logs estruturados (JSON) gerados corretamente com `correlation_id` para rastreio.

---

### 3. Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o sistema cumpre as necessidades operacionais reais do hospital.

*   **Cenários de Validação:**
    *   **Break-the-Glass:** Simular um acesso de emergência a prontuário restrito. O sistema deve permitir o acesso, mas disparar um alerta imediato para a Auditoria Interna.
    *   **Segregação de Funções (SoD):** Validar que o utilizador que requisita a compra não consegue aprovar o pagamento.
    *   **Fluxo de Alta:** Validar que o sistema bloqueia a `Alta Administrativa` se não existir o registo de `Alta Médica` no prontuário.
*   **Critérios de Conclusão:**
    *   Aprovação formal do Scrum Master após demonstração do fluxo de "Admissão à Alta".
    *   Validação de que a interface Angular/React respeita os códigos visuais de prioridade (Triagem de Manchester).
    *   Confirmação de que o sistema de BI (Superset/Power BI) exibe dados anonimizados para a gestão, sem acesso a dados sensíveis de pacientes.

---

### 4. Reporte de Bugs e Falhas
Qualquer falha detetada durante a execução destes testes deve ser reportada seguindo o protocolo:

1.  **ID do Bug:** [HIS-XXX]
2.  **Severidade:** (Bloqueante, Crítica, Maior, Menor).
3.  **Passos para Reproduzir:** (Sequência exata de ações).
4.  **Resultado Esperado:** (Conforme documentação técnica).
5.  **Resultado Obtido:** (Com evidência de log ou print).
6.  **Contexto:** (Ambiente, Perfil utilizado, Unidade Hospitalar).

**Nota:** Nenhuma funcionalidade será movida para o ambiente de produção sem a assinatura digital de aprovação do QA e do Scrum Master após a execução bem-sucedida deste plano.

---
