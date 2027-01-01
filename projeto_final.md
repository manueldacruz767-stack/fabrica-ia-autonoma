# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog para a **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta fase é garantir a estabilidade do ciclo assistencial básico e a segurança do acesso (RBAC), respeitando a arquitetura modular recomendada.

---

### Sprint 1: Fundação e Segurança (Infraestrutura e RBAC)
*Objetivo: Estabelecer a base tecnológica e o controlo de acesso.*

1. **US01 - Autenticação e Gestão de Perfis (RBAC)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Utilizador autentica-se via login/password com encriptação.
     - Sistema valida permissões baseadas nos perfis (Médico, Enfermeiro, Administrativo, Diretor).
     - Acesso negado a módulos fora do escopo do perfil (ex: Médico não acede a módulos de Contabilidade).
     - Registo de log de acesso (Audit Trail).

2. **US02 - Estrutura de Unidades Organizacionais**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - CRUD de unidades (Urgência, Enfermarias, Farmácia, etc.).
     - Hierarquia de dependência entre departamentos configurada no sistema.

---

### Sprint 2: Ciclo Assistencial - Urgência (O "Core" Clínico)
*Objetivo: Permitir o fluxo de entrada e triagem de pacientes.*

3. **US03 - Admissão de Paciente na Urgência**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Criação de ficha de episódio de urgência.
     - Suporte a "Paciente Desconhecido" (ficha provisória).
     - Estado inicial: `AGUARDANDO_TRIAGEM`.

4. **US04 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Registo de sinais vitais e queixa principal.
     - Atribuição automática de cor de risco (Manchester).
     - Atualização do estado para `AGUARDANDO_MEDICO`.

---

### Sprint 3: Atendimento e Prescrição
*Objetivo: Permitir a intervenção médica e registo clínico.*

5. **US05 - Prontuário Eletrónico e Prescrição Médica**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico regista anamnese e evolução clínica.
     - Interface para prescrição de medicamentos (validação de dosagem).
     - Bloqueio de prescrição sem identificação do médico.
     - Estado do episódio muda para `EM_ATENDIMENTO`.

6. **US06 - Gestão de Pedidos de Exames (MDT)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Médico solicita exames (Laboratório/Imagiologia).
     - Pedido gera notificação no módulo de MDT.
     - Estado do episódio muda para `AGUARDANDO_EXAMES`.

---

### Sprint 4: Internamento e Desfecho
*Objetivo: Gestão de camas e alta hospitalar.*

7. **US07 - Gestão de Leitos e Internamento**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Enfermeiro-Chefe aloca paciente a cama disponível.
     - Bloqueio de alocação em camas com estado `AGUARDANDO_HIGIENIZACAO`.
     - Atualização do estado para `INTERNADO_ATIVO`.

8. **US08 - Alta Médica e Administrativa**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico emite "Alta Clínica" (bloqueia novas prescrições).
     - Sistema exige "Alta Administrativa" para concluir o episódio.
     - Trigger automático: `AltaMedicaRegistada` dispara alerta para `HigienizacaoLeito`.

---

### Resumo do Planeamento de Sprints

| Sprint | Foco Principal | Entregáveis Chave |
| :--- | :--- | :--- |
| **S1** | Infraestrutura | Autenticação, RBAC, Estrutura Organizacional |
| **S2** | Urgência | Admissão, Triagem de Risco |
| **S3** | Clínica | Prontuário, Prescrição, Pedidos MDT |
| **S4** | Desfecho | Gestão de Leitos, Alta Hospitalar, Gatilhos de Limpeza |

---

### Critérios de Aceitação Transversais (Obrigatórios para todas as US)
1. **Audit Trail:** Toda a ação de escrita deve registar `utilizador_id`, `timestamp` e `ip_origem`.
2. **Segregação de Funções:** O sistema deve impedir que o mesmo utilizador execute funções de prescrição e dispensa de stock.
3. **Break-the-Glass:** Em situações de emergência, o acesso a dados restritos deve ser permitido mediante justificação obrigatória e notificação à Auditoria.
4. **Logs JSON:** Todos os logs de sistema devem ser estruturados em formato JSON para observabilidade.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, respeitando as diretrizes de arquitetura híbrida e a complexidade do domínio hospitalar.

