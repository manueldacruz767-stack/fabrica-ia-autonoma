# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como **Scrum Master**, analisei a documentação técnica e funcional do Sistema de Gestão Hospitalar (HIS) para estruturar a **Versão 0.1 (MVP)**. O foco desta versão é garantir a espinha dorsal clínica e a segurança do paciente, respeitando a arquitetura de monólito modular e a segregação de funções (RBAC).

---

### Planeamento da Versão 0.1 (MVP)
**Objetivo:** Estabelecer o fluxo assistencial básico (Admissão -> Triagem -> Atendimento -> Prescrição) com trilha de auditoria e controlo de acesso.

#### Sprint 1: Infraestrutura Base e Autenticação (Duração: 2 semanas)
*Foco: Setup do ambiente e segurança.*

1. **US01 - Configuração do Ambiente e CI/CD**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Docker Compose funcional (PostgreSQL, Redis, App); Pipeline de CI configurado com testes unitários básicos.
2. **US02 - Gestão de Acessos (RBAC)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Implementação de perfis (Médico, Enfermeiro, Rececionista); Login seguro; Middleware de autorização bloqueando acessos não autorizados.
3. **US03 - Trilha de Auditoria (Audit Trail)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Interceptor global que regista `user_id`, `action`, `timestamp` e `entity_id` em todas as operações de escrita no banco.

#### Sprint 2: Fluxo de Urgência (Duração: 3 semanas)
*Foco: Ciclo assistencial de emergência.*

4. **US04 - Admissão de Paciente (Urgência)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Registo de paciente (incluindo "Desconhecido"); Geração de número de episódio único; Estado inicial `ADMITIDO`.
5. **US05 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Registo de sinais vitais; Seleção de cor de prioridade; Transição de estado para `AGUARDANDO_MEDICO`.
6. **US06 - Atendimento Médico e Prescrição**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Registo de anamnese; Prescrição de medicação (com validação de dose); Transição para `EM_ATENDIMENTO`.

#### Sprint 3: Execução e Desfecho (Duração: 3 semanas)
*Foco: Enfermagem e alta hospitalar.*

7. **US07 - Administração de Medicação (Enfermagem)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:** Listagem de prescrições ativas; Registo de administração (checagem); Bloqueio de administração sem prescrição válida.
8. **US08 - Desfecho Clínico (Alta)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:** Emissão de sumário de alta; Bloqueio de novas prescrições; Transição para `ENCERRADO`.
9. **US09 - Gestão de Leitos (Internamento)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:** Visualização de mapa de camas; Alteração de estado (Livre/Ocupado/Higienização); Bloqueio de alocação em leito "Sujo".

---

### Critérios de Aceitação Transversais (Obrigatórios para todos os itens)
*   **Rastreabilidade:** Todas as ações devem estar ligadas a um utilizador autenticado.
*   **Segregação de Funções (SoD):** O utilizador que prescreve não pode ser o mesmo que valida a administração (se aplicável por auditoria).
*   **Logs:** Logs estruturados em JSON para todas as transições de estado (Máquina de Estados).
*   **Performance:** Tempo de resposta da API inferior a 200ms para operações de leitura clínica.

---

### Notas do Scrum Master
*   **Gestão de Riscos:** A complexidade da integração com equipamentos médicos (HL7/FHIR) foi movida para a Versão 0.2 para garantir a estabilidade do fluxo de dados interno.
*   **Comunicação:** As equipas de Backend (Java/Spring) e Frontend (Angular) devem alinhar os contratos de API (Swagger/OpenAPI) antes do início de cada Sprint.
*   **Qualidade:** O uso de `PostgreSQL` com `JSONB` será utilizado para os formulários clínicos dinâmicos, permitindo flexibilidade sem comprometer a integridade ACID.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java e a flexibilidade do PostgreSQL, garantindo a integridade dos dados clínicos e administrativos.

