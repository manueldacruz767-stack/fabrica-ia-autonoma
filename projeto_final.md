# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** para o Sistema de Gestão Hospitalar (HIS). O foco desta sprint é garantir a base de autenticação, a jornada clínica de urgência e a gestão de leitos, pilares críticos para o funcionamento hospitalar.

---

### Sprint 1: Fundação e Fluxo de Urgência
**Objetivo:** Estabelecer a infraestrutura de segurança (RBAC) e permitir o ciclo completo de atendimento na Urgência.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| **US01** | Como utilizador, quero autenticar-me com controlo de acesso (RBAC). | Alta | Login funcional; Permissões segregadas por perfil (Médico, Enfermeiro, Admin); Logout seguro. |
| **US02** | Como rececionista, quero admitir um paciente na Urgência. | Alta | Criação de episódio; Registo de paciente (ou "Desconhecido"); Geração de ID único. |
| **US03** | Como enfermeiro, quero realizar a triagem de Manchester. | Alta | Registo de sinais vitais; Classificação de risco; Priorização automática na fila. |
| **US04** | Como médico, quero prescrever medicação e solicitar exames. | Alta | Seleção de fármacos/exames; Assinatura digital do médico; Bloqueio de prescrição sem triagem. |
| **US05** | Como enfermeiro, quero administrar medicação prescrita. | Alta | Visualização de prescrição ativa; Registo de administração; Baixa automática no stock do setor. |

---

### Sprint 2: Internamento e Gestão de Ativos
**Objetivo:** Implementar a gestão de leitos e o fluxo de alta, garantindo a integração com serviços de apoio.

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| **US06** | Como gestor de leitos, quero alocar um paciente a uma cama. | Alta | Verificação de disponibilidade; Bloqueio de leito ocupado; Filtro por especialidade. |
| **US07** | Como médico, quero registar a Alta Clínica. | Média | Bloqueio de novas prescrições; Geração de sumário de alta; Notificação para alta administrativa. |
| **US08** | Como equipa de limpeza, quero receber alerta de higienização. | Média | Mudança de estado do leito para "Higienização"; Notificação via sistema; Liberação após confirmação. |
| **US09** | Como auditor, quero consultar a trilha de auditoria (Audit Trail). | Alta | Registo imutável de ações (quem, quando, o quê); Pesquisa por ID de utilizador ou episódio. |

---

### Critérios de Aceitação Transversais (Definição de Pronto)
Para que qualquer tarefa seja considerada concluída, deve cumprir:
1. **Segurança:** O acesso segue rigorosamente a matriz RBAC definida no documento de especificação.
2. **Auditoria:** Toda a ação de escrita (CUD) gera um registo na tabela de auditoria com `correlation_id`.
3. **Persistência:** Dados críticos (prescrições, triagem) respeitam propriedades ACID do PostgreSQL.
4. **Observabilidade:** Logs estruturados (JSON) gerados para cada transação de negócio.
5. **UI/UX:** Interface responsiva com os códigos visuais de prioridade (ex: cores da Triagem de Manchester).

---

### Planeamento de Sprints
* **Sprint 1 (2 semanas):** Foco em US01, US02, US03, US04, US05. (Infraestrutura de base e atendimento imediato).
* **Sprint 2 (2 semanas):** Foco em US06, US07, US08, US09. (Gestão de internamento e conformidade).

**Nota do Scrum Master:** A prioridade foi definida para garantir que o "Ciclo Assistencial" (Core Clínico) seja funcional antes de avançar para módulos administrativos complexos (como compras ou RH), minimizando riscos de indisponibilidade clínica.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do Frontend moderno, garantindo escalabilidade e facilidade de manutenção.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) - Ideal para formulários complexos e gestão de estado.
*   **Persistência (Relacional):** **Supabase (PostgreSQL)** – Utilizado para dados transacionais críticos (pacientes, prescrições, escalas, financeiro) devido à sua conformidade ACID e suporte a JSONB.
*   **Persistência (NoSQL/Logs):** **MongoDB Atlas** – Armazenamento de logs de auditoria, histórico de telemetria de sinais vitais e documentos clínicos não estruturados.
*   **Cache/Filas:** Redis (Sessões e Painéis de Senhas) + RabbitMQ (Mensageria assíncrona entre módulos).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura segue o padrão de *Clean Architecture* para isolar as regras de negócio das tecnologias de infraestrutura.

#### A. Camada de Apresentação (Frontend)
*   **Componentes:** SPA (Single Page Application) com roteamento baseado em permissões (RBAC).
*   **Comunicação:** REST API protegida por JWT (JSON Web Tokens) e WebSockets para atualizações em tempo real (ex: painel de urgência).

#### B. Camada de Aplicação (API Gateway / Backend)
*   **Módulos (Bounded Contexts):**
    *   `UrgenciaModule`: Triagem e fluxo de atendimento.
    *   `InternamentoModule`: Gestão de leitos e Bloco Operatório.
    *   `LogisticaModule`: Gestão de stocks e compras.
    *   `GovernaçãoModule`: Auditoria e relatórios gerenciais.
