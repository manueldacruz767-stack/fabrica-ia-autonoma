# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a base de autenticação, o ciclo de admissão de pacientes e a segurança dos dados (Auditoria).

---

### Sprint 1: Infraestrutura de Segurança e Gestão de Identidade
**Objetivo:** Estabelecer a base de acesso, RBAC e rastreabilidade.

*   **US01: Autenticação e Gestão de Perfis (RBAC)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Login funcional para perfis definidos (Médico, Enfermeiro, Administrativo, Direção).
        *   O sistema restringe o acesso aos módulos conforme o perfil (ex: Médico não acede a módulos financeiros).
*   **US02: Trilha de Auditoria (Audit Trail)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Cada ação de escrita/alteração regista: `ID_Utilizador`, `Timestamp`, `Ação`, `Dados_Anteriores`, `Dados_Novos` e `IP`.
        *   Logs armazenados em formato JSON estruturado.

---

### Sprint 2: Ciclo Assistencial (Urgência e Admissão)
**Objetivo:** Permitir a entrada de pacientes e a triagem inicial.

*   **US03: Admissão de Paciente (Urgência)**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Registo de paciente (com suporte a "Paciente Desconhecido").
        *   Criação de episódio de urgência com estado inicial `ADMITIDO`.
*   **US04: Triagem de Manchester**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Registo de sinais vitais e queixa principal pelo Enfermeiro.
        *   Atribuição automática de cor de prioridade.
        *   Mudança de estado do episódio para `AGUARDANDO_MEDICO`.

---

### Sprint 3: Fluxo Clínico e Prescrição
**Objetivo:** Permitir o atendimento médico e a prescrição básica.

*   **US05: Atendimento Médico e Prescrição**
    *   **Prioridade:** Alta
    *   **Critérios de Aceitação:**
        *   Médico acede ao prontuário e regista anamnese/evolução.
        *   Interface para prescrição de medicamentos (com validação de perfil).
        *   Bloqueio de prescrição para utilizadores sem perfil médico.
*   **US06: Gestão de Estado do Episódio (Máquina de Estados)**
    *   **Prioridade:** Média
    *   **Critérios de Aceitação:**
        *   Transições validadas: `AGUARDANDO_MEDICO` -> `EM_ATENDIMENTO` -> `EM_OBSERVACAO`.
        *   Impedir transições inválidas (ex: saltar de `ADMITIDO` para `ALTA`).

---

### Sprint 4: Logística e Apoio
**Objetivo:** Gestão de leitos e consumíveis.

*   **US07: Gestão de Leitos**
    *   **Prioridade:** Média
    *   **Critérios de Aceitação:**
        *   Visualização de estado dos leitos (Livre, Ocupado, Higienização).
        *   Alerta automático para equipa de limpeza quando um leito é libertado.
*   **US08: Requisição Interna de Stock**
    *   **Prioridade:** Média
    *   **Critérios de Aceitação:**
        *   Enfermeiro-Chefe solicita consumíveis ao armazém.
        *   Sistema valida se o item existe em stock antes de confirmar a requisição.

---

### Resumo do Planeamento

| Sprint | Foco | Valor de Negócio |
| :--- | :--- | :--- |
| **S1** | Segurança/Auditoria | Conformidade legal e proteção de dados sensíveis. |
| **S2** | Admissão/Triagem | Garantia de atendimento imediato na Urgência. |
| **S3** | Prescrição/Clínica | Core do tratamento do paciente. |
| **S4** | Logística/Leitos | Eficiência operacional e giro de camas. |

**Notas do Scrum Master:**
1.  **Critérios de Aceitação:** Todos os itens acima devem ser validados através de testes de integração automatizados (CI/CD).
2.  **Comunicação:** As equipas de Backend (Java/Spring) e Frontend (Angular) devem alinhar os contratos de API (JSON) antes do início de cada Sprint para garantir a fluidez da integração.
3.  **Segregação de Funções:** Em todas as US, a regra de "Segregação de Funções" (SoD) deve ser aplicada: quem prescreve não pode validar a dispensa financeira.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente as diretrizes estabelecidas.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java para o core transacional e a flexibilidade do Angular para a interface clínica.

