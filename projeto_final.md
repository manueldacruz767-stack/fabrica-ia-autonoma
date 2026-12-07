# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Mínimo Produto Viável)** para o Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir o ciclo assistencial básico e a segurança de acesso, estabelecendo a base para a auditoria e integridade dos dados.

---

### Sprint 1: Fundação e Segurança (Infraestrutura e Acesso)
*Objetivo: Estabelecer o ambiente, autenticação e a trilha de auditoria base.*

1. **US01 - Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Utilizador deve autenticar-se via login/password.
     - O sistema deve validar o perfil (Médico, Enfermeiro, Admin, etc.) e restringir menus conforme a matriz de permissões.
     - Bloqueio de conta após 5 tentativas falhadas.

2. **US02 - Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Toda ação de escrita (INSERT/UPDATE) deve registar automaticamente: `utilizador_id`, `timestamp`, `tabela_afetada`, `dados_antigos` e `dados_novos`.
     - Logs devem ser imutáveis e armazenados em formato JSON estruturado.

---

### Sprint 2: Ciclo de Admissão e Triagem (Urgência)
*Objetivo: Permitir a entrada de pacientes e a classificação de risco.*

3. **US03 - Admissão de Paciente (Urgência)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Registo de paciente com dados básicos (Nome, ID, Data Nascimento).
     - Permitir criação de ficha "Paciente Desconhecido" para casos críticos.
     - Geração de número de episódio único.

4. **US04 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Registo de sinais vitais (PA, FC, Temp, SatO2).
     - Atribuição de cor de prioridade (Manchester).
     - O sistema deve ordenar a fila de espera médica com base na prioridade.

---

### Sprint 3: Atendimento Clínico e Prescrição
*Objetivo: Capacitar o médico a diagnosticar e prescrever.*

5. **US05 - Prontuário Eletrónico e Prescrição**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Interface para evolução clínica (anamnese).
     - Formulário de prescrição com validação de campos obrigatórios.
     - Bloqueio de prescrição sem identificação do médico (Assinatura Digital).

6. **US06 - Integração com Farmácia (Baixa de Stock)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Ao prescrever medicação, o sistema deve verificar disponibilidade no stock do setor.
     - Disparar evento de baixa automática no inventário após validação.

---

### Sprint 4: Internamento e Gestão de Leitos
*Objetivo: Gerir o fluxo de internamento e higienização.*

7. **US07 - Gestão de Leitos**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Visualização do mapa de leitos por ala.
     - Alteração de estado: `Livre` -> `Ocupado` -> `Higienização` -> `Livre`.
     - Impedir alocação de paciente em leito com estado `Higienização`.

8. **US08 - Alta Hospitalar**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Médico regista "Alta Clínica".
     - Sistema dispara alerta automático para a equipa de limpeza (Serviços Gerais).
     - Bloqueio de novas prescrições após o registo de alta.

---

### Resumo do Backlog (Roadmap)

| Sprint | Foco | Entregáveis Principais |
| :--- | :--- | :--- |
| **S1** | Infraestrutura | Autenticação, RBAC, Auditoria |
| **S2** | Urgência | Admissão, Triagem, Fila de Espera |
| **S3** | Assistência | Prontuário, Prescrição, Baixa de Stock |
| **S4** | Internamento | Gestão de Leitos, Fluxo de Alta, Higienização |

**Notas do Scrum Master:**
- **Critérios de Aceitação:** Todos os itens devem ser testados com cenários de sucesso e falha (ex: tentar prescrever sem stock, tentar aceder a menu sem permissão).
- **Comunicação:** As Dailies serão focadas na integração entre os módulos de Backend (Java/Spring) e Frontend (Angular), garantindo que os eventos de domínio (ex: `AltaMedicaRegistada`) sejam disparados corretamente conforme a arquitetura modular.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, integridade transacional e escalabilidade, seguindo rigorosamente a stack recomendada.

---

### 1. Stack Tecnológica (Proporcional e Robusta)

*   **Backend:** Java 21 + Spring Boot (Modular Monolith).
*   **Frontend:** Angular (TypeScript) para interfaces complexas e formulários clínicos.
*   **Banco de Dados Relacional (Core):** Supabase (PostgreSQL) para consistência ACID, auditoria e gestão de leitos.
*   **Banco de Dados NoSQL (Logs/Eventos):** MongoDB Atlas para logs de auditoria imutáveis e telemetria.
*   **Cache/Filas:** Redis (Sessões e Painéis de Senhas) + RabbitMQ (Mensageria assíncrona entre módulos).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A arquitetura é organizada por **Bounded Contexts** (Domínios), onde cada módulo possui seu próprio pacote, mas compartilham o mesmo runtime para reduzir a complexidade operacional inicial.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Angular com *Lazy Loading* por módulo (Urgência, Internamento, Administrativo).
*   **Segurança:** JWT armazenado em `HttpOnly Cookie` com renovação via *Refresh Token* no Redis.

