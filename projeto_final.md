# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é estabelecer a fundação técnica (infraestrutura e segurança) e o fluxo clínico básico da Urgência, garantindo a rastreabilidade e a conformidade exigidas.

---

### Sprint 1: Fundação, Segurança e Infraestrutura (Duração: 2 Semanas)
*Objetivo: Estabelecer o ambiente de desenvolvimento, autenticação e a estrutura base de dados.*

1. **US01 - Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Implementar login via JWT com integração ao Redis para gestão de sessões.
     - O sistema deve validar o perfil (Médico, Enfermeiro, Admin) no *middleware* de cada requisição.
     - Bloqueio automático de acesso a módulos não autorizados conforme a matriz RBAC.

2. **US02 - Configuração do Audit Trail (Trilha de Auditoria)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Criar *Interceptor* global para registar: `utilizador_id`, `acao`, `tabela_afetada`, `dados_anteriores`, `dados_novos` e `timestamp`.
     - Garantir que a tabela de auditoria seja imutável (apenas escrita).

3. **US03 - Estrutura de Base de Dados e Particionamento**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Implementar PostgreSQL com particionamento para tabelas de `logs_auditoria` e `sinais_vitais`.
     - Configurar esquema inicial (DDL) para Unidades Organizacionais e Perfis de Utilizador.

---

### Sprint 2: Fluxo Assistencial de Urgência (Duração: 3 Semanas)
*Objetivo: Implementar o ciclo de vida do paciente na Urgência.*

4. **US04 - Admissão e Triagem de Manchester**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Permitir abertura de episódio de urgência (incluindo "Paciente Desconhecido").
     - Formulário de triagem com campos para sinais vitais e classificação de risco (Manchester).
     - O sistema deve calcular a prioridade e colocar o paciente na fila de espera médica.

5. **US05 - Atendimento Médico e Prescrição**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Interface para o Médico registar anamnese e hipótese diagnóstica.
     - Funcionalidade de prescrição de medicamentos (com validação de stock básico).
     - O sistema deve alterar o estado do episódio para `EM_ATENDIMENTO`.

6. **US06 - Execução e Desfecho da Urgência**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Interface para o Enfermeiro confirmar a administração de medicação (checagem).
     - Botão de desfecho: `ALTA`, `INTERNAMENTO` ou `TRANSFERÊNCIA`.
     - Geração automática de resumo de alta em formato PDF.

---

### Sprint 3: Gestão de Recursos e Observabilidade (Duração: 2 Semanas)
*Objetivo: Garantir a integridade operacional e monitorização.*

7. **US07 - Gestão de Leitos (Internamento)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Visualização de mapa de leitos com estados: `Livre`, `Ocupado`, `Higienização`.
     - Bloqueio de alocação em leitos com estado `AGUARDANDO_HIGIENIZACAO`.
     - Disparo de evento automático para a equipa de limpeza após `ALTA_MEDICA`.

8. **US08 - Observabilidade (Prometheus + Grafana)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Exposição de métricas de latência de API e taxa de erro HTTP.
     - Dashboard no Grafana com monitorização de tempo médio de triagem.

---

### Resumo do Backlog (Versão 0.1)

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| US01 | Autenticação e RBAC | Alta | 1 |
| US02 | Trilha de Auditoria | Alta | 1 |
| US03 | Estrutura DB (PostgreSQL) | Alta | 1 |
| US04 | Admissão e Triagem | Alta | 2 |
| US05 | Atendimento Médico | Alta | 2 |
| US06 | Desfecho da Urgência | Média | 2 |
| US07 | Gestão de Leitos | Alta | 3 |
| US08 | Observabilidade | Média | 3 |

**Notas do Scrum Master:**
- **Critérios de Aceitação transversais:** Todas as tarefas devem incluir testes unitários e de integração.
- **Comunicação:** A equipa deve utilizar o canal de mensageria (RabbitMQ) para notificar a equipa de limpeza sobre a higienização de leitos, conforme definido na arquitetura.
- **Próximos Passos:** Após a V0.1, o foco será o módulo administrativo/financeiro e a integração com MDT (Laboratório/Imagiologia).

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, segurança e escalabilidade, respeitando o princípio de **Arquitetura Híbrida** e o contexto de um Hospital Público.