*   **Backend:** Java 21 + Spring Boot (Arquitetura de Monólito Modular).
*   **Frontend:** Angular (TypeScript) com Angular Material (UI focada em produtividade).
*   **Persistência (Relacional):** **Supabase PostgreSQL** (Gerenciamento de dados ACID, RBAC nativo e particionamento).
*   **Persistência (NoSQL/Logs):** **MongoDB Atlas** (Armazenamento de logs de auditoria, telemetria e documentos clínicos semiestruturados).
*   **Cache/Mensageria:** Redis (Sessões e cache de permissões) + RabbitMQ (Eventos de domínio e fila de tarefas assíncronas).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada para garantir que os domínios não se misturem, permitindo a extração futura de microsserviços.

#### A. Camada de Apresentação (Frontend)
*   **UI/UX:** Componentes reutilizáveis (formulários, tabelas de triagem, dashboards).
*   **Segurança:** Gestão de tokens JWT e interceptadores para controle de acesso (RBAC).

#### B. Camada de Aplicação (API Gateway / BFF)
*   **Orquestração:** Endpoints RESTful protegidos por Spring Security.
*   **Comunicação:** Integração via eventos (RabbitMQ) para disparar processos assíncronos (ex: `AltaMedica` -> `HigienizacaoLeito`).

#### C. Camada de Domínio (Business Logic)
*   **Bounded Contexts:** Módulos isolados (Urgência, Internamento, Farmácia, Financeiro, RH).
*   **Máquinas de Estado:** Implementação rigorosa dos fluxos de paciente (ex: `AGUARDANDO_TRIAGEM` $\rightarrow$ `EM_ATENDIMENTO`).
*   **Regras de Negócio:** Validações de conformidade clínica e financeira.

#### D. Camada de Persistência (Data Access)
*   **PostgreSQL (Supabase):** Tabelas transacionais críticas (pacientes, prescrições, escalas, financeiro).
*   **MongoDB Atlas:** Logs de auditoria imutáveis (quem, quando, o quê) e documentos clínicos dinâmicos.

---

### 3. Limites e Segregação de Responsabilidades

Para garantir a integridade e segurança (SoD - Segregation of Duties):

1.  **Isolamento de Domínio:** O módulo de "Compras" não tem acesso direto às tabelas de "Prontuário Clínico". A comunicação ocorre via eventos de domínio.
2.  **Trilha de Auditoria:** Qualquer alteração em dados sensíveis é persistida no **MongoDB Atlas** através de *Listeners* do Spring Data, garantindo que a auditoria seja independente da base transacional.
3.  **Controle de Acesso (RBAC/ABAC):** O Supabase é utilizado para gerenciar a autenticação e políticas de nível de linha (RLS), garantindo que um utilizador do setor administrativo não visualize prontuários médicos.
4.  **Estratégia de Cache:** O Redis armazena apenas dados voláteis (sessões, estados de painéis de senha, permissões de acesso), garantindo alta performance na interface clínica.

---

### 4. Checklist de Escalabilidade e Manutenção
*   **Backend Stateless:** Nenhuma sessão é mantida na memória do servidor; escalabilidade horizontal via Load Balancer.
*   **Processamento Assíncrono:** Tarefas pesadas (geração de relatórios, integração HL7/FHIR) são delegadas ao RabbitMQ para não bloquear o atendimento clínico.
*   **Data Mart Analítico:** Consultas de BI são direcionadas a uma réplica de leitura do PostgreSQL, preservando a performance do sistema transacional.
*   **Monitoramento:** Alertas proativos configurados no Grafana para latência de API e uso de recursos, garantindo a disponibilidade do sistema em turnos críticos.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) numa abordagem de **Monólito Modular**, garantindo a separação de domínios e a escalabilidade futura.

