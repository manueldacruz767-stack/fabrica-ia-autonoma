# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, apresento o Backlog da **Versão 0.1 (MVP)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a **estabilidade do fluxo assistencial básico** e a **segurança da informação (RBAC/Auditoria)**.

---

### Sprint 1: Fundação, Acesso e Admissão (Duração: 2 semanas)
*Objetivo: Permitir a entrada do paciente no sistema com segurança e rastreabilidade.*

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US01 | Como Administrador, quero gerir utilizadores e perfis (RBAC) para garantir acesso seguro. | Alta | Criar perfis (Médico, Enfermeiro, Rececionista); Bloquear acesso a funcionalidades não autorizadas. |
| US02 | Como Rececionista, quero admitir um paciente (mesmo sem documentos) para iniciar o atendimento. | Alta | Gerar ID único; Permitir "Paciente Desconhecido"; Validar campos obrigatórios de identificação. |
| US03 | Como Auditor, quero que cada ação seja registada (Audit Trail) para garantir conformidade. | Alta | Logar: `user_id`, `timestamp`, `action`, `entity_id` e `ip_address` em todas as operações de escrita. |

---

### Sprint 2: Triagem e Fluxo Clínico (Duração: 2 semanas)
*Objetivo: Implementar a jornada do paciente na Urgência e o suporte à decisão médica.*

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US04 | Como Enfermeiro, quero realizar a Triagem de Manchester para definir a prioridade do paciente. | Alta | Registo de sinais vitais; Cálculo automático de prioridade; Atualização da fila de espera. |
| US05 | Como Médico, quero visualizar o prontuário e prescrever medicamentos para o paciente. | Alta | Visualizar histórico de triagem; Interface de prescrição com validação de campos; Bloqueio de prescrição sem paciente ativo. |
| US06 | Como Enfermeiro, quero visualizar as prescrições médicas para administrar medicação. | Alta | Listar prescrições pendentes; Botão "Administrado" que regista o enfermeiro e hora da execução. |

---

### Sprint 3: Gestão de Leitos e Desfecho (Duração: 2 semanas)
*Objetivo: Gerir a ocupação hospitalar e finalizar episódios de forma segura.*

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US07 | Como Enfermeiro-Chefe, quero gerir o estado dos leitos para otimizar a ocupação. | Média | Estados: `Livre`, `Ocupado`, `Higienização`, `Manutenção`; Bloqueio de alocação em leito "Sujo". |
| US08 | Como Médico, quero registar a Alta Médica para libertar o paciente. | Alta | Validação: Impedir alta se houver prescrições pendentes não administradas; Bloqueio de novas prescrições após alta. |
| US09 | Como Serviços Gerais, quero receber alerta de "Higienização Terminal" após alta. | Média | Notificação automática no dashboard de limpeza ao confirmar a alta administrativa. |

---

### Sprint 4: Apoio Logístico e BI (Duração: 2 semanas)
*Objetivo: Garantir o suporte administrativo e a visibilidade gerencial.*

| ID | História de Utilizador | Prioridade | Critérios de Aceitação |
| :--- | :--- | :--- | :--- |
| US10 | Como Enfermeiro-Chefe, quero requisitar materiais ao armazém para repor stock. | Média | Formulário de requisição; Estado: `Pendente`, `Aprovado`, `Entregue`; Baixa automática no stock do setor. |
| US11 | Como Diretor Geral, quero visualizar KPIs de urgência (tempo de espera) em dashboard. | Baixa | Gráfico de tempo médio de espera por prioridade (Manchester); Dados extraídos de base de leitura (Data Mart). |

---