---

### 1. Stack Tecnológica Recomendada
A stack foi escolhida para garantir robustez (ACID) e performance:

*   **Backend:** Java 21 + Spring Boot (Modular Monolith).
*   **Frontend:** Angular (TypeScript) com Angular Material (foco em formulários complexos).
*   **Banco de Dados Relacional (Core):** **Supabase PostgreSQL** (Gerenciamento de transações, auditoria e integridade).
*   **Banco de Dados NoSQL (Logs/Logs Clínicos):** **MongoDB Atlas** (Armazenamento de logs de auditoria, histórico de sinais vitais e documentos clínicos semiestruturados).
*   **Cache/Filas:** Redis (Sessões e filas de triagem) + RabbitMQ (Eventos de domínio).
*   **Infraestrutura:** Docker + Kubernetes (Orquestração).

---

### 2. Arquitetura em Camadas (Modular Monolith)

A arquitetura está organizada para isolar as regras de negócio por *Bounded Contexts*:

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Interface Angular com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **Segurança:** Autenticação via JWT com RBAC (Role-Based Access Control) validado no *Gateway*.

#### B. Camada de Aplicação (API Gateway & Orquestração)
*   **API Gateway:** Ponto único de entrada, responsável pelo *Rate Limiting*, *Logging* de requisições e roteamento.
*   **Service Layer:** Orquestra os fluxos entre módulos (ex: `AltaMedica` dispara evento para `Limpeza` e `Faturação`).

#### C. Camada de Domínio (Core Business)
*   **Módulos Independentes:**
    *   `ClinicalCore`: Prontuário, Prescrições, Triagem (Máquinas de Estado).
    *   `AdministrativeCore`: RH, Financeiro, Compras.
    *   `LogisticsCore`: Gestão de Stock e Farmácia.
*   **Event-Driven:** Comunicação assíncrona via RabbitMQ para processos não críticos (ex: notificações, relatórios).

#### D. Camada de Persistência (Híbrida)
*   **Supabase (PostgreSQL):** Dados transacionais críticos (Escalas, Pacientes, Prescrições, Movimentações Financeiras). Uso de *Row Level Security* (RLS) para garantir que apenas utilizadores autorizados acedam aos dados.
*   **MongoDB Atlas:** Dados de alta mutabilidade e volume (Logs de auditoria imutáveis, histórico de sensores de sinais vitais, documentos clínicos dinâmicos).

---

### 3. Limites e Regras de Segurança (SoD)

Para garantir a **Segregação de Funções (SoD)** e a **Trilha de Auditoria**:

1.  **Isolamento de Dados:** O módulo de `Financeiro` não possui permissão de leitura direta nos dados de `Prontuário Clínico` (apenas dados anonimizados para fins estatísticos).
2.  **Audit Trail:** Todos os eventos de alteração de estado (ex: `PrescriçãoMédica`) são persistidos no MongoDB com `correlation_id`, `user_id` e `timestamp` imutáveis.
3.  **Break-the-Glass:** Implementado como um *Interceptor* no Spring Security que, ao ser ativado, força a gravação de um log de auditoria de alto nível no MongoDB e notifica a Auditoria Interna.

---

### 4. Diagrama de Fluxo de Dados (Resumo)

1.  **Entrada:** Pedido de `Internamento` (Frontend) $\rightarrow$ `API Gateway`.
2.  **Processamento:** `ClinicalCore` valida estado do leito no `PostgreSQL` $\rightarrow$ Altera estado para `OCUPADO`.
3.  **Evento:** Disparo de evento `LeitoOcupado` via `RabbitMQ`.
4.  **Side-Effects:** 
    *   `LogisticsCore` atualiza stock de consumíveis.
    *   `AuditService` regista a transação no `MongoDB`.
