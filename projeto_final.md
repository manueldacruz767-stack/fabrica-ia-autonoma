# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a base de autenticação, o fluxo de admissão de pacientes e a infraestrutura de auditoria, essenciais para a operação clínica e conformidade.

---

### Sprint 1: Fundação, Segurança e Identidade (2 semanas)
*Objetivo: Estabelecer o ambiente de desenvolvimento, autenticação e gestão de utilizadores.*

1. **US01: Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Utilizador deve autenticar-se via login/password (integrado com LDAP/AD).
     - O sistema deve validar o perfil (Médico, Enfermeiro, Admin, etc.) e restringir o acesso aos módulos conforme a matriz de permissões.
     - Sessões devem ser geridas via Redis para garantir escalabilidade.

2. **US02: Gestão de Unidades Organizacionais e Perfis**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - CRUD de unidades (Urgência, UCI, etc.) e perfis de utilizadores.
     - Associação de profissionais às suas respetivas direções (Clínica, Enfermagem, Administrativa).

---

### Sprint 2: Ciclo Assistencial - Admissão e Triagem (2 semanas)
*Objetivo: Permitir a entrada do paciente no sistema e a classificação de risco.*

3. **US03: Admissão de Paciente (Urgência)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Registo de paciente com dados básicos ou "Paciente Desconhecido" (ficha provisória).
     - Geração de número de episódio único.
     - Validação de estado inicial `ADMITIDO`.

4. **US04: Triagem de Manchester (Enfermagem)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Registo de sinais vitais e queixa principal.
     - Atribuição automática de cor de prioridade (Manchester).
     - Mudança de estado do episódio para `AGUARDANDO_MEDICO`.

---

### Sprint 3: Auditoria e Infraestrutura Crítica (2 semanas)
*Objetivo: Garantir a conformidade legal e a integridade dos dados.*

5. **US05: Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Interceptor global que regista: `utilizador_id`, `acao`, `dados_anteriores`, `dados_novos` e `timestamp`.
     - Logs estruturados em JSON para integração com stack de observabilidade.

6. **US06: Máquina de Estado do Episódio Clínico**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Implementação da lógica de transição de estados (ex: não permitir `ALTA` sem registo de `DESFECHO`).
     - Bloqueio de ações inválidas conforme o perfil do utilizador.

---

### Sprint 4: Gestão de Recursos e Logística Básica (2 semanas)
*Objetivo: Suporte à operação diária de enfermagem e gestão de leitos.*

7. **US07: Gestão de Leitos (Alocação)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Visualização do mapa de leitos (Livre, Ocupado, Higienização).
     - Bloqueio de alocação em leitos com estado `AGUARDANDO_HIGIENIZACAO`.

8. **US08: Requisição Interna de Material**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Enfermeiro-Chefe pode solicitar material ao armazém.
     - Sistema valida se o utilizador pertence ao setor solicitante.

---

### Resumo do Backlog (Versão 0.1)

| ID | História de Utilizador | Prioridade | Sprint |
| :--- | :--- | :--- | :--- |
| US01 | Autenticação e RBAC | Alta | 1 |
| US02 | Gestão de Unidades e Perfis | Alta | 1 |
| US03 | Admissão de Paciente | Alta | 2 |
| US04 | Triagem de Manchester | Alta | 2 |
| US05 | Trilha de Auditoria | Alta | 3 |
| US06 | Máquina de Estado (Episódios) | Média | 3 |
| US07 | Gestão de Leitos | Média | 4 |
| US08 | Requisição de Material | Média | 4 |