---

### 1. Stack Tecnológica Recomendada (Proporcional e Robusta)

Para garantir a manutenção a longo prazo e a performance exigida:

*   **Backend:** **Java 21 + Spring Boot 3.x**. Escolhido pela robustez na gestão de transações ACID e suporte nativo a *Spring Security* (RBAC/ABAC).
*   **Frontend:** **Angular 17+**. Ideal para formulários complexos e interfaces de gestão hospitalar, garantindo tipagem forte e modularidade.
*   **Dados Relacionais (Core):** **Supabase (PostgreSQL)**. Gestão de prontuários, escalas, financeiro e inventário. Uso de *Row Level Security* (RLS) para segurança granular.
*   **Dados Não-Relacionais (Logs/Auditoria):** **MongoDB Atlas**. Armazenamento de logs de auditoria imutáveis, telemetria de equipamentos e documentos clínicos semiestruturados (JSONB).
*   **Cache/Mensageria:** **Redis** (sessões e filas rápidas) e **RabbitMQ** (comunicação assíncrona entre módulos).
*   **Infraestrutura:** **Docker + Kubernetes (K8s)** para orquestração e escalabilidade horizontal.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura segue o padrão de **Arquitetura Limpa (Clean Architecture)**, onde o domínio é o centro:

1.  **Camada de Interface (UI):** Aplicação Angular consumindo APIs REST/GraphQL.
2.  **Camada de API Gateway/BFF:** Gestão de autenticação (JWT), rate limiting e roteamento para os domínios.
3.  **Camada de Domínio (Bounded Contexts):**
    *   *Core Clínico:* Urgência, Internamento, MDT.
    *   *Core de Suporte:* Logística, Financeiro, RH.
    *   *Core de Governação:* Auditoria, Jurídico, Gestão.
4.  **Camada de Aplicação:** Orquestração de casos de uso e máquinas de estado (Spring State Machine).
5.  **Camada de Infraestrutura:** Repositórios (Spring Data JPA para Postgres, Spring Data MongoDB para logs) e adaptadores de mensageria.

---

### 3. Limites de Componentes e Segregação

Para garantir a integridade e a segurança (SoD - Segregation of Duties):

*   **Isolamento de Dados:** O módulo de "Auditoria" possui escrita exclusiva no MongoDB, garantindo que nenhum utilizador (mesmo admins) possa alterar o histórico de ações.
*   **Comunicação Assíncrona:** Módulos não se chamam diretamente. Exemplo: A `AltaMedica` publica um evento no RabbitMQ; o módulo de `Higienizacao` e o módulo de `Financeiro` consomem este evento de forma independente.
*   **RBAC/ABAC:** A autorização é validada na camada de serviço através de *Spring Security*, verificando não apenas o perfil (Médico/Enfermeiro), mas o contexto (Setor/Unidade Organizacional).

---

### 4. Estratégia de Persistência Híbrida

| Tipo de Dado | Armazenamento | Justificativa |
| :--- | :--- | :--- |
| **Transacional (Pacientes/Leitos/Financeiro)** | **PostgreSQL** | Garantia ACID, integridade referencial e suporte a consultas complexas. |
| **Logs de Auditoria / Telemetria** | **MongoDB** | Alta performance de escrita, esquema flexível para logs de diferentes origens. |
| **Sessões / Filas de Espera** | **Redis** | Latência mínima para painéis de urgência e controle de concorrência. |

---

### 5. Observabilidade e Manutenção Preventiva

*   **Centralização:** Todos os logs (JSON) são enviados para um cluster ELK ou similar.
*   **Monitoramento:** **Prometheus** recolhe métricas de saúde das instâncias Spring Boot e **Grafana** visualiza o estado dos leitos e gargalos de atendimento em tempo real.
*   **Healthchecks:** Endpoints `/actuator/health` configurados para Kubernetes reiniciar automaticamente instâncias com falha de conexão ao banco de dados ou latência excessiva.