5.  **Resposta:** Confirmação de sucesso ao utilizador.

Esta arquitetura garante que, caso o módulo de `Urgência` cresça exponencialmente, ele possa ser extraído para um microsserviço independente sem comprometer o núcleo do sistema hospitalar.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do **Sistema de Gestão Hospitalar (HIS)** em fases modulares, garantindo a integridade dos dados e a conformidade com as regras de negócio hospitalares.

---

### 1. Estrutura de Diretórios (Monólito Modular)
A estrutura segue o padrão de *Bounded Contexts* para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia (Triagem, Atendimento, Observação)
    /ambulatorio (Agendamento, Consultas)
    /internamento (Leitos, Bloco, UCI)
    /mdt (Laboratório, Farmácia, Imagiologia)
    /administrativo (RH, Compras, Financeiro)
    /governacao (Auditoria, BI, Ética)
  /shared
    /infrastructure (Database, Redis, RabbitMQ)
    /security (RBAC/ABAC, JWT, Audit-Trail)
    /events (Event-Bus, Domain Events)
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
*   **Objetivo:** Estabelecer a base de autenticação, autorização (RBAC) e auditoria imutável.
*   **Entregáveis:**
    *   Setup do PostgreSQL com *Row Level Security* (RLS) para isolamento de unidades.
    *   Middleware de `AuditTrail` (interceptador que regista todas as alterações de estado).
    *   Serviço de autenticação (JWT + Redis para sessões).

#### Fase 2: Ciclo Assistencial (Core Clínico)
*   **Objetivo:** Implementar o fluxo de paciente (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquinas de Estado para `EpisodioPaciente` e `EstadoLeito`.
    *   Módulo de triagem (Manchester) e prescrição médica.
    *   Integração com RabbitMQ para eventos de `AltaMedica` (disparando limpeza de leito).

#### Fase 3: Logística e Suporte (Core Administrativo)
*   **Objetivo:** Automatizar o fluxo de aprovações e stocks.
*   **Entregáveis:**
    *   Workflow de requisição de materiais com validação de alçadas.
    *   Integração entre Farmácia e Prescrição Médica (baixa automática).
    *   Dashboard de indicadores operacionais (BI).

---

### 3. Responsabilidades por Perfil Técnico

| Perfil | Responsabilidade Principal |
| :--- | :--- |
| **Arquiteto** | Definição dos *Bounded Contexts* e estratégia de *Event-Driven*. |
| **Dev Backend (Node/TS)** | Implementação das Máquinas de Estado e lógica de negócio (NestJS/Fastify). |
| **Dev Frontend (Angular)** | Criação de formulários reativos complexos e dashboards de triagem. |
| **DevOps / SRE** | Configuração de CI/CD, monitorização (Prometheus/Grafana) e backups. |

---

### 4. Riscos Técnicos e Mitigação

1.  **Risco: Inconsistência de Dados em Transações Distribuídas.**
    *   *Mitigação:* Utilizar o padrão **Transactional Outbox** em vez de chamadas síncronas entre módulos, garantindo que o evento de negócio e a mensagem na fila sejam atómicos.
2.  **Risco: Latência na Triagem/Urgência.**
    *   *Mitigação:* Implementar cache em Redis para a fila de espera e painéis de senhas, evitando consultas pesadas ao PostgreSQL em tempo real.
3.  **Risco: Acesso Indevido a Prontuários (Violação de Ética).**
    *   *Mitigação:* Implementar **ABAC (Attribute-Based Access Control)**. O acesso só é permitido se o profissional estiver alocado à unidade do paciente ou em regime de emergência (*Break-the-Glass*), com log imediato para Auditoria.
4.  **Risco: Falha na Disponibilidade do Sistema.**
    *   *Mitigação:* Estratégia de *Backend Stateless* atrás de um Load Balancer e replicação de leitura no PostgreSQL para relatórios de BI, protegendo a base transacional.

---

### 5. Critérios de Verificação (Checklist)
*   [ ] **Audit Trail:** Cada alteração em `Prescrição` ou `Alocação de Leito` gera um registo imutável.
*   [ ] **Segregação de Funções:** O utilizador que solicita a compra não consegue aprovar o pagamento (validação via código).
*   [ ] **Observabilidade:** Logs estruturados (JSON) com `correlation_id` em toda a cadeia de eventos.
*   [ ] **Integridade:** O sistema bloqueia a alta administrativa se não existir `Alta Médica` registada.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como Agente de Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade dos processos clínicos e administrativos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot / NestJS)
**Objetivo:** Validar a lógica de negócio isolada (cálculos, máquinas de estado e regras RBAC).