**Notas do Scrum Master:**
- Os critérios de aceitação foram desenhados para serem testáveis via testes de integração (Spring Boot/JUnit) e testes de interface (Angular/Cypress).
- A **Segregação de Funções (SoD)** será validada em cada US que envolva aprovações financeiras ou clínicas.
- A comunicação entre agentes será feita via eventos de domínio (RabbitMQ) para garantir o desacoplamento conforme a arquitetura modular recomendada.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do Frontend moderno, garantindo manutenibilidade a longo prazo.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) com Angular Material (componentes corporativos).
*   **Base de Dados Relacional:** **Supabase (PostgreSQL)**. Utilização de *Row Level Security* (RLS) para garantir que cada unidade hospitalar ou setor aceda apenas aos seus dados.
*   **Base de Dados NoSQL/Logs:** **MongoDB Atlas**. Armazenamento de logs de auditoria imutáveis, sinais vitais em tempo real e documentos clínicos semi-estruturados (JSONB).
*   **Cache/Mensageria:** Redis (sessões e filas rápidas) + RabbitMQ (eventos de domínio e integração HL7/FHIR).
*   **Observabilidade:** Stack Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é desenhada para permitir o desacoplamento lógico, facilitando a migração para microsserviços no futuro.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Interface otimizada para tablets e desktops.
*   **State Management:** NgRx para gestão de estados complexos (ex: triagem de urgência).
*   **Segurança:** Autenticação via JWT com integração RBAC (Role-Based Access Control).

#### B. Camada de Aplicação (Backend - Módulos)
Cada módulo opera como um *Bounded Context* independente:
1.  **Core Clínico:** Urgência, Internamento, Bloco, MDT.
2.  **Core Administrativo:** RH, Finanças, Compras, Logística.
3.  **Core de Governação:** Auditoria, Jurídico, KPI Dashboards.

#### C. Camada de Domínio e Regras de Negócio
*   **Máquinas de Estado:** Implementadas via Spring State Machine para garantir que um paciente não salte etapas (ex: `Triagem` -> `Atendimento`).
*   **Event-Driven:** Uso de *Domain Events* para comunicação entre módulos (ex: `AltaMedicaRegistada` dispara `HigienizacaoLeito`).

#### D. Camada de Persistência (Híbrida)
*   **PostgreSQL (Supabase):** Dados transacionais (ACID), escalas, prontuários, faturas.
*   **MongoDB:** Logs de auditoria, histórico de sinais vitais, documentos clínicos dinâmicos.

---

### 3. Limites e Segregação de Responsabilidades

Para garantir a integridade do sistema, aplicamos os seguintes limites:

1.  **Segregação de Funções (SoD):** O código de autorização verifica o `Perfil_Ativo` antes de qualquer transação financeira ou clínica. O utilizador que solicita a compra não é o que aprova o empenho.
2.  **Audit Trail:** Interceptadores globais no Spring Boot capturam todas as operações de escrita, persistindo-as no MongoDB com `correlation_id`, `utilizador_id` e `timestamp`.
3.  **Contingência (Break-the-Glass):** Serviço de segurança que permite acesso temporário a dados restritos em emergências, disparando um evento de auditoria prioritário para a Direção Geral.
4.  **Isolamento de Leitura:** Relatórios de BI (Apache Superset) conectam-se exclusivamente a uma réplica de leitura do PostgreSQL, garantindo que consultas pesadas não degradem a performance do atendimento clínico.

---

### 4. Checklist de Escalabilidade
*   **Stateless:** APIs não mantêm estado; sessões são geridas pelo Redis.
*   **Containerização:** Aplicação empacotada em Docker, pronta para orquestração via Kubernetes.
*   **CI/CD:** Pipeline automatizado com GitHub Actions (Testes unitários + Análise estática de segurança SonarQube).

Esta arquitetura garante que o sistema seja **previsível** para o médico, **auditável** para a direção e **escalável** para o crescimento da infraestrutura hospitalar.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do **Sistema de Gestão Hospitalar (HIS)**, seguindo a arquitetura de Monólito Modular.

---

### 1. Estrutura de Diretórios (Modular Monolith)
O projeto será estruturado para garantir o desacoplamento lógico entre domínios:

```text
/src
  /modules
    /urgencia         # Triagem, Fluxo de Pacientes
    /ambulatorio      # Consultas, Agendamento
    /internamento     # Gestão de Leitos, Bloco, UCI
    /mdt              # Laboratório, Imagiologia, Farmácia
    /administrativo   # RH, Finanças, Compras, Logística
    /governacao       # Auditoria, Relatórios, Ética
  /shared             # Kernel: Auth, Logging, EventBus, AuditTrail
  /infrastructure     # Configs: Postgres, Redis, RabbitMQ
```

---

### 2. Plano de Implementação em Fases

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer o *core* de segurança e a infraestrutura de dados.
*   **Entregáveis:**
    *   Configuração do **PostgreSQL** com particionamento para `audit_logs`.
    *   Implementação do **Middleware de Auditoria (Audit Trail)**: Intercetor global que captura `user_id`, `action` e `payload` antes de qualquer transação.
    *   Sistema **RBAC/ABAC**: Definição das tabelas de utilizadores, perfis e permissões granulares.
*   **Risco:** Falha na integridade da trilha de auditoria. *Mitigação:* Uso de transações atómicas (ACID) entre a operação e o log.

#### Fase 2: Ciclo Assistencial - Urgência e Triagem (Sprint 3-5)
*   **Objetivo:** Implementar o fluxo crítico de vida ou morte.
*   **Entregáveis:**
    *   Máquina de Estado: `ADMITIDO` -> `TRIAGEM` -> `ATENDIMENTO`.
    *   Funcionalidade "Break-the-Glass": Acesso de emergência com registo forçado.
*   **Risco:** Latência no sistema de triagem. *Mitigação:* Cache de prioridades em **Redis**.

#### Fase 3: Gestão de Leitos e Logística Interna (Sprint 6-8)
*   **Objetivo:** Otimizar a ocupação hospitalar e o consumo de recursos.
*   **Entregáveis:**
    *   Módulo de `Gestão de Leitos`: Bloqueio de ocupação em leitos com estado `HIGIENIZACAO`.
    *   Workflow de `Requisição Interna`: Integração entre Enfermagem e Farmácia/Armazém.
*   **Risco:** Rutura de stock em setores críticos. *Mitigação:* Alertas proativos via RabbitMQ.

#### Fase 4: Governação e BI (Sprint 9+)
*   **Objetivo:** Visibilidade gerencial e conformidade.
*   **Entregáveis:**
    *   Data Mart para relatórios (separado do transacional).
    *   Dashboard de KPIs (Tempo de espera, Taxa de ocupação).

---

### 3. Responsabilidades Técnicas (Matriz de Ação)

| Componente | Responsabilidade | Tecnologia |
| :--- | :--- | :--- |
| **API Backend** | Garantir transacionalidade ACID e integridade. | Node.js (Fastify) / TS |
| **Audit Trail** | Imutabilidade dos registos de acesso. | PostgreSQL (JSONB) |
| **Eventos** | Desacoplamento entre módulos (ex: Alta -> Limpeza). | RabbitMQ |
| **Frontend** | Interfaces de baixa carga cognitiva (Triagem/Prescrição). | Angular |
| **Observabilidade** | Monitorização de latência e erros 5xx. | Prometheus/Grafana |

---

### 4. Riscos Técnicos e Mitigação

1.  **Concorrência de Acesso (Leitos/Medicamentos):**
    *   *Risco:* Dois médicos prescreverem o mesmo leito ou stock insuficiente.
    *   *Mitigação:* Uso de **Locking Otimista** (versão de registo) no PostgreSQL para todas as operações de alocação.
2.  **Performance em Consultas Complexas:**
    *   *Risco:* Relatórios de auditoria lentos impactando o atendimento.
    *   *Mitigação:* **CQRS (Command Query Responsibility Segregation)**: Operações de escrita no banco principal, leitura de relatórios numa réplica ou *Data Mart*.
3.  **Segregação de Funções (SoD):**
    *   *Risco:* Utilizador com privilégios excessivos.
    *   *Mitigação:* Implementação de *Middleware* de validação de *claims* de utilizador em cada endpoint, validando se o `perfil_ativo` possui permissão para a `acao` específica.

