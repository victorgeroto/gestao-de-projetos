# Gerenciamento do Escopo e EAP — LabControl 4.0

| Campo | Informação |
|---|---|
| **Projeto** | LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT) — PI-IV |
| **Disciplina / Turma** | Gestão de Projetos — TADS4 |
| **Autor** | Victor Hugo Geroto Toledo (Gerente do Projeto) |
| **Equipe** | Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi |
| **Orientador** | Prof. Me. Deivison Takatu |
| **Linha de base do escopo** | Aprovada no marco M2 — 21/08/2026 |

---

## 1. Declaração de escopo

**Descrição do produto:** plataforma integrada que recebe telemetria de máquinas (temperatura, consumo energético, status) via MQTT, processa e armazena os dados em uma API central com PostgreSQL, gera alertas e os apresenta em um dashboard web com planta baixa interativa e em um aplicativo móvel que funciona offline no chão de fábrica.

**Arquitetura da solução (repositórios da organização [labControl4-0](https://github.com/labControl4-0)):**

```mermaid
flowchart LR
    SIM["labcontrol-iot<br/>Node-RED + publicador Python"] -->|MQTT<br/>labcontrol/machines/metrics| BRK["Mosquitto"]
    BRK --> API["labcontrol-api<br/>.NET 9 + EF Core + JWT + MQTTnet"]
    API <--> DB[("PostgreSQL")]
    API -->|REST + JWT| WEB["labcontrol-web<br/>React + Vite + Tailwind/shadcn"]
    API -->|REST + JWT| MOB["labcontrol-mobile<br/>Expo + SecureStore + SQLite"]
    DOC["labcontrol-docs<br/>GP, governança, segurança"] -.-> API
```

**Limites do escopo:**
- **Início:** repositórios e MVP herdados do PI-III, em 03/08/2026.
- **Fim:** release v4.0.0 aceita pela banca (08/12/2026) e termo de encerramento publicado (11/12/2026).
- **Ambiente:** homologação em Docker Compose local e uma instância de nuvem (AWS); dados sintéticos.

## 2. Principais entregas

| Código | Entrega | Repositório | Responsável |
|---|---|---|---|
| E1 | Documentos de gestão (TAP, EAP, cronograma, custos, riscos, encerramento) | labcontrol-docs | Victor Hugo Geroto Toledo |
| E2 | Plano de Governança de TI (RACI, gestão de mudanças/CI, runbooks, backup) | labcontrol-docs | Giovani Miamoto |
| E3 | Relatório de vulnerabilidades e pentest com correções e reteste | labcontrol-docs | Giovani Miamoto |
| E4 | API REST com autenticação, CRUD de ativos, ingestão MQTT, alertas e sincronização | labcontrol-api | Luciano Junior |
| E5 | Aplicação web com dashboard em tempo real e planta baixa interativa | labcontrol-web | Tobias Perasi |
| E6 | Aplicativo mobile com sessão segura, fila offline e sincronização | labcontrol-mobile | José Eduardo |
| E7 | Stack IoT reproduzível (Mosquitto, Node-RED, simulador) | labcontrol-iot | Luciano Junior |
| E8 | Relatório de validação com usuários, release v4.0.0 e apresentação da banca | labcontrol-docs | Victor Hugo Geroto Toledo |

## 3. Requisitos

### 3.1 Requisitos funcionais

| ID | Requisito | Origem / componente | Prioridade |
|---|---|---|---|
| RF01 | Autenticar usuários com e-mail e senha (hash BCrypt) e emitir token JWT | `AuthController` | P0 |
| RF02 | Controlar acesso por perfil (administrador, gestor, técnico, usuário) | API + Web + Mobile | P0 |
| RF03 | Cadastrar, editar e excluir plantas, setores e máquinas | `PlantsController`, `SectorController`, `MachinesController` | P0 |
| RF04 | Receber métricas de máquinas pelo tópico MQTT `labcontrol/machines/metrics` e persistir | `IotMetricsController`, MQTTnet | P0 |
| RF05 | Gerar alerta quando uma métrica ultrapassar o limite configurado (ex.: temperatura ≥ 80 °C) | `MachineEventsController` | P0 |
| RF06 | Exibir dashboard com status, consumo energético e alertas em tempo real | labcontrol-web | P0 |
| RF07 | Exibir e editar a planta baixa com as máquinas posicionadas e coloridas pelo status | labcontrol-web | P1 |
| RF08 | Consultar histórico de métricas e eventos por máquina e período | `MachineMetricsController` | P1 |
| RF09 | Registrar apontamentos de manutenção no mobile sem conexão (fila SQLite) | labcontrol-mobile | P1 |
| RF10 | Sincronizar a fila offline com a API sem duplicar registros (`X-Idempotency-Key`) | API + Mobile | P1 |
| RF11 | Enviar notificação push ao mobile quando houver alerta | Expo Notifications | P1 |
| RF12 | Gerenciar perfil do usuário e recuperação de senha | `UsersController`, Mobile | P2 |

### 3.2 Requisitos não funcionais

| ID | Requisito | Critério mensurável | Característica ISO/IEC 25010 |
|---|---|---|---|
| RNF01 | Latência do alerta | Do evento MQTT à tela em até 5 s | Desempenho |
| RNF02 | Segurança | 0 vulnerabilidade alta/crítica aberta (OWASP Top 10); nenhum segredo versionado | Segurança |
| RNF03 | Privacidade | Dados de validação anonimizados; minimização de dados pessoais (LGPD) | Segurança |
| RNF04 | Operação offline | Registro e consulta local sem rede; sincronização ao reconectar | Confiabilidade |
| RNF05 | Usabilidade industrial | Alvos de toque ≥ 48 dp; contraste adequado; tarefas sem erro > 90% | Usabilidade |
| RNF06 | Reprodutibilidade | Ambiente sobe com `docker compose up` em um clone limpo | Portabilidade |
| RNF07 | Manutenibilidade | PR revisado, CI verde, Conventional Commits, cobertura ≥ 60% nos serviços críticos | Manutenibilidade |

## 4. Estrutura Analítica do Projeto (EAP)

A EAP é orientada a entregas, com 8 pacotes de nível 1. Cada pacote de nível 2 corresponde a uma issue rastreável no GitHub Projects 3.

```text
1. LabControl 4.0 (PI-IV)
├── 1.1 Gestão de Projetos (GP)
│   ├── 1.1.1 Termo de abertura [GP-01]
│   ├── 1.1.2 Escopo e EAP [GP-02]
│   ├── 1.1.3 Cronograma, custos e recursos [GP-03]
│   ├── 1.1.4 Backlog e Kanban [GP-04]
│   ├── 1.1.5 Metodologia ágil [GP-05]
│   ├── 1.1.6 Acordos de equipe [GP-06]
│   ├── 1.1.7 Monitoramento e controle das sprints [GP-07]
│   └── 1.1.8 Encerramento e lições aprendidas [GP-08]
├── 1.2 Governança de TI (GOV)
│   ├── 1.2.1 Plano base de governança [GOV-01]
│   ├── 1.2.2 Partes interessadas e RACI [GOV-02]
│   ├── 1.2.3 Registro de riscos [GOV-03]
│   ├── 1.2.4 Gestão de mudanças e CI [GOV-04]
│   ├── 1.2.5 Políticas de dados e acesso [GOV-05]
│   ├── 1.2.6 Observabilidade e runbooks [GOV-06]
│   ├── 1.2.7 Backup e rollback [GOV-07]
│   ├── 1.2.8 Matriz controle-evidência [GOV-08]
│   └── 1.2.9 Defesa individual [GOV-09]
├── 1.3 Cibersegurança e Pentest (SEC)
│   ├── 1.3.1 Auditoria de segredos [SEC-01]
│   ├── 1.3.2 Modelagem de ameaças STRIDE [SEC-02]
│   ├── 1.3.3 Escopo e ambiente de testes [SEC-03]
│   ├── 1.3.4 DAST autenticado (OWASP ZAP) [SEC-04]
│   ├── 1.3.5 Exploração controlada [SEC-05]
│   ├── 1.3.6 Correção e reteste [SEC-06]
│   └── 1.3.7 Relatório de pentest [SEC-07]
├── 1.4 Backend & APIs (BE)
│   ├── 1.4.1 Contrato OpenAPI e estratégia de migração [BE-01]
│   ├── 1.4.2 Build reproduzível [BE-02]
│   ├── 1.4.3 Entidades e migrations PostgreSQL [BE-03]
│   ├── 1.4.4 Autenticação JWT e perfis [BE-04]
│   ├── 1.4.5 CRUD de ativos e validações [BE-05]
│   ├── 1.4.6 Sincronização idempotente [BE-06]
│   ├── 1.4.7 Registro de dispositivos e push [BE-07]
│   ├── 1.4.8 Ingestão MQTT e regras de alerta [BE-08]
│   ├── 1.4.9 Consultas de telemetria [BE-09]
│   └── 1.4.10 Homologação da API [BE-10]
├── 1.5 Frontend Web (WEB)
│   ├── 1.5.1 Cliente HTTP, sessão e rotas [WEB-01]
│   ├── 1.5.2 Dashboard em tempo real [WEB-02]
│   ├── 1.5.3 Planta baixa interativa [WEB-03]
│   ├── 1.5.4 Histórico de versões da planta [WEB-04]
│   ├── 1.5.5 Central de alertas [WEB-05]
│   ├── 1.5.6 Acessibilidade e padrão PT-BR [WEB-06]
│   ├── 1.5.7 Performance [WEB-07]
│   └── 1.5.8 Testes automatizados (Playwright) [WEB-08]
├── 1.6 Mobile (MOB)
│   ├── 1.6.1 Cliente HTTP e sessão [MOB-01]
│   ├── 1.6.2 Armazenamento seguro (SecureStore) [MOB-02]
│   ├── 1.6.3 SQLite e fila offline [MOB-03]
│   ├── 1.6.4 Sincronização e conflitos [MOB-04]
│   ├── 1.6.5 Configuração de notificações [MOB-05]
│   ├── 1.6.6 Recepção de push e deep link [MOB-06]
│   ├── 1.6.7 Documentação [MOB-07]
│   ├── 1.6.8 Ergonomia industrial (UI/UX) [MOB-08]
│   └── 1.6.9 Testes ponta a ponta [MOB-09]
├── 1.7 IoT & MQTT (IOT)
│   ├── 1.7.1 Tópicos e payloads JSON [IOT-01]
│   ├── 1.7.2 Hardening do Mosquitto [IOT-02]
│   ├── 1.7.3 Simulador de telemetria e falhas [IOT-03]
│   └── 1.7.4 Docker Compose unificado [IOT-04]
└── 1.8 Negócio, Validação e Entrega (NEG/REL)
    ├── 1.8.1 Proposta de valor [NEG-01]
    ├── 1.8.2 Validação com usuários [NEG-02]
    ├── 1.8.3 Pitch e critérios de aceite [NEG-03]
    ├── 1.8.4 Homologação integrada [REL-01]
    └── 1.8.5 Release v4.0.0 e apresentação [REL-02]
```

```mermaid
flowchart TD
    R["1. LabControl 4.0 (PI-IV)"]
    R --> GP["1.1 Gestão de Projetos"]
    R --> GOV["1.2 Governança de TI"]
    R --> SEC["1.3 Cibersegurança e Pentest"]
    R --> BE["1.4 Backend & APIs"]
    R --> WEB["1.5 Frontend Web"]
    R --> MOB["1.6 Mobile"]
    R --> IOT["1.7 IoT & MQTT"]
    R --> NEG["1.8 Negócio, Validação e Entrega"]
```

## 5. Dicionário da EAP (nível 1)

| Pacote | Descrição do trabalho | Entregável | Responsável | Critério de conclusão |
|---|---|---|---|---|
| 1.1 GP | Planejamento, controle e encerramento do projeto | TAP, EAP, cronograma, orçamento, relatório final, termo de encerramento | Victor Hugo Geroto Toledo | Artefatos aprovados pelo orientador e versionados |
| 1.2 GOV | Processos de governança de TI do produto | Plano de governança (PDF), RACI, política de mudanças, runbooks | Giovani Miamoto | Matriz controle-evidência sem lacunas |
| 1.3 SEC | Avaliação ofensiva e defensiva da solução | STRIDE, relatório DAST, PoC, reteste, relatório de pentest | Giovani Miamoto | 0 achado alto/crítico aberto |
| 1.4 BE | Evolução da API .NET 9 | Endpoints documentados no Swagger, migrations, testes | Luciano Junior | Contrato OpenAPI atendido e CI verde |
| 1.5 WEB | Interface web industrial | Dashboard, planta baixa, central de alertas | Tobias Perasi | Cenários Playwright aprovados |
| 1.6 MOB | Aplicativo do chão de fábrica | App Expo com fila offline e push | José Eduardo | Teste em modo avião sem perda de dados |
| 1.7 IOT | Telemetria simulada reproduzível | Docker Compose com Mosquitto, Node-RED e simulador | Luciano Junior | `docker compose up` funcional em clone limpo |
| 1.8 NEG/REL | Validação de valor e entrega integrada | Relatório de validação, manifesto e release v4.0.0, pitch | Victor Hugo Geroto Toledo | Indicadores medidos e aceite da banca |

## 6. Critérios de aceitação das entregas principais

| Entrega | Critérios de aceitação | Quem aceita |
|---|---|---|
| E4 — API | (1) Todos os endpoints de RF01–RF05 e RF08 respondem conforme o Swagger; (2) rotas protegidas retornam 401 sem token e 403 para recurso de outro usuário; (3) evento MQTT persistido e alerta gerado em ≤ 5 s; (4) CI verde | GP + revisor do PR |
| E5 — Web | (1) Dashboard atualiza status sem recarregar a página; (2) máquina em alerta muda de cor na planta baixa; (3) layout responsivo e textos em PT-BR; (4) testes Playwright passam | GP + supervisor na validação |
| E6 — Mobile | (1) Login com token salvo no SecureStore; (2) apontamento feito em modo avião fica na fila SQLite; (3) ao reconectar, sincroniza sem duplicar; (4) botões ≥ 48 dp | GP + operadores na validação |
| E7 — IoT | (1) `docker compose up` sobe broker, Node-RED e simulador; (2) payload JSON segue o padrão IOT-01; (3) cenário de falha injetável (CNC a 85 °C) | Tech Lead + GP |
| E3 — Segurança | (1) STRIDE cobre web, mobile, broker e API; (2) achados do ZAP triados; (3) PoC e reteste documentados; (4) 0 alto/crítico aberto | Docente de Segurança |
| E8 — Validação e release | (1) MTTA < 2 min, localização < 1 min, tarefas sem erro > 90%; (2) tag v4.0.0 nos repositórios; (3) roteiro de demonstração ensaiado | Banca do PI-IV |

## 7. Exclusões do escopo

1. Hardware de sensores em produção real (simuladores Docker; kit ESP32 só na bancada da banca).
2. Alta disponibilidade multi-região.
3. Migração de dados reais de clientes (apenas dados sintéticos / `dump.sql`).
4. Publicação na Apple App Store e Google Play (build de desenvolvimento Expo).
5. Corte total da API para Spring Boot (estratégia em BE-01; corte no 5º semestre — DEBT-01).
6. Realidade aumentada e chat com IA avançado (permanecem no backlog P2).

## 8. Controle de mudanças de escopo

```mermaid
flowchart LR
    A["Solicitação<br/>issue 'change request'"] --> B["Análise de impacto pelo GP<br/>escopo, prazo, custo, risco, qualidade"]
    B --> C{"Nível da mudança"}
    C -->|"1 — operacional"| D["Responsável decide no PR"]
    C -->|"2 — arquitetura"| E["Aprovação de 2 frentes afetadas"]
    C -->|"3 — escopo/marco"| F["Equipe + Prof. Deivison"]
    D & E & F --> G["Atualizar EAP, cronograma e backlog<br/>registrar decisão na issue"]
```

Regras:
- Nenhuma mudança é implementada sem issue registrada. Pedidos informais (WhatsApp, corredor) são convertidos em issue pelo GP.
- Itens novos sem impacto em marcos entram no backlog como **P2** e só são puxados se houver folga na sprint.
- Mudanças aprovadas atualizam a linha de base e são comunicadas na Weekly Sync seguinte.