*   **Backend:** Java 21 + Spring Boot 3.x (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript) para interfaces complexas e tipagem forte.
*   **Base de Dados Relacional (Core):** Supabase (PostgreSQL) para garantir ACID, integridade referencial e auditoria.
*   **Base de Dados NoSQL (Logs/Eventos):** MongoDB Atlas para logs de auditoria imutáveis e telemetria.
*   **Cache e Mensageria:** Redis (Sessões/Permissões) e RabbitMQ (Comunicação assíncrona entre módulos).
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração e escalabilidade.

---

### 2. Arquitetura em Camadas (Modular Monolith)
A estrutura organiza-se para isolar as regras de negócio por *Bounded Contexts*, facilitando a manutenção e a futura extração para microsserviços.

1.  **Camada de Apresentação (UI):** Angular SPA, focada em UX hospitalar (atalhos, contraste de prioridade, responsividade).
2.  **Camada de API Gateway:** Nginx ou Spring Cloud Gateway para autenticação (JWT), rate limiting e roteamento.
3.  **Camada de Aplicação (Core):**
    *   **Módulos de Domínio:** Urgência, Internamento, MDT, Administrativo, RH e Governação.
    *   **Motor de Regras (State Machines):** Gestão rigorosa de fluxos (ex: `Triagem` -> `Internamento` -> `Alta`).
4.  **Camada de Integração:** *Transactional Outbox Pattern* para garantir que eventos (ex: `AltaMedicaRegistada`) sejam disparados apenas se a transação no banco for bem-sucedida.
5.  **Camada de Persistência:**
    *   **PostgreSQL:** Tabelas relacionais (Pacientes, Prescrições, Escalas).
    *   **MongoDB:** Logs de auditoria (quem, quando, o quê) e documentos clínicos não estruturados.

---

### 3. Limites e Segregação de Funções (SoD)
Para cumprir as normas de um hospital público, a arquitetura impõe limites rígidos:

*   **Isolamento de Contexto:** O módulo de "Compras/Financeiro" não tem acesso direto às tabelas de "Prontuário Clínico". A comunicação ocorre via eventos assíncronos.
*   **RBAC/ABAC:** O Spring Security atua na camada de aplicação, validando permissões baseadas no perfil (ex: Médico vs. Administrativo) antes de qualquer acesso aos dados.
*   **Break-the-Glass:** Implementação de um *interceptor* global que monitoriza acessos a dados sensíveis, exigindo justificação obrigatória em caso de emergência, com gravação imediata no MongoDB.

---

### 4. Observabilidade e Manutenção Preventiva
*   **Logs Estruturados:** Todos os serviços emitem logs em formato JSON com `correlation_id` para rastreio ponta a ponta.
*   **Monitoramento:** Prometheus para métricas de latência e saúde dos serviços, com dashboards no Grafana para visualização de KPIs hospitalares (ex: tempo de espera na Urgência).
*   **Jobs de Manutenção:** Rotinas agendadas (Spring Batch) para verificar expiração de certificados, lotes de medicamentos próximos do vencimento e integridade de backups.

---

### 5. Resumo da Estratégia de Escalabilidade
*   **Stateless:** A aplicação não mantém estado local, permitindo o escalonamento horizontal de instâncias do backend conforme a carga de utilizadores.
*   **Réplicas de Leitura:** Utilização de *Read Replicas* no PostgreSQL para que relatórios de BI (Apache Superset) não degradem a performance do atendimento clínico em tempo real.
*   **Disaster Recovery:** Backup contínuo (WAL archiving) armazenado em *cloud storage* segregado, com testes de restauração automatizados.

---

## programador

_Modelo: gemini-3.1-flash-lite_

Este plano de implementação organiza o desenvolvimento do Sistema de Gestão Hospitalar (HIS) numa abordagem de **Monólito Modular**, garantindo a separação de domínios e a integridade exigida num ambiente de saúde pública.

---

### 1. Estrutura de Diretórios (Modular Monolith)
A estrutura segue o padrão de domínios (Bounded Contexts) para facilitar a futura extração para microsserviços.