---

### 1. Estrutura de Ficheiros e Módulos (Backend)
A estrutura será baseada em *Bounded Contexts* para garantir a independência lógica.

```text
/src
  /modules
    /urgencia          # Fluxo de Triagem e Episódios
    /internamento      # Gestão de Leitos e Prescrições
    /mdt               # Laboratório, Imagiologia e Farmácia
    /administrativo    # RH, Compras, Finanças e Logística
    /governacao        # Auditoria, Pareceres e Dashboards
  /shared
    /database          # Configuração PostgreSQL, Migrations
    /events            # Event Bus (RabbitMQ/Outbox Pattern)
    /security          # RBAC/ABAC (Middleware de Autorização)
    /audit             # Interceptadores de Trilha de Auditoria
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Semanas 1-4)
* **Objetivo:** Estabelecer o core de segurança e a base de dados.
* **Tarefas:**
    1. Configurar o **PostgreSQL** com particionamento para tabelas de auditoria.
    2. Implementar o serviço de autenticação com **JWT** e o motor de **RBAC** (Role-Based Access Control).
    3. Criar o *Middleware* de **Audit Trail** (interceptador global para logs imutáveis).
* **Entrega:** API base com autenticação e logs de auditoria funcionais.

#### Fase 2: Ciclo Assistencial (Semanas 5-12)
* **Objetivo:** Operacionalizar a jornada do paciente (Urgência e Internamento).
* **Tarefas:**
    1. Desenvolver a **Máquina de Estado** para o fluxo de episódios (Triagem $\rightarrow$ Atendimento $\rightarrow$ Alta).
    2. Implementar a gestão de leitos (bloqueios, higienização).
    3. Criar o serviço de prescrição médica com validação de regras de negócio.
* **Entrega:** Módulos de Urgência e Internamento integrados.

#### Fase 3: Logística e Suporte (Semanas 13-20)
* **Objetivo:** Fechar o ciclo de apoio administrativo.
* **Tarefas:**
    1. Desenvolver o workflow de compras com alçadas de aprovação.
    2. Implementar a integração entre Farmácia e Prescrição (baixa automática de stock).
    3. Criar o módulo de RH para gestão de escalas e turnos.
* **Entrega:** Módulos Administrativo, Financeiro e Logístico.

---

### 3. Responsabilidades por Perfil Técnico

| Perfil | Responsabilidade Principal |
| :--- | :--- |
| **Arquiteto de Software** | Definição dos eventos de domínio e padrões de comunicação entre módulos. |
| **Programador Backend** | Implementação das máquinas de estado e lógica de integridade ACID. |
| **Programador Frontend** | Desenvolvimento dos formulários reativos (Angular/React) e dashboards. |
| **DevOps / SRE** | Configuração do CI/CD, monitorização (Prometheus) e estratégia de *Disaster Recovery*. |

---

### 4. Riscos Técnicos e Mitigação

1. **Risco: Concorrência na Alocação de Leitos/Stock.**
    * *Mitigação:* Utilizar bloqueios otimistas (*Optimistic Locking*) no PostgreSQL e transações ACID rigorosas para evitar *double-booking*.
2. **Risco: Performance em Consultas de Auditoria.**
    * *Mitigação:* Particionamento de tabelas por data no PostgreSQL e uso de réplicas de leitura para relatórios pesados (BI).
3. **Risco: Falha na Comunicação entre Módulos.**
    * *Mitigação:* Implementação do padrão **Transactional Outbox** para garantir que eventos (ex: `AltaMedicaRegistada`) sejam processados mesmo em caso de falha temporária do RabbitMQ.
4. **Risco: Acesso Indevido a Dados Sensíveis.**
    * *Mitigação:* Auditoria *Break-the-Glass* (registo obrigatório de justificativa para acessos excecionais) e encriptação em repouso dos dados clínicos.

---

### 5. Critérios de Verificação (Definition of Done)
* **Segregação de Funções:** O sistema bloqueia a aprovação de uma compra pelo mesmo utilizador que a solicitou.
* **Rastreabilidade:** Cada ação crítica possui um `correlation_id` e um registo na tabela de auditoria com o `IP` e `Perfil_Ativo`.
* **Disponibilidade:** O sistema mantém-se operacional durante a execução de *jobs* de manutenção (ex: fecho de escalas ou relatórios de faturação).

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como Agente de Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade dos dados, conformidade com o RBAC e resiliência dos fluxos críticos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot/Node.js)
*Foco: Validar a lógica de negócio isolada (serviços e máquinas de estado).*

*   **Comandos de Execução:**
    *   `mvn test` (Java) ou `npm run test:unit` (Node.js).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em classes de `Service` e `Domain`.
    *   Validação de transições de estados (ex: `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO`) deve falhar se o perfil não for `MEDICO`.
    *   Cálculo de SLAs de atendimento deve retornar valores corretos em cenários de teste.

### 2. Plano de Testes de Integração
*Foco: Validar a comunicação entre módulos, persistência no PostgreSQL e mensageria (RabbitMQ/Kafka).*

*   **Comandos de Execução:**
    *   `mvn verify -Pintegration-tests` ou `npm run test:integration`.
*   **Critérios de Conclusão:**
    *   **Fluxo de Stock:** A requisição de material deve gerar um evento de `StockBaixa` e atualizar a tabela de inventário de forma atómica (ACID).
    *   **Audit Trail:** Toda operação de escrita (POST/PUT/DELETE) deve gerar um registo na tabela `logs_auditoria` com `correlation_id`.
    *   **Mensageria:** Garantir que, após `AltaMedicaRegistada`, o evento é consumido pelo módulo de `HigienizacaoLeito` em menos de 500ms.

### 3. Plano de Testes de Aceitação (Critérios do Scrum Master)
*Foco: Validar as jornadas do utilizador final e regras de negócio (RBAC).*

| Cenário | Ação do Utilizador | Critério de Aceitação (Sucesso) |
| :--- | :--- | :--- |
| **Break-the-Glass** | Médico acede a prontuário restrito na urgência. | Sistema permite acesso, mas gera alerta imediato para Auditoria. |
| **Segregação de Funções** | Utilizador de Compras tenta aprovar o próprio pedido. | Sistema bloqueia a transação (Erro 403 - Forbidden). |
| **Fluxo de Alta** | Médico regista alta sem alta administrativa. | Sistema permite alta clínica, mas mantém leito como "Ocupado" até limpeza. |
| **Triagem Manchester** | Enfermeiro regista triagem de risco. | A fila de espera médica é reordenada automaticamente por prioridade. |

*   **Comandos de Execução:**
    *   Execução de testes E2E com **Cypress** ou **Playwright**: `npx playwright test`.
*   **Critérios de Conclusão:**
    *   100% de sucesso nos fluxos críticos (Admissão -> Triagem -> Prescrição -> Alta).
    *   Interface deve responder em menos de 2s em operações de consulta de prontuário.

### 4. Estratégia de Reporte de Bugs
Qualquer falha detetada deve ser reportada com a seguinte estrutura mínima:
1.  **ID do Caso de Teste:** (Ex: TC-001-TRIAGEM)
2.  **Passos para Reprodução:** (Sequência exata de cliques/APIs)
3.  **Resultado Esperado:** (Conforme especificação)
4.  **Resultado Obtido:** (Com log de erro ou screenshot)
5.  **Severidade:** (Bloqueante, Crítico, Maior, Menor)

---
**Nota:** Este plano deve ser executado em ambiente de *Staging* espelhado da produção antes de qualquer *deploy*. A conformidade com a trilha de auditoria é o critério de qualidade mais crítico para este HIS.

---