#### B. Camada de Aplicação (Backend - Spring Boot)
*   **API Gateway / Controller Layer:** Endpoints RESTful protegidos por RBAC/ABAC.
*   **Service Layer:** Onde residem as **Máquinas de Estado** (ex: transições de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO`).
*   **Domain Layer:** Regras de negócio puras, sem dependência de infraestrutura.
*   **Infrastructure Layer:** Implementação de repositórios (Spring Data JPA para PostgreSQL) e clientes de mensageria.

#### C. Camada de Persistência (Híbrida)
*   **Supabase (PostgreSQL):** Armazena o estado transacional (Pacientes, Prescrições, Escalas, Estoque). Utiliza *Row Level Security* (RLS) para reforçar o RBAC ao nível da base de dados.
*   **MongoDB Atlas:** Armazena logs de auditoria (`Audit Trail`) e eventos de sistema, garantindo que o histórico de alterações seja imutável e de alto volume.

---

### 3. Limites e Comunicação entre Componentes

Para garantir o desacoplamento, a comunicação entre módulos segue o padrão **Event-Driven**:

1.  **Comunicação Síncrona:** Apenas dentro do mesmo contexto (ex: Módulo de Urgência consulta o Módulo de Pacientes).
2.  **Comunicação Assíncrona:** Entre contextos diferentes via **RabbitMQ**.
    *   *Exemplo:* Quando o módulo de `Internamento` regista uma `AltaMedica`, ele publica um evento `AltaMedicaRegistada`.
    *   *Consumidores:* O módulo de `Serviços Gerais` recebe o evento para criar uma tarefa de `HigienizacaoLeito`, e o módulo `Financeiro` recebe para processar a `AltaAdministrativa`.

---

### 4. Estratégia de Segurança e Auditoria

*   **RBAC (Role-Based Access Control):** Definido via Spring Security, validando o perfil do utilizador (Médico, Enfermeiro, Administrativo) em cada requisição.
*   **SoD (Segregation of Duties):** Implementado na camada de serviço, impedindo que o mesmo utilizador inicie e aprove o mesmo processo financeiro ou clínico.
*   **Audit Trail:** Interceptadores (Spring AOP) capturam todas as operações de escrita, enviando um payload JSON para o **MongoDB Atlas**, contendo: `utilizador_id`, `timestamp`, `acao`, `dados_anteriores` e `dados_novos`.

---

### 5. Resumo de Escalabilidade
*   **Stateless:** A aplicação não armazena estado de sessão localmente (delegado ao Redis).
*   **Horizontal:** O monólito modular permite que, se o módulo de `Urgência` sofrer sobrecarga, possamos escalar apenas essa instância do serviço (extraindo-o para um microsserviço no futuro) sem alterar a estrutura de dados central no PostgreSQL.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza a construção do **Sistema de Gestão Hospitalar (HIS)** seguindo a arquitetura de **Monólito Modular** com foco em resiliência, auditoria e conformidade clínica.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura reflete os *Bounded Contexts* definidos, garantindo que o código de negócio esteja isolado.

```text
/src
  /modules
    /urgencia          # Triagem, Fluxo de Manchester, Admissão
    /ambulatorio       # Agendamento, Consultas
    /internamento      # Gestão de Leitos, Bloco Operatório, UCI
    /mdt               # Laboratório, Imagiologia, Farmácia
    /administrativo    # RH, Financeiro, Compras, Logística
    /governacao        # Auditoria, Relatórios, Ética
  /shared
    /infrastructure    # Database (PostgreSQL), Cache (Redis), Mensageria (RabbitMQ)
    /security          # RBAC/ABAC, JWT, Audit Trail Interceptor
    /events            # Event Bus para comunicação entre módulos
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Semanas 1-4)
*   **Core:** Configuração do projeto (NestJS/TypeScript ou Spring Boot 3).
*   **Segurança:** Implementação do middleware de **RBAC/ABAC** e o **Audit Trail Imutável** (interceptor global para logs de auditoria).
*   **Infra:** Setup do PostgreSQL com particionamento de tabelas para logs e histórico clínico.

#### Fase 2: Ciclo Assistencial (Semanas 5-12)
*   **Módulo Urgência:** Implementação da Máquina de Estado (Triagem $\rightarrow$ Atendimento $\rightarrow$ Desfecho).
*   **Módulo Internamento:** Gestão de leitos e integração com o estado de higienização (alerta automático para Serviços Gerais).
*   **MDT:** Integração básica com Farmácia (baixa de stock via evento `PrescricaoValidada`).

#### Fase 3: Ciclo Administrativo e Governação (Semanas 13-20)
*   **Workflow Financeiro:** Implementação da lógica de alçadas (Aprovação de compras).
*   **BI & Analytics:** Configuração da réplica de leitura para o Apache Superset.
*   **Observabilidade:** Implementação de logs estruturados (JSON) e dashboards no Grafana.

---

### 3. Responsabilidades por Camada