*   **Segurança:** Spring Security com RBAC (Role-Based Access Control) e ABAC (Attribute-Based Access Control).

#### C. Camada de Domínio (Core)
*   **Máquinas de Estado:** Implementadas via *Spring State Machine* para garantir que um paciente não salte etapas (ex: `Triagem` -> `Atendimento` -> `Alta`).
*   **Regras de Negócio:** Validações de integridade clínica e financeira.

#### D. Camada de Infraestrutura (Persistência)
*   **PostgreSQL (Supabase):** Repositório principal. Utiliza *Row Level Security* (RLS) para garantir que um setor só aceda aos dados que lhe competem.
*   **MongoDB:** Armazena o *Audit Trail* (trilha imutável de ações dos utilizadores).
*   **Transactional Outbox:** Garante que eventos (ex: `AltaMedicaRegistada`) sejam disparados apenas se a transação no banco for concluída com sucesso.

---

### 3. Limites e Segregação de Funções (SoD)

Para cumprir a regra de **Segregação de Funções**, a arquitetura impõe limites de acesso:

1.  **Isolamento de Contexto:** O módulo de `Compras` não possui dependência direta com o `Prontuário Clínico`. A comunicação ocorre via eventos assíncronos (RabbitMQ).
2.  **Trilha de Auditoria:** Qualquer alteração em tabelas críticas (Financeiro/Clínico) dispara um *trigger* que envia o log para o MongoDB. Este log é assinado digitalmente para garantir a imutabilidade.
3.  **Break-the-Glass:** Implementado como um *Interceptor* no Spring Security. Quando acionado, o sistema eleva o nível de log para `CRITICAL` e notifica imediatamente a Auditoria Interna via serviço de mensageria.

---

### 4. Diagrama de Fluxo de Dados (Resumo)

1.  **Entrada:** Utilizador (Médico/Enfermeiro) autentica via Angular.
2.  **Processamento:** O Spring Boot valida o token e a permissão (RBAC).
3.  **Persistência:**
    *   Dados estruturados (Paciente, Prescrição) -> **PostgreSQL**.
    *   Logs de Auditoria (Quem, Quando, O Quê) -> **MongoDB**.
4.  **Integração:** Eventos de "Baixa de Stock" ou "Alerta de Manutenção" são publicados no **RabbitMQ** para consumo pelos módulos de Logística e Engenharia Clínica.
5.  **Monitoramento:** Métricas de latência e erros são exportadas para o **Prometheus/Grafana**.

Esta arquitetura garante que, caso o hospital cresça, módulos específicos (como o de Imagiologia, que consome muitos recursos) possam ser extraídos para microsserviços sem comprometer a integridade do núcleo transacional.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) em fases lógicas, respeitando a arquitetura de **Monólito Modular** e as regras de **Segregação de Funções (SoD)**.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A organização do projeto seguirá o padrão de domínios para garantir o desacoplamento:

```text
/src
  /modules
    /urgencia        # Triagem, Episódios, Fluxo de Manchester
    /internamento    # Gestão de Leitos, Prescrição, Alta
    /mdt             # Laboratório, Imagiologia, Farmácia
    /administrativo  # RH, Compras, Financeiro, Logística
    /governacao      # Auditoria, Pareceres, Dashboards
  /shared
    /auth            # RBAC/ABAC, JWT, Sessões (Redis)
    /audit           # Middleware de Trilha de Auditoria Imutável
    /messaging       # Eventos de Domínio (RabbitMQ/Outbox)
  /config            # Configurações de infraestrutura
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Configurar o core, autenticação e trilha de auditoria.
*   **Ficheiros:** `AuthService.ts` (RBAC), `AuditInterceptor.ts` (Logs estruturados), `DatabaseConfig.ts` (PostgreSQL/Particionamento).
*   **Responsabilidade:** Arquiteto de Software e Tech Lead.

#### Fase 2: Ciclo Assistencial (Sprint 3-6)
*   **Objetivo:** Implementar o fluxo de Urgência e Internamento.
*   **Ficheiros:** `StateMachines.ts` (Transições de estados clínicos), `BedManager.ts` (Gestão de leitos), `PrescriptionService.ts`.
*   **Responsabilidade:** Desenvolvedores Backend (Node.js/TS).

#### Fase 3: Logística e Suporte (Sprint 7-9)
*   **Objetivo:** Fluxo de compras, aprovações e stock.
*   **Ficheiros:** `WorkflowEngine.ts` (Aprovações por alçada), `InventoryService.ts`.
*   **Responsabilidade:** Desenvolvedores Backend e Analistas de Negócio.

#### Fase 4: Observabilidade e BI (Sprint 10+)
*   **Objetivo:** Dashboards, métricas e logs.
*   **Ficheiros:** `PrometheusMetrics.ts`, `SupersetConnection.sql` (Réplica de leitura).
*   **Responsabilidade:** DevOps e Engenheiros de Dados.

---

### 3. Responsabilidades por Perfil

| Perfil | Responsabilidade Principal |
| :--- | :--- |
| **Tech Lead** | Definição de contratos de interface entre módulos e revisão de segurança. |
| **Backend Dev** | Implementação de Máquinas de Estado e lógica de transações ACID. |
| **Frontend Dev** | Criação de formulários reativos (Angular) e atalhos de teclado clínicos. |
| **DevOps** | Configuração do CI/CD, monitorização (Prometheus) e backups (WAL). |
| **Auditor/QA** | Validação da SoD (Segregação de Funções) e testes de "Break-the-Glass". |

---

### 4. Riscos Técnicos e Mitigação

1. **Risco: Concorrência na Alocação de Leitos**
   *   *Mitigação:* Utilizar bloqueios otimistas (`optimistic locking`) no PostgreSQL para evitar que dois utilizadores aloquem o mesmo leito simultaneamente.
2. **Risco: Falha na Consistência de Eventos (Outbox)**
   *   *Mitigação:* Implementar o padrão *Transactional Outbox*. O evento só é enviado ao RabbitMQ se a transação do banco for confirmada.
3. **Risco: Performance em Relatórios Pesados**
   *   *Mitigação:* Utilizar uma réplica de leitura do PostgreSQL para o Apache Superset, isolando o tráfego de BI do tráfego transacional.
4. **Risco: Acesso Indevido (Privilégios)**
   *   *Mitigação:* Implementar RBAC rigoroso com *middleware* de verificação em cada rota, validando o `perfil_ativo` contra a `unidade_organizacional` do utilizador.

---

### 5. Verificação de Conformidade
*   **Auditoria:** Cada alteração deve disparar um evento para o módulo de `Auditoria`, registando o `correlation_id`.
*   **Saúde:** Healthchecks (`/health`) devem verificar a conectividade com Redis, RabbitMQ e PostgreSQL.
*   **Segurança:** Testes automatizados de *Penetration Testing* focados em *Broken Access Control* (tentativa de acesso de um Médico a funções de Finanças).

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional e conformidade com os fluxos definidos.

---

### 1. Testes Unitários (Nível de Componente/Serviço)
**Objetivo:** Validar a lógica de negócio isolada (ex: máquinas de estado, cálculos de triagem).

*   **Comandos de Execução:**
    *   `mvn test` (Backend Spring Boot) ou `npm run test:unit` (NestJS).
*   **Critérios de Conclusão:**
    *   Cobertura de código mínima de 80% em classes de domínio.
    *   Validação de transições de estados (ex: `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO` deve falhar se o perfil não for `MÉDICO`).
    *   Cálculo correto de prioridade na Triagem de Manchester baseado nos sinais vitais inseridos.

### 2. Testes de Integração (Nível de Módulo/API)
**Objetivo:** Validar a comunicação entre módulos (ex: Prescrição Médica -> Baixa na Farmácia).

*   **Comandos de Execução:**
    *   `mvn verify -Pintegration-tests` ou `npm run test:e2e`.
*   **Critérios de Conclusão:**
    *   **Fluxo de Stock:** A baixa de um medicamento na Farmácia deve ser refletida instantaneamente no stock do setor após a administração pelo enfermeiro.
    *   **Trilha de Auditoria:** Toda operação de escrita (POST/PUT/DELETE) deve gerar um registo na tabela `audit_trail` contendo `user_id`, `timestamp` e `ip_origem`.
    *   **Mensageria:** Garantir que o evento `AltaMedicaRegistada` dispara a notificação para o serviço de `HigienizacaoLeito` via RabbitMQ/Kafka.

### 3. Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o sistema cumpre as necessidades operacionais e regras de negócio (RBAC/SoD).

*   **Comandos de Execução:**
    *   Execução de scripts de BDD (Cucumber/Gherkin) via `npm run test:acceptance`.
*   **Critérios de Conclusão:**
    *   **Segregação de Funções (SoD):** O sistema deve bloquear a aprovação de uma compra pelo mesmo utilizador que a solicitou (teste de permissão negativa).
    *   **Break-the-Glass:** Validar que, em caso de emergência, o acesso a dados restritos exige uma justificativa obrigatória e dispara alerta para a Auditoria Interna.
    *   **Fluxo de Alta:** O sistema deve impedir a `Alta Administrativa` se o campo `Alta Médica` no prontuário não estiver preenchido e assinado digitalmente.

---

### 4. Checklist de Qualidade (QA Gate)
Antes de qualquer envio para produção, os seguintes pontos devem ser validados:

1.  **Segurança (RBAC):** Nenhuma API de gestão financeira ou clínica responde a utilizadores sem o *scope* ou *role* adequado.
2.  **Persistência:** Verificação de que as tabelas de auditoria não estão a sofrer *locks* de leitura durante picos de escrita.
3.  **Observabilidade:** Logs JSON gerados em todas as camadas contêm o `correlation_id` para rastreio de ponta a ponta.
4.  **Performance:** O tempo de resposta para a triagem de urgência deve ser inferior a 200ms sob carga simulada de 500 utilizadores simultâneos.

**Relatório de Bugs:** Qualquer falha detetada nestes testes deve ser reportada no sistema de *Issue Tracking* com o log de erro, o `correlation_id` e o passo a passo para reprodução.

---
