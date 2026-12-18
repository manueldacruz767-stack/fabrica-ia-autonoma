# Fabrica de IA Autonoma - Relatorio Final

**Ideia:** Sistema de Gestão Hospitalar Pública (HIS)

## scrum_master

_Modelo: gemini-3.1-flash-lite_

Como Scrum Master, organizei o Backlog da **Versão 0.1 (MVP - Fundação Operacional)** do Sistema de Gestão Hospitalar (HIS). O foco desta versão é garantir a base de autenticação, o fluxo de admissão de pacientes e a infraestrutura de auditoria, essenciais para a conformidade hospitalar.

---

### Sprint 1: Fundação, Segurança e Auditoria (Duração: 2 semanas)
*Objetivo: Estabelecer o ambiente de desenvolvimento, segurança e a trilha de auditoria.*

1. **US01 - Autenticação e RBAC (Controlo de Acesso)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Utilizador autentica-se com credenciais válidas.
     - O sistema bloqueia acesso a módulos baseados no perfil (Médico, Enfermeiro, Admin).
     - Sessões geridas via Redis com *timeout* automático.
2. **US02 - Implementação do Audit Trail (Trilha de Auditoria)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Cada alteração em dados críticos regista: `user_id`, `timestamp`, `action`, `old_value`, `new_value`.
     - Logs imutáveis gravados no PostgreSQL com JSONB.
3. **US03 - Configuração de CI/CD e Observabilidade**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Pipeline no GitHub Actions executa testes unitários a cada push.
     - Prometheus/Grafana configurados para monitorizar latência e erros HTTP 5xx.

---

### Sprint 2: Ciclo Assistencial - Admissão e Triagem (Duração: 2 semanas)
*Objetivo: Permitir a entrada de pacientes no sistema e a classificação de risco.*

4. **US04 - Admissão de Paciente (Urgência)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Registo de paciente com dados básicos ou "Paciente Desconhecido".
     - Criação de episódio de urgência com estado inicial `ADMITIDO`.
5. **US05 - Triagem de Risco (Manchester)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Enfermeiro regista sinais vitais e queixa principal.
     - Sistema atribui cor de prioridade (Manchester) e altera estado para `AGUARDANDO_MEDICO`.
6. **US06 - Gestão de Leitos (Base)**
   - **Prioridade:** Média
   - **Critérios de Aceitação:**
     - Visualização de leitos com estados: `Livre`, `Ocupado`, `Higienização`.
     - Bloqueio de alocação em leitos com estado `Higienização`.

---

### Sprint 3: Atendimento Médico e Prescrição (Duração: 2 semanas)
*Objetivo: Permitir a atuação clínica e o fluxo de medicação.*

7. **US07 - Prontuário Eletrónico (Evolução Clínica)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico regista anamnese e evolução clínica vinculada ao episódio.
     - Validação de assinatura digital do médico no registo.
8. **US08 - Prescrição Médica**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Médico prescreve medicamentos com dosagem e frequência.
     - O sistema valida a existência de interação medicamentosa (base de dados de fármacos).
9. **US09 - Administração de Medicação (Enfermagem)**
   - **Prioridade:** Alta
   - **Critérios de Aceitação:**
     - Enfermeiro visualiza prescrição ativa.
     - Registo de administração baixa automaticamente o stock do setor.

---

### Resumo do Planeamento de Sprints

| Sprint | Foco Principal | Entregáveis Chave |
| :--- | :--- | :--- |
| **S1** | Infraestrutura e Segurança | RBAC, Auditoria, CI/CD, Monitorização |
| **S2** | Admissão e Triagem | Registo de Paciente, Triagem de Manchester, Estados de Leito |
| **S3** | Assistência Clínica | Evolução Clínica, Prescrição, Administração de Medicação |

---

### Notas de Implementação para a Fábrica:
* **Segregação de Funções (SoD):** A implementação das US08 e US09 deve garantir que o médico que prescreve não seja o mesmo que valida a dispensação final da farmácia.
* **Critério de Aceitação Global:** Nenhuma funcionalidade será considerada "Done" se não incluir testes automatizados que cubram o fluxo principal e a validação de segurança (RBAC).
* **Comunicação:** Qualquer impedimento técnico (ex: latência na integração com equipamentos HL7) deve ser reportado imediatamente no canal de comunicação da fábrica.

---

## arquiteto

_Modelo: gemini-3.1-flash-lite_