### Critérios de Qualidade (Definição de Pronto - DoD)
Para que qualquer tarefa seja considerada concluída:
1. **Código:** Passou nos testes unitários e de integração (Jest/JUnit).
2. **Segurança:** O endpoint respeita a política RBAC definida no documento de arquitetura.
3. **Auditoria:** A ação gerou o registo na tabela de auditoria com os dados completos.
4. **UI/UX:** A interface segue o padrão de design responsivo e atalhos de teclado para profissionais de saúde.
5. **Documentação:** O fluxo de estado (State Machine) foi atualizado no repositório técnico.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do PostgreSQL, garantindo a integridade dos dados clínicos e administrativos.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) – ideal para formulários complexos e tipagem rigorosa.
*   **Persistência (Relacional):** Supabase (PostgreSQL) – gestão de dados ACID, auditoria e RLS (Row Level Security).
*   **Persistência (NoSQL/Logs):** MongoDB Atlas – armazenamento de logs de auditoria imutáveis e documentos clínicos não estruturados (JSONB/BSON).
*   **Cache/Mensageria:** Redis (Sessões/Rate Limiting) + RabbitMQ (Eventos de domínio/Integrações).
*   **Observabilidade:** Prometheus + Grafana.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é desenhada para permitir a extração futura de módulos críticos (ex: Urgência) para microsserviços, sem reescrita de código.

#### A. Camada de Apresentação (Frontend)
*   **SPA (Single Page Application):** Interface baseada em componentes reutilizáveis.
*   **Segurança:** JWT armazenado em *HttpOnly Cookies* com renovação automática.
*   **Comunicação:** API Gateway (Nginx) para roteamento e terminação SSL.

#### B. Camada de Aplicação (Backend - Módulos)
Cada módulo possui o seu próprio *Bounded Context* (pacotes isolados):
*   **Core Clínico:** Urgência, Internamento, Bloco, MDT.
*   **Core de Suporte:** Financeiro, RH, Logística, Manutenção.
*   **Core de Governação:** Auditoria, Jurídico, Dashboards.
*   **Comunicação:** Eventos internos via *Spring Application Events* (síncrono) ou RabbitMQ (assíncrono).

#### C. Camada de Persistência (Dados)
*   **PostgreSQL (Supabase):** Tabelas transacionais (Pacientes, Prescrições, Escalas, Estoque). Uso intensivo de *Row Level Security* (RLS) para garantir que apenas utilizadores autorizados acedam a dados de unidades específicas.
*   **MongoDB:** Armazenamento de *Audit Trails* (logs de quem alterou o quê e quando) e documentos clínicos dinâmicos.

---

### 3. Limites e Regras de Segurança (SoD)

Para garantir a **Segregação de Funções (SoD)** e a integridade, aplicamos as seguintes restrições:

1.  **Isolamento de Contexto:** O módulo de "Compras" não tem acesso direto às tabelas de "Prontuário Clínico". A comunicação é feita via interfaces de serviço bem definidas.
2.  **Trilha de Auditoria (Audit Trail):** Qualquer alteração em tabelas críticas (ex: `PrescricaoMedica`, `OrdemPagamento`) dispara um evento para o serviço de Auditoria, que persiste o estado anterior e posterior no MongoDB.
3.  **Break-the-Glass:** Implementado como um *Interceptor* no Spring Security. Se um médico aceder a um registo fora da sua alçada, o sistema exige uma justificativa textual, que é imediatamente gravada no log de auditoria e enviada para a Comissão de Ética.

---

### 4. Estratégia de Escalabilidade e Manutenção

*   **Stateless:** A API não mantém estado de sessão local. O escalonamento horizontal é feito via Kubernetes (K8s) ou instâncias Docker, balanceadas pelo Nginx.
*   **Manutenção Preventiva:** O sistema de *Jobs* (Spring Batch) monitoriza diariamente:
    *   Validade de certificados e lotes de medicamentos.
    *   Integridade de backups (WAL Archiving no PostgreSQL).
    *   SLA de chamados de manutenção de equipamentos médicos.
*   **Data Mart Analítico:** Consultas de BI (Apache Superset) são direcionadas para uma réplica de leitura do PostgreSQL, garantindo que o processamento de relatórios gerenciais não impacte a performance do atendimento clínico.

Esta arquitetura garante que o sistema seja **previsível** para a equipa de TI, **rápido** para os profissionais de saúde e **auditável** para os órgãos de controlo.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) numa abordagem de **Monólito Modular**, garantindo a conformidade com as regras de negócio e a segregação de funções (SoD) exigidas.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de domínios (Bounded Contexts) para garantir desacoplamento lógico:

```text
/src
  /modules
    /urgencia       # Triagem, Admissão, Fluxo de Manchester
    /internamento   # Gestão de Leitos, Prescrição, Alta
    /mdt            # Laboratório, Imagiologia, Farmácia
    /administrativo # RH, Financeiro, Compras, Logística
    /governanca     # Auditoria, Pareceres, Relatórios
  /shared
    /auth           # RBAC/ABAC, JWT, Sessões (Redis)
    /events         # Event Bus (RabbitMQ/Outbox)
    /database       # Configuração PostgreSQL, Migrations
    /logging        # Logs Estruturados (JSON)
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Semanas 1-4)
*   **Objetivo:** Estabelecer a base transacional e o controlo de acesso.
*   **Entregáveis:**
    *   Setup do projeto (NestJS/Fastify ou Spring Boot).
    *   Implementação do **RBAC/ABAC**: Middleware de autorização baseado em perfis (Médico, Enfermeiro, Diretor, etc.).
    *   Configuração do **Audit Trail**: Interceptador global para registo imutável de ações (`user_id`, `action`, `payload`, `timestamp`).
*   **Risco:** Falha na granularidade das permissões. *Mitigação:* Testes unitários focados na matriz de permissões (Tabela 7 do documento funcional).

#### Fase 2: Ciclo Assistencial (Semanas 5-12)
*   **Objetivo:** Digitalizar a jornada do paciente (Urgência e Internamento).
*   **Entregáveis:**
    *   Máquina de Estado para episódios (`ADMITIDO` -> `TRIAGEM` -> `ALTA`).
    *   Módulo de Prescrição Médica e Administração de Enfermagem (bloqueio de administração sem prescrição).
    *   Gestão de Leitos (bloqueio de alocação em leito "sujo").
*   **Risco:** Inconsistência de dados clínicos. *Mitigação:* Uso de transações ACID no PostgreSQL para garantir que a prescrição e a baixa de stock ocorram atomicamente.

#### Fase 3: Suporte e Governação (Semanas 13-20)
*   **Objetivo:** Implementar fluxos de aprovação (Workflow Financeiro e Logístico).
*   **Entregáveis:**
    *   Workflow de Compras (Requisição -> Validação Técnica -> Aprovação Financeira -> Compra).
    *   Módulo de Auditoria e "Break-the-Glass" (acesso de emergência com alerta automático).
    *   Dashboards de BI (Apache Superset) para KPIs hospitalares.
*   **Risco:** Gargalos na aprovação de compras. *Mitigação:* Implementar notificações assíncronas via RabbitMQ para os aprovadores.

---

### 3. Responsabilidades por Módulo

| Módulo | Responsabilidade Principal | Dependência Crítica |
| :--- | :--- | :--- |
| **Urgência/Internamento** | Médico / Enfermeiro-Chefe | Prescrição Médica |
| **MDT** | Farmacêutico / Técnico Lab | Pedido Médico |
| **Administrativo** | Diretor Adm. / Finanças | Validação Técnica (Clínica) |
| **Auditoria** | Auditor Interno / Jurídico | Logs de Auditoria (Audit Trail) |

---

### 4. Riscos Técnicos e Mitigação

1.  **Integridade do Prontuário:** O risco de perda de dados clínicos é crítico.
    *   *Mitigação:* Implementar **Event Sourcing** ou **Audit Trail** rigoroso para que qualquer alteração em prescrições seja rastreável.
2.  **Performance em Consultas Pesadas:** Relatórios de BI podem travar o sistema.
    *   *Mitigação:* Utilizar **Réplica de Leitura** (Read Replica) no PostgreSQL para consultas analíticas, isolando o tráfego transacional.
3.  **Disponibilidade:** Queda do sistema em ambiente hospitalar é inaceitável.
    *   *Mitigação:* Arquitetura Stateless com Load Balancer e monitorização proativa (Prometheus/Grafana) para detetar latência antes da falha.
4.  **Segregação de Funções (SoD):** Risco de um utilizador aprovar a sua própria compra.
    *   *Mitigação:* Implementar validação de `user_id` no backend que impede que o criador de uma requisição seja o mesmo que a aprova (verificação de `created_by` vs `approved_by`).

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O log de auditoria regista o `correlation_id` da transação?
*   [ ] O fluxo de "Break-the-Glass" dispara alerta para a Auditoria?
*   [ ] O sistema impede a alta administrativa sem alta médica?
*   [ ] As permissões RBAC estão validadas para os 8 perfis definidos?
*   [ ] Existe um plano de backup automático testado (WAL Archiving)?

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), focado na integridade transacional, conformidade com as regras de negócio (RBAC) e resiliência do sistema.

---

### 1. Testes Unitários (Nível de Componente)
**Objetivo:** Validar a lógica isolada de cada módulo (Backend Java/Spring Boot).

*   **Comandos/Ações:**
    *   `mvn test` (ou equivalente para NestJS) com cobertura mínima de 80% de *branch coverage*.
    *   Testar transições de **Máquinas de Estado**: Validar se um episódio de urgência transita corretamente de `AGUARDANDO_TRIAGEM` para `EM_ATENDIMENTO` e bloqueia transições inválidas (ex: `ALTA_MEDICA` para `EM_TRIAGEM`).
    *   Testar **Regras de Negócio (RBAC)**: Validar se métodos de serviço lançam `AccessDeniedException` quando chamados por perfis sem autorização (ex: Médico tentando aceder a módulo financeiro).
*   **Critérios de Conclusão:** 100% de sucesso nos testes unitários; ausência de *code smells* críticos detectados por análise estática (SonarQube).

---

### 2. Testes de Integração (Nível de Fluxo)
**Objetivo:** Validar a comunicação entre módulos e a persistência de dados.

*   **Comandos/Ações:**
    *   **Simulação de Mensageria:** Disparar evento `AltaMedicaRegistada` e verificar se o RabbitMQ/Kafka entrega a mensagem para os módulos de `HigienizacaoLeito` e `AltaAdministrativa`.
    *   **Integridade ACID (PostgreSQL):** Executar transações concorrentes de alocação de leitos para garantir que não ocorra *overbooking* (o mesmo leito atribuído a dois pacientes).
    *   **Trilha de Auditoria:** Realizar uma alteração de prescrição médica e verificar se o registro na tabela `logs_auditoria` contém `utilizador_id`, `timestamp` e `ip_origem` corretos.
*   **Critérios de Conclusão:** Sucesso na persistência transacional; validação da consistência de dados entre o banco principal e a réplica de leitura (Data Mart).

---

### 3. Testes de Aceitação (Critérios do Scrum Master)
**Objetivo:** Validar se o sistema entrega valor operacional conforme a jornada clínica.

*   **Cenários de Validação:**
    *   **Cenário 1 (Break-the-Glass):** Médico de urgência acede a prontuário restrito. **Critério:** O sistema deve permitir o acesso, mas disparar um alerta imediato para a Auditoria Interna.
    *   **Cenário 2 (Fluxo de Compras):** Solicitação de material de alto valor. **Critério:** O sistema deve bloquear a emissão da ordem de compra enquanto não houver parecer eletrónico do Jurídico e da Auditoria.
    *   **Cenário 3 (Segregação de Funções - SoD):** Utilizador com perfil "Compras" tenta aprovar o seu próprio pedido. **Critério:** O sistema deve impedir a ação por violação de política de segregação.
*   **Critérios de Conclusão:** Aprovação formal do Scrum Master após demonstração de que os fluxos de trabalho (Assistencial, Logístico e Financeiro) respeitam as alçadas e permissões definidas na Matriz RBAC.

---

### 4. Reporte de Bugs e Falhas
Para qualquer desvio detetado, o reporte deve seguir o padrão:

1.  **ID do Bug:** [HIS-XXX]
2.  **Severidade:** (Crítica/Alta/Média/Baixa)
3.  **Passos para Reproduzir:** (Sequência exata de ações no sistema)
4.  **Comportamento Esperado:** (Conforme especificação funcional)
5.  **Comportamento Atual:** (Evidência do erro/log)
6.  **Evidência:** (Screenshot ou JSON de erro do log estruturado)

**Nota:** Nenhuma funcionalidade será enviada para produção sem a evidência de que os testes de regressão foram executados com sucesso após a correção de qualquer bug reportado.

---