```text
/src
  /modules
    /urgencia        # Triagem, Admissão, Fluxo de Manchester
    /internamento    # Gestão de Leitos, Prescrição, Bloco Operatório
    /mdt             # Laboratório, Imagiologia, Farmácia
    /administrativo  # RH, Compras, Finanças, Logística
    /governanca      # Auditoria, Pareceres, Comissões
  /shared
    /infrastructure  # PostgreSQL, Redis, RabbitMQ, Logger
    /security        # RBAC/ABAC, JWT, Audit Trail
    /events          # Event Bus (Domain Events)
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Core)
*   **Objetivo:** Estabelecer a base de dados, autenticação e trilha de auditoria.
*   **Ficheiros:** `auth.service.ts`, `audit.interceptor.ts`, `rbac.guard.ts`.
*   **Responsabilidade:** Equipa de Backend/Arquitetura.
*   **Risco:** Falha na implementação do RBAC (acesso indevido a dados clínicos).

#### Fase 2: Ciclo Assistencial (Urgência e Internamento)
*   **Objetivo:** Implementar máquinas de estado para o paciente e gestão de leitos.
*   **Ficheiros:** `patient.state.machine.ts`, `bed.management.service.ts`.
*   **Responsabilidade:** Backend (Regras de Negócio) e Frontend (Angular/React).
*   **Risco:** Conflitos de concorrência na alocação de leitos (solução: `SELECT FOR UPDATE` no PostgreSQL).

#### Fase 3: Logística e Suporte (ERP Hospitalar)
*   **Objetivo:** Fluxo de compras, requisições internas e gestão de stocks.
*   **Ficheiros:** `procurement.workflow.ts`, `inventory.service.ts`.
*   **Responsabilidade:** Backend (Workflow Engine).
*   **Risco:** Rutura de stock crítico por falha na integração entre módulos.

#### Fase 4: Observabilidade e BI
*   **Objetivo:** Dashboards de gestão e monitorização de saúde do sistema.
*   **Ficheiros:** `prometheus.metrics.ts`, `superset.config.yaml`.
*   **Responsabilidade:** DevOps/SRE.

---

### 3. Matriz de Responsabilidades (RACI)

| Atividade | Desenvolvedor | Arquiteto | Auditoria/QA |
| :--- | :---: | :---: | :---: |
| Definição de Schemas (BD) | R | A | C |
| Implementação de Máquinas de Estado | R | A | I |
| Configuração de RBAC/Auditoria | R | A | A |
| Testes de Carga e Segurança | C | A | R |

*(R: Responsável, A: Aprovador, C: Consultado, I: Informado)*

---

### 4. Riscos Técnicos e Mitigação

1.  **Inconsistência de Dados (ACID):**
    *   *Risco:* Falha na baixa de medicamentos durante a administração.
    *   *Mitigação:* Uso rigoroso de transações distribuídas ou padrão *Transactional Outbox* para garantir que a baixa no stock ocorra apenas se a prescrição for validada.

2.  **Latência em Consultas Complexas:**
    *   *Risco:* Relatórios de BI impactarem a performance da Urgência.
    *   *Mitigação:* Implementação de **Réplica de Leitura** (Read Replica) no PostgreSQL exclusivamente para o módulo de BI/Relatórios.

3.  **Indisponibilidade Crítica:**
    *   *Risco:* Queda do sistema em setores vitais (UCI/Bloco).
    *   *Mitigação:* Arquitetura *Stateless* com balanceamento de carga (Nginx/Kubernetes) e *Healthchecks* proativos via Prometheus.

4.  **Conformidade Legal (RGPD/Saúde):**
    *   *Risco:* Acesso não autorizado a prontuários.
    *   *Mitigação:* Auditoria imutável (Audit Trail) com registo de `correlation_id` e `ip_origem` para cada leitura de dados sensíveis.

---

### 5. Checklist de Verificação (Definition of Done)
*   [ ] O código segue as diretrizes de *Clean Code* (Modularidade).
*   [ ] A trilha de auditoria regista o `utilizador_id` e `perfil_ativo` em todas as operações de escrita.
*   [ ] As transições de estado (ex: `INTERNADO` -> `ALTA`) estão protegidas por *guards* de negócio.
*   [ ] Os testes unitários cobrem 100% das regras de negócio críticas (ex: triagem, prescrição).
*   [ ] O sistema de *logs* está centralizado em formato JSON.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como Responsável de Garantia de Qualidade (QA), apresento o plano de testes estruturado para o Sistema de Gestão Hospitalar (HIS), alinhado com a arquitetura de monólito modular e os fluxos críticos definidos.

---

### 1. Plano de Testes Unitários (Backend - Java/Spring)
**Objetivo:** Validar a lógica de negócio isolada, especialmente as Máquinas de Estado e regras de RBAC.

*   **Comandos/Ações:**
    *   `mvn test`: Executar a suíte de testes JUnit 5 + Mockito.
    *   **Cobertura Obrigatória:** 80% de cobertura de código (JaCoCo).
*   **Critérios de Conclusão:**
    *   Todas as transições da `StateMachine` (ex: `AGUARDANDO_TRIAGEM` -> `EM_ATENDIMENTO`) devem ser validadas com testes unitários.
    *   Testes de validação de permissões (RBAC): Garantir que um `Médico` não consegue aceder a funções de `Financeiro`.
    *   Zero falhas em testes de regras de negócio (ex: cálculo de prioridade de Manchester).

### 2. Plano de Testes de Integração
**Objetivo:** Validar a comunicação entre módulos, persistência no PostgreSQL e mensageria (RabbitMQ/Outbox).

*   **Comandos/Ações:**
    *   `docker-compose up -d test-db rabbitmq`: Subir infraestrutura de testes.
    *   `mvn verify`: Executar testes de integração com `@SpringBootTest` e `@DataJpaTest`.
*   **Critérios de Conclusão:**
    *   **Persistência:** Validar que a `Audit Trail` regista automaticamente as alterações em tabelas críticas após cada transação (via JPA Listeners).
    *   **Mensageria:** Confirmar que o evento `AltaMedicaRegistada` é publicado na fila e consumido pelos módulos de `HigienizacaoLeito` e `AltaAdministrativa`.
    *   **Consistência:** Validar que o `Transactional Outbox` garante a atomicidade entre a atualização do estado do paciente e o envio da mensagem.

### 3. Plano de Testes de Aceitação (Scrum Master)
**Objetivo:** Validar se o sistema cumpre os critérios funcionais e a jornada do paciente.

*   **Comandos/Ações:**
    *   Execução de cenários BDD (Cucumber) baseados nos fluxos de negócio.
    *   **Cenário 1 (Urgência):** "Admitir paciente, realizar triagem, prescrever medicação e dar alta".
    *   **Cenário 2 (Segurança):** "Tentar aceder a dados de paciente sem permissão (Perfil Enfermeiro tentando aceder a Financeiro)".
*   **Critérios de Conclusão:**
    *   **Break-the-Glass:** Validar se o acesso de emergência a prontuários restritos gera o log de auditoria e notificação à Auditoria Interna.
    *   **Fluxo de Leitos:** Validar que o sistema bloqueia a alocação de um leito com estado `AGUARDANDO_HIGIENIZACAO`.
    *   **Assinatura:** Confirmar que documentos clínicos (receitas/altas) exigem a assinatura digital do perfil correto.

### 4. Reporte de Bugs e Qualidade
**Objetivo:** Garantir a estabilidade antes do deploy em produção.

*   **Procedimento:**
    *   Qualquer falha detetada deve ser registada com: `ID_Fluxo`, `Passos_Reprodução`, `Resultado_Esperado` vs `Resultado_Obtido` e `Severidade`.
    *   **Severidade Crítica:** Bloqueio imediato de release (ex: erro na prescrição médica, falha na auditoria de dados, erro na transição de estados clínicos).
    *   **Severidade Média/Baixa:** Aceite com plano de mitigação ou *hotfix* agendado.

---
**Nota:** Este plano deve ser executado no *pipeline* de CI/CD (GitHub Actions) a cada *Pull Request*. A aprovação do Scrum Master é mandatória após a verificação dos relatórios de cobertura e sucesso dos cenários de aceitação.

---