---

### 5. Critérios de Verificação (Definition of Done)
*   **Segurança:** Nenhum endpoint de negócio é acessível sem token JWT válido e verificação RBAC.
*   **Auditoria:** Qualquer alteração em dados sensíveis (prescrições, movimentos de stock) gera obrigatoriamente um log imutável.
*   **Performance:** Healthchecks respondem em < 100ms; transações críticas garantem consistência ACID.
*   **Usabilidade:** Fluxos de triagem e prescrição validados por testes de interface (E2E) com foco em redução de cliques.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade com as regras de negócio (RBAC) e resiliência do sistema.

---

### 1. Testes Unitários (Nível de Código)
**Objetivo:** Validar a lógica de negócio isolada (serviços, máquinas de estado e validadores).

*   **Comandos/Foco:**
    *   `mvn test` (Java/Spring) ou `npm test` (NestJS/TS).
    *   Testar transições de estados (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`) garantindo que estados inválidos lancem exceções.
    *   Validar regras de cálculo de stock (ex: não permitir stock negativo).
    *   Validar lógica de permissões (RBAC) em métodos de serviço.
*   **Critérios de Conclusão:**
    *   Cobertura de código > 80% nas classes de domínio.
    *   Zero falhas em testes de lógica de negócio.

### 2. Testes de Integração (Nível de Módulos)
**Objetivo:** Validar a comunicação entre componentes (API, Banco de Dados, Mensageria).

*   **Comandos/Foco:**
    *   `docker-compose up -d` (subir ambiente isolado com PostgreSQL e RabbitMQ).
    *   Testar a persistência com `Transactional Outbox`: verificar se um evento é gravado na tabela de *outbox* ao salvar uma `AltaMedica`.
    *   Testar a integração com o Redis: verificar se o cache de permissões é invalidado após alteração de perfil no banco.
    *   Testar endpoints de API com `RestAssured` ou `Supertest` para validar contratos JSON.
*   **Critérios de Conclusão:**
    *   Sucesso na comunicação assíncrona (ex: `AltaMedica` dispara `HigienizacaoLeito`).
    *   Consistência ACID verificada em operações de alocação de leitos (evitar *race conditions*).

### 3. Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o software cumpre os fluxos operacionais definidos no documento de arquitetura.

*   **Cenários de Validação:**
    *   **Cenário 1 (Segregação de Funções):** Tentar realizar uma compra de alto valor com perfil "Enfermeiro-Chefe" e verificar bloqueio (deve retornar 403 Forbidden).
    *   **Cenário 2 (Break-the-Glass):** Aceder a prontuário restrito com perfil "Médico" em emergência; verificar se o log de auditoria regista a justificação e dispara alerta.
    *   **Cenário 3 (Fluxo de Leito):** Tentar alocar um paciente num leito com estado `AGUARDANDO_HIGIENIZACAO`; o sistema deve impedir a ação até que o estado mude para `LIVRE`.
*   **Critérios de Conclusão:**
    *   Todos os fluxos críticos (Urgência, Internamento, Compras) validados conforme a matriz de permissões.
    *   Trilha de auditoria (Audit Trail) gerada com sucesso para todas as alterações de estado.

### 4. Plano de Reporte de Bugs
Qualquer falha detetada deve ser reportada seguindo o padrão:
1.  **ID do Caso de Teste:** (Ex: TC-URG-001)
2.  **Passo a Passo:** Sequência de ações que causou a falha.
3.  **Resultado Esperado:** Conforme especificação funcional.
4.  **Resultado Obtido:** Comportamento real do sistema (incluir logs JSON).
5.  **Severidade:** (Crítica, Alta, Média, Baixa).

---
*Nota: Este plano deve ser executado em ambiente de Staging antes de qualquer promoção para produção. A conformidade com as regras de negócio é a prioridade absoluta para a segurança do paciente.*

---