Esta arquitetura garante que o hospital possa crescer de forma modular, permitindo que, se um dia o módulo de "Laboratório" precisar de escalar drasticamente, ele possa ser extraído para um microsserviço sem comprometer o núcleo do sistema.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e a segregação de responsabilidades (RBAC/SoD).

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de domínios para garantir o desacoplamento:

```text
/src
  /modules
    /urgencia
    /ambulatorio
    /internamento
    /mdt (Laboratório, Farmácia, Imagiologia)
    /administrativo (RH, Financeiro, Compras)
    /governacao (Auditoria, Jurídico)
  /shared
    /auth (RBAC/ABAC)
    /events (Event Bus / Outbox)
    /database (PostgreSQL/TypeORM/Prisma)
    /audit (Middleware de Auditoria Imutável)
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Semanas 1-4)
*   **Objetivo:** Estabelecer o core de autenticação e auditoria.
*   **Ficheiros:** `auth.service.ts` (RBAC), `audit.interceptor.ts` (Trilha de Auditoria).
*   **Ação:** Implementar o middleware que intercepta todas as requisições e regista o `audit_trail` no PostgreSQL.
*   **Risco:** Falha na captura do `correlation_id` em operações assíncronas.

#### Fase 2: Ciclo Assistencial (Semanas 5-12)
*   **Objetivo:** Fluxo de Urgência e Internamento.
*   **Ficheiros:** `state_machine.ts` (transições de estados clínicos), `leito.service.ts`.
*   **Ação:** Implementar a Máquina de Estados para o paciente (`AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO` -> `ALTA`).
*   **Risco:** Concorrência na alocação de leitos (resolver com `SELECT FOR UPDATE` no PostgreSQL).

#### Fase 3: Logística e Suporte (Semanas 13-20)
*   **Objetivo:** Fluxo de Compras e Gestão de Stocks.
*   **Ficheiros:** `requisicao.service.ts`, `workflow_financeiro.ts`.
*   **Ação:** Implementar a Segregação de Funções (SoD). O utilizador que solicita não pode ser o que aprova.
*   **Risco:** Gargalos no fluxo de aprovação de alçadas.

#### Fase 4: Observabilidade e BI (Semanas 21-24)
*   **Objetivo:** Monitorização e Relatórios.
*   **Ficheiros:** `prometheus.config.ts`, `grafana_dashboards.json`.
*   **Ação:** Configurar logs estruturados (JSON) e réplica de leitura para o Apache Superset.

---

### 3. Matriz de Responsabilidades Técnicas

| Módulo | Responsabilidade Principal | Tecnologia Chave |
| :--- | :--- | :--- |
| **Core/Auth** | Segurança e Auditoria | JWT, RBAC, PostgreSQL |
| **Assistencial** | Jornada do Paciente | State Machines, JSONB (Prontuário) |
| **Logística** | Gestão de Stocks | Transactional Outbox |
| **Financeiro** | Aprovações e Orçamentos | Workflow Engine |

---

### 4. Riscos Técnicos e Mitigação

1.  **Integridade de Dados (ACID):**
    *   *Risco:* Inconsistência entre stock de farmácia e administração de medicamentos.
    *   *Mitigação:* Uso rigoroso de transações PostgreSQL e padrão *Transactional Outbox* para garantir que a baixa de stock ocorra apenas se a administração for confirmada.

2.  **Performance em Consultas Complexas:**
    *   *Risco:* Relatórios de BI degradarem a performance do sistema transacional.
    *   *Mitigação:* Implementação de **Réplica de Leitura** (Read Replica) para o Data Mart analítico.

3.  **Segurança e Acesso Indevido:**
    *   *Risco:* Acesso a prontuários clínicos por perfis administrativos.
    *   *Mitigação:* Implementação de **ABAC (Attribute-Based Access Control)**, onde o acesso é validado pelo contexto (ex: o médico só acede ao prontuário se o paciente estiver na sua ala/turno).

4.  **Disponibilidade (Urgência/UCI):**
    *   *Risco:* Indisponibilidade do sistema em momentos críticos.
    *   *Mitigação:* Arquitetura Stateless com Load Balancer e healthchecks proativos via Prometheus.

---

### 5. Próximos Passos (Verificáveis)
1.  **Definição do Schema:** Criar as tabelas base com suporte a `JSONB` para formulários clínicos dinâmicos.
2.  **Configuração do CI/CD:** Estabelecer o pipeline de testes unitários e análise estática (SonarQube) obrigatória antes de qualquer merge.
3.  **Setup do Ambiente:** Docker Compose com PostgreSQL, Redis e RabbitMQ para desenvolvimento local.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA) do sistema HIS, apresento o plano de testes estruturado para garantir a integridade, segurança e conformidade do software, seguindo as diretrizes de arquitetura e processos hospitalares estabelecidas.

---

### 1. Plano de Testes Unitários (Nível de Código)
**Objetivo:** Validar a lógica de negócio isolada (regras de transição de estado, cálculos de dosagem e validação de permissões).

*   **Comandos de Execução:**
    *   `mvn test` (para módulos Java/Spring) ou `npm run test:unit` (para Node.js/NestJS).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em classes de serviço e entidades.
    *   Zero falhas em testes de Máquina de Estado (ex: transição `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO` deve falhar se não houver registo de triagem).
    *   Validação de regras de negócio críticas (ex: cálculo de dosagem pediátrica não pode aceitar valores negativos).

### 2. Plano de Testes de Integração (Nível de Módulos)
**Objetivo:** Validar a comunicação entre módulos, persistência no PostgreSQL e mensageria (RabbitMQ/Kafka).

*   **Comandos de Execução:**
    *   `mvn verify` (Spring Boot) ou `npm run test:integration` (NestJS).
*   **Cenários Críticos:**
    *   **Fluxo de Stock:** Verificar se a baixa no stock da Farmácia dispara o evento de atualização para o setor de Enfermagem.
    *   **Trilha de Auditoria:** Validar se qualquer operação de escrita (POST/PUT/DELETE) gera um registo imutável na tabela de auditoria com `correlation_id`.
    *   **Integridade ACID:** Simular falha de rede durante a alocação de leito para garantir que o estado do leito não fica "pendente" (rollback automático).
*   **Critérios de Conclusão:**
    *   Sucesso na comunicação entre o serviço de `Internamento` e `Gestão de Leitos`.
    *   Validação de que a `Audit Trail` regista corretamente o `utilizador_id` e `perfil_ativo` em todas as transações.

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o sistema cumpre as jornadas clínicas e administrativas conforme a especificação funcional.

*   **Cenários de Validação (User Acceptance Testing - UAT):**
    1.  **Break-the-Glass:** O médico acede a um prontuário restrito; o sistema deve permitir o acesso, mas disparar um alerta imediato para a Auditoria Interna.
    2.  **Segregação de Funções (SoD):** O utilizador com perfil "Compras" deve ser bloqueado ao tentar aprovar o seu próprio pedido de aquisição (deve exigir perfil de Direção).
    3.  **Fluxo de Alta:** O sistema deve impedir a `Alta Administrativa` se o campo `Alta Médica` no prontuário estiver nulo.
    4.  **Interface Clínica:** Validar se a classificação de risco (Manchester) é visualmente destacada (cores) na lista de espera da Urgência.
*   **Critérios de Conclusão:**
    *   Aprovação formal do Scrum Master em todos os fluxos descritos no documento de *Especificação Funcional*.
    *   Conformidade com a Matriz de Permissões (RBAC) definida no documento 7.

### 4. Protocolo de Reporte de Bugs
Antes de qualquer envio para produção, qualquer falha detetada deve seguir este padrão de reporte:

1.  **ID do Bug:** [HIS-XXX]
2.  **Severidade:** (Crítica/Alta/Média/Baixa)
3.  **Passos para Reproduzir:** (Sequência exata de ações no sistema)
4.  **Comportamento Esperado:** (Conforme especificação)
5.  **Comportamento Atual:** (O que ocorreu)
6.  **Evidência:** (Log estruturado JSON ou screenshot do erro)

---
**Nota de QA:** A execução destes testes é mandatória em ambiente de *Staging* antes de qualquer *merge* para a *branch* de produção. A falha em qualquer critério de aceitação bloqueia automaticamente o *deploy*.

---