*   **Comandos/Cenários:**
    *   `test_state_machine_transition`: Validar se o estado `AGUARDANDO_TRIAGEM` permite apenas transição para `EM_ATENDIMENTO`.
    *   `test_rbac_permission_denied`: Verificar se um utilizador com perfil `Enfermeiro` recebe erro 403 ao tentar aceder a `Financeiro/Contabilidade`.
    *   `test_medication_dosage_validation`: Validar se o serviço de prescrição rejeita doses fora dos limites de segurança definidos no CID/Tabela de Medicamentos.
*   **Critérios de Conclusão:** 100% de cobertura nos serviços de domínio; ausência de falhas em testes de mutação.

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos e a persistência de dados (PostgreSQL + RabbitMQ).

*   **Comandos/Cenários:**
    *   `test_event_driven_alta_medica`: Validar se o evento `AltaMedicaRegistada` dispara automaticamente a atualização do estado do leito para `AGUARDANDO_HIGIENIZACAO` e notifica o módulo de `Serviços Gerais`.
    *   `test_transactional_outbox`: Simular falha na rede após a persistência no banco e verificar se a mensagem é reenviada pelo *Outbox Pattern* para a fila de mensageria.
    *   `test_audit_trail_persistence`: Confirmar que qualquer alteração em `Prescrição Médica` gera um registo imutável na tabela `audit_logs` com `correlation_id`.
*   **Critérios de Conclusão:** Fluxos de ponta a ponta (ex: Admissão -> Triagem -> Alta -> Limpeza) completados sem perda de mensagens.

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os requisitos funcionais e a jornada do paciente.

*   **Cenários de Aceitação:**
    *   **Cenário "Break-the-Glass":** Médico acede a prontuário restrito em emergência. *Critério:* O sistema deve permitir o acesso, mas forçar a inserção de justificativa e disparar alerta imediato para Auditoria.
    *   **Cenário de Segregação de Funções (SoD):** Tentar aprovar uma compra de alto valor com o mesmo utilizador que a solicitou. *Critério:* O sistema deve bloquear a operação e exigir aprovação de um perfil superior (Direção Geral).
    *   **Cenário de Disponibilidade de Leito:** Tentar alocar paciente em cama com estado `AGUARDANDO_HIGIENIZACAO`. *Critério:* O sistema deve impedir a alocação e exibir aviso de "Leito indisponível para uso".
*   **Critérios de Conclusão:** Aprovação formal do Scrum Master em todos os cenários de "User Story" mapeados.

---

### 4. Estratégia de Reporte de Bugs
Qualquer falha detetada durante a execução deve ser reportada seguindo este formato:
1.  **ID:** (Ex: BUG-HIS-001)
2.  **Severidade:** (Crítica/Alta/Média/Baixa)
3.  **Passos para Reprodução:** (Comandos ou cliques sequenciais)
4.  **Resultado Esperado:** (Conforme especificação)
5.  **Resultado Obtido:** (Comportamento real observado)
6.  **Evidência:** (Log JSON ou Print de erro)

**Nota:** Nenhum módulo será enviado para produção sem a evidência de que os testes unitários e de integração foram validados pelo pipeline de CI/CD (GitHub Actions).

---