Como Arquiteto de Software, apresento a proposta de arquitetura para o Sistema de Gestão Hospitalar (HIS), focada em modularidade, resiliência e conformidade com as exigências de um hospital público.

---

### 1. Stack Tecnológica Recomendada
A escolha prioriza a robustez do ecossistema Java para o *core* transacional e a agilidade do Angular para a interface clínica.

*   **Backend:** Java 21 + Spring Boot 3 (Arquitetura Modular Monolith).
*   **Frontend:** Angular 17+ (TypeScript).
*   **Banco de Dados Relacional:** **Supabase (PostgreSQL)**. Utilização de *Row Level Security* (RLS) para garantir que apenas utilizadores autorizados acedam a dados de pacientes.
*   **Banco de Dados NoSQL/Logs:** **MongoDB Atlas**. Armazenamento de logs de auditoria imutáveis, sinais vitais em tempo real e documentos clínicos não estruturados (JSONB/BSON).
*   **Cache/Mensageria:** Redis (sessões e *rate limiting*) + RabbitMQ (eventos de domínio e fila de alertas críticos).
*   **Infraestrutura:** Docker + Kubernetes (K8s) para orquestração e escalabilidade.

---

### 2. Arquitetura em Camadas (Modular Monolith)

A estrutura é organizada por **Bounded Contexts** (Domínios), garantindo que a lógica de negócio de um módulo não contamine o outro.

#### A. Camada de Interface (Presentation Layer)
*   **Angular SPA:** Interfaces otimizadas para tablets e desktops. Comunicação via REST/gRPC com o backend.
*   **Design System:** Componentes baseados em estados visuais (ex: Manchester para triagem).

#### B. Camada de Aplicação e Domínio (Business Logic Layer)
*   **Módulos Independentes:**
    *   `UrgenciaModule`: Gestão de triagem e fluxo de pacientes.
    *   `InternamentoModule`: Gestão de camas e prescrições.
    *   `LogisticaModule`: Gestão de stocks e aprovações financeiras.
    *   `AuditoriaModule`: Registo centralizado de eventos (Audit Trail).
*   **Máquinas de Estado:** Implementadas via *Spring State Machine* para garantir que um paciente só transita de `TRIAGEM` para `INTERNADO` se as regras de negócio forem cumpridas.

#### C. Camada de Persistência (Data Access Layer)
*   **PostgreSQL (Supabase):** Consistência ACID para transações financeiras, escalas de turno e prontuários.
*   **MongoDB:** Armazenamento de logs de auditoria (imutáveis) e telemetria de equipamentos médicos.
*   **Transactional Outbox Pattern:** Garante que, ao salvar uma transação no Postgres, o evento seja enviado ao RabbitMQ sem falhas.

---

### 3. Limites e Regras de Segurança (RBAC/ABAC)

Para cumprir a **Segregação de Funções (SoD)** e a **Trilha de Auditoria**:

1.  **Isolamento de Contexto:** O módulo de `Compras` não tem acesso direto às tabelas de `Prontuário Clínico`. A comunicação ocorre via eventos assíncronos.
2.  **Break-the-Glass:** Implementado como um *Interceptor* de segurança. Se um médico aceder a um registo fora da sua ala, o sistema exige uma justificação, que é gravada no MongoDB (Audit Trail) e notificada à Auditoria Interna.
3.  **Assinatura Digital:** Cada transação crítica (ex: Alta Médica) exige um *token* de assinatura vinculado ao certificado digital do profissional, validado pelo serviço de identidade (Keycloak ou Spring Security).

---

### 4. Diagrama de Fluxo de Dados (Resumo)

```mermaid
graph TD
    UI[Frontend Angular] --> API[Gateway/Spring Boot]
    API --> Modulo{Bounded Contexts}
    Modulo --> Postgres[(Supabase PostgreSQL)]
    Modulo --> RabbitMQ[RabbitMQ - Eventos]
    RabbitMQ --> Auditoria[Serviço de Auditoria]
    Auditoria --> Mongo[(MongoDB Atlas)]
    Modulo --> Redis[Redis - Cache/Sessão]
```

---