| Camada | Responsabilidade Técnica |
| :--- | :--- |
| **Backend** | Garantir transações ACID e integridade das Máquinas de Estado. |
| **Frontend** | Implementar formulários reativos e atalhos de teclado para alta produtividade. |
| **Infraestrutura** | Garantir alta disponibilidade e backups (WAL Archiving). |
| **Auditoria** | Validar a imutabilidade dos logs de acesso e ações críticas. |

---

### 4. Riscos Técnicos e Mitigação

1. **Risco: Concorrência na Alocação de Leitos/Recursos.**
   * *Mitigação:* Utilização de bloqueios otimistas (*Optimistic Locking*) no PostgreSQL e transações estritas para evitar *overbooking* de camas.
2. **Risco: Gargalo de Performance em Relatórios.**
   * *Mitigação:* Uso obrigatório de **Data Mart Analítico** (réplica de leitura) para consultas pesadas de BI, isolando o tráfego transacional.
3. **Risco: Falha na Comunicação entre Módulos.**
   * *Mitigação:* Implementação do padrão **Transactional Outbox** com RabbitMQ, garantindo que eventos (ex: `AltaMedica`) sejam processados mesmo em caso de falha temporária da rede.
4. **Risco: Acesso Indevido a Dados Sensíveis.**
   * *Mitigação:* Implementação de **ABAC (Attribute-Based Access Control)**, onde o acesso é validado não apenas pelo perfil, mas pelo contexto (ex: "Médico só acede ao prontuário se o paciente estiver na sua ala").

---

### 5. Critérios de Verificação (Checklist)
* [ ] **Audit Trail:** Cada ação de escrita gera um registo imutável com `correlation_id`.
* [ ] **Segregação:** O módulo Financeiro não contém lógica de prescrição médica (comunicação via eventos).
* [ ] **Break-the-Glass:** O sistema permite acesso de emergência com registo automático de alerta para a Auditoria.
* [ ] **Disponibilidade:** Healthchecks configurados para todos os serviços (API, Redis, DB).

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional e conformidade com os fluxos definidos.

---

### 1. Plano de Testes Unitários (Backend - Spring Boot / Node.js)
**Objetivo:** Validar a lógica de negócio isolada (regras de transição de estado e cálculos).

*   **Comandos de Execução:**
    *   `mvn test` (Java) ou `npm run test:unit` (Node.js).
*   **Escopo:**
    *   **Máquinas de Estado:** Validar transições (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`). Testar exceções (ex: tentar dar alta sem prescrição).
    *   **Regras de Negócio:** Validar cálculos de prioridade (Triagem de Manchester) e validação de alçadas financeiras.
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80%.
    *   Zero falhas em testes de lógica de transição de estados.

---

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos e a persistência de dados (PostgreSQL/Redis).

*   **Comandos de Execução:**
    *   `mvn verify` (Java) ou `npm run test:integration` (Node.js).
*   **Escopo:**
    *   **Fluxo de Stock:** Validar se a baixa no stock da Farmácia dispara o evento de notificação de rutura.
    *   **Audit Trail:** Verificar se cada operação de escrita (POST/PUT/DELETE) gera um registo na tabela de auditoria com `correlation_id`.
    *   **RBAC:** Validar se um utilizador com perfil "Médico" é impedido de aceder a módulos de "Finanças" (403 Forbidden).
*   **Critérios de Conclusão:**
    *   Sucesso na persistência ACID em cenários de concorrência (ex: dois enfermeiros a tentar ocupar o mesmo leito).
    *   Logs estruturados (JSON) gerados corretamente com `correlation_id` em todas as chamadas de API.

---

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os critérios de negócio e fluxos operacionais.

*   **Cenários de Validação:**
    1.  **Fluxo de Emergência:** Simular um paciente sem identificação, realizar triagem, prescrição e desfecho (Alta/Internamento).
    2.  **Segregação de Funções (SoD):** Tentar realizar uma compra de alto valor com um perfil que não possui alçada de aprovação.
    3.  **Break-the-Glass:** Simular acesso de emergência a prontuário restrito e verificar se o alerta foi enviado para a Auditoria.
    4.  **Higienização de Leito:** Validar se o sistema bloqueia a ocupação de um leito marcado como "AGUARDANDO_HIGIENIZACAO".
*   **Critérios de Conclusão:**
    *   Validação positiva do Scrum Master em todos os fluxos críticos.
    *   Conformidade total com a matriz de permissões (RBAC) definida no documento de especificação.

---

### 4. Relatório de Bugs e Falhas (Protocolo de Report)
Qualquer falha detetada deve ser reportada seguindo o template:

*   **ID/Título:** [Módulo] - Breve descrição do erro.
*   **Severidade:** (Crítica/Alta/Média/Baixa).
*   **Passos para Reproduzir:** Lista numerada.
*   **Resultado Esperado:** O que deveria acontecer segundo a especificação.
*   **Resultado Obtido:** O que aconteceu.
*   **Evidência:** Log JSON ou print da interface.

---

**Nota:** A execução destes testes deve ser automatizada via **GitHub Actions** a cada *push* na *branch* principal, garantindo que nenhuma alteração quebre os fluxos assistenciais ou financeiros críticos.

---