### 5. Verificação de Conformidade
*   **Escalabilidade:** O backend é *stateless*. O uso de Redis permite que instâncias do Spring Boot sejam adicionadas horizontalmente.
*   **Alta Disponibilidade:** A separação entre o banco transacional (Postgres) e o banco de logs (MongoDB) evita que auditorias pesadas degradem o desempenho do atendimento clínico.
*   **Manutenção:** A arquitetura modular permite que, se o módulo de `Urgência` precisar de escala extrema, ele seja extraído para um microsserviço independente sem alterar o restante do sistema.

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
    /urgencia          # Triagem, Admissão, Fluxo de Manchester
    /internamento      # Gestão de Leitos, Prescrição, Alta
    /mdt               # Laboratório, Imagiologia, Farmácia
    /administrativo    # RH, Compras, Finanças, Logística
    /governance        # Auditoria, Pareceres Jurídicos, KPI
  /shared
    /infrastructure    # Database, RabbitMQ, Redis, Logging
    /security          # RBAC/ABAC, JWT, Audit Trail Interceptors
    /utils             # Máquinas de Estado, Validação de Schema
```

---

### 2. Plano de Implementação (Fases)

#### Fase 1: Fundação e Segurança (Sprint 1-2)
*   **Objetivo:** Estabelecer a base de confiança e autenticação.
*   **Entregáveis:**
    *   Configuração do PostgreSQL com particionamento (tabelas de auditoria).
    *   Implementação do middleware de **RBAC/ABAC** (baseado nos perfis do documento).
    *   Criação do *Audit Trail Interceptor* (registo imutável de todas as ações).
*   **Risco:** Falha na segregação de acessos. *Mitigação:* Testes unitários de permissão para cada endpoint.

#### Fase 2: Ciclo Assistencial Core (Sprint 3-6)
*   **Objetivo:** Operacionalizar a jornada do paciente.
*   **Entregáveis:**
    *   Módulo de Urgência: Máquina de estados (`ADMITIDO` -> `TRIAGEM` -> `ATENDIMENTO`).
    *   Módulo de Internamento: Gestão de leitos e bloqueios de higienização.
    *   Integração com MDT (Pedidos de exames e baixa de stock).
*   **Risco:** Conflitos de concorrência na alocação de leitos. *Mitigação:* Uso de transações ACID no PostgreSQL.

#### Fase 3: Gestão, Logística e Financeiro (Sprint 7-10)
*   **Objetivo:** Implementar o workflow de suporte e aprovações.
*   **Entregáveis:**
    *   Workflow de Compras com alçadas (Regra de negócio configurável).
    *   Módulo de RH (Escalas e assiduidade).
    *   Integração de Mensageria (RabbitMQ) para alertas críticos.
*   **Risco:** Gargalos no fluxo de aprovação. *Mitigação:* Implementação de *Transactional Outbox* para garantir que alertas não se percam.

#### Fase 4: Observabilidade e BI (Sprint 11-12)
*   **Objetivo:** Garantir a saúde do sistema e suporte à decisão.
*   **Entregáveis:**
    *   Centralização de logs (JSON) com `correlation_id`.
    *   Setup do Prometheus/Grafana para monitorização de KPIs hospitalares.
    *   Data Mart para Apache Superset (leitura isolada).

---

### 3. Responsabilidades Técnicas por Módulo

| Módulo | Responsabilidade Principal | Regra Crítica |
| :--- | :--- | :--- |
| **Segurança** | Gestão de Identidade e Auditoria | SoD: Quem aprova não executa. |
| **Urgência** | Máquina de Estados Clínica | Triagem Manchester obrigatória. |
| **Internamento** | Gestão de Leitos | Bloqueio de alta sem baixa médica. |
| **Logística/Farmácia** | Gestão de Stock | Baixa automática via prescrição. |
| **Governação** | Dashboards e Auditoria | Acesso a logs de "Break-the-Glass". |

---

### 4. Riscos Técnicos e Mitigação

1.  **Integridade de Dados (Crítico):**
    *   *Risco:* Inconsistência entre stock de farmácia e prescrição médica.
    *   *Mitigação:* Uso de transações distribuídas ou padrão *Outbox* para garantir que a baixa de stock ocorra apenas se a prescrição for validada.
2.  **Performance em Consultas Pesadas:**
    *   *Risco:* Relatórios de BI degradarem a performance do atendimento clínico.
    *   *Mitigação:* Uso de **Réplica de Leitura** do PostgreSQL para todas as consultas analíticas.
3.  **Disponibilidade (Alta):**
    *   *Risco:* Indisponibilidade do sistema em áreas críticas (UCI/Bloco).
    *   *Mitigação:* Arquitetura *Stateless* com Load Balancer e redundância de instâncias de backend.
4.  **Conformidade Legal:**
    *   *Risco:* Acesso indevido a dados sensíveis (LGPD/GDPR).
    *   *Mitigação:* Mascaramento de dados em logs e auditoria rigorosa de cada acesso via `Audit Trail`.

---

### 5. Próximos Passos (Verificáveis)
1.  **Definição do Schema:** Criar as tabelas de `Utilizadores`, `UnidadesOrganizacionais` e `AuditTrail`.
2.  **Setup de CI/CD:** Configurar GitHub Actions com análise estática (SonarQube) para garantir código limpo.
3.  **Prototipagem:** Implementar a máquina de estados da Urgência como MVP para validação do fluxo de triagem.

---

## qa

_Modelo: gemini-3.1-flash-lite_

Como responsável pela Garantia de Qualidade (QA) do Sistema de Gestão Hospitalar (HIS), apresento o plano de testes estruturado para garantir a integridade, segurança e conformidade do sistema.

---

### 1. Testes Unitários (Nível de Código)
Focados na lógica de negócio isolada (ex: cálculos de dosagem, validação de estados, permissões RBAC).

*   **Comandos de Execução:**
    *   `mvn test` (Java/Spring Boot) ou `npm run test:unit` (Node.js/NestJS).
*   **Critérios de Aceitação:**
    *   Cobertura de código mínima de 80%.
    *   Nenhuma falha em testes de lógica de transição de estados (ex: `AGUARDANDO_TRIAGEM` não pode saltar para `ALTA_MEDICA`).
    *   Validação de regras de negócio (ex: impedir prescrição de medicamento sem médico logado).

### 2. Testes de Integração (Nível de Módulos)
Focados na comunicação entre componentes (ex: API para Banco de Dados, Mensageria entre Módulos, Autenticação).

*   **Comandos de Execução:**
    *   `docker-compose up -d && mvn verify` ou `npm run test:integration`.
*   **Critérios de Aceitação:**
    *   **Fluxo de Stock:** A baixa no `Armazém` deve disparar o evento de `Notificação de Rutura` no `RabbitMQ` com sucesso.
    *   **Persistência:** Transações ACID no PostgreSQL devem garantir que, se a `Alta Administrativa` falhar, a `Alta Médica` seja revertida (rollback).
    *   **Segurança:** Tentativas de acesso a endpoints de `Direção Geral` por perfis de `Enfermeiro` devem retornar `HTTP 403 Forbidden`.

### 3. Testes de Aceitação (Critérios do Scrum Master)
Focados na jornada do utilizador e conformidade com os requisitos hospitalares.

*   **Cenários de Validação:**
    *   **Cenário "Break-the-Glass":** Médico de urgência acede a prontuário restrito. *Critério:* O sistema deve permitir o acesso, mas gerar um log de auditoria imutável e disparar alerta para a Auditoria Interna.
    *   **Cenário de Higienização:** Após `Alta Administrativa`, o estado do leito deve mudar automaticamente para `AGUARDANDO_HIGIENIZACAO` e bloquear nova alocação até que o perfil `Serviços Gerais` confirme a limpeza.
    *   **Cenário de Segregação de Funções (SoD):** O utilizador que solicita a compra não pode ser o mesmo que aprova o pagamento. *Critério:* O sistema deve bloquear a transação se o `user_id` do solicitante for igual ao do aprovador.

### 4. Relatório de Bugs e Falhas
Todo bug detetado deve ser reportado com o seguinte formato para ser considerado válido:

1.  **ID do Bug:** [HIS-XXX]
2.  **Severidade:** (Crítica/Alta/Média/Baixa)
3.  **Passos para Reproduzir:** (Sequência exata de ações)
4.  **Resultado Esperado:** (Conforme especificação funcional)
5.  **Resultado Obtido:** (O que ocorreu no sistema)
6.  **Evidência:** (Log JSON ou print de tela)

---

### Critérios de Conclusão (Definition of Done - QA)
*   [ ] 100% dos testes de integração críticos (Fluxo Assistencial e Financeiro) aprovados.
*   [ ] Zero bugs de severidade "Crítica" ou "Alta" abertos.
*   [ ] Trilha de auditoria validada em todas as transações de alteração de estado clínico.
*   [ ] Documentação de testes atualizada no repositório do projeto.

---
