# Cronograma, Recursos e Matriz RACI — LabControl 4.0

| Campo | Informação |
|---|---|
| **Projeto** | LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT) — PI-IV |
| **Disciplina / Turma** | Gestão de Projetos — TADS4 |
| **Autor** | Victor Hugo Geroto Toledo (Gerente do Projeto) |
| **Equipe** | Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi |
| **Orientador** | Prof. Me. Deivison Takatu |
| **Período** | 03/08/2026 a 11/12/2026 (19 semanas, sprints de 2 semanas) |

---

## 1. Fases do projeto

| Fase | Período | Foco |
|---|---|---|
| F1 — Iniciação e Planejamento | 03/08 – 21/08/2026 | TAP, EAP, backlog, cronograma, custos, contrato de API |
| F2 — Desenvolvimento e Integração (Sprints 2 a 6) | 24/08 – 30/10/2026 | API, IoT, web, mobile e integração ponta a ponta |
| F3 — Governança e Segurança (paralela) | 05/10 – 06/11/2026 | RACI, CI, runbooks, STRIDE, DAST, pentest, correções |
| F4 — Homologação e Validação com Usuários | 02/11 – 20/11/2026 | Testes integrados e sessão com operadores |
| F5 — Encerramento e Banca | 23/11 – 11/12/2026 | Release, relatório final, banca, lições aprendidas |

Durações em **dias úteis**, descontados os feriados de 07/09, 12/10, 02/11 e 20/11/2026.

## 2. Atividades, dependências e responsáveis

| ID | EAP | Atividade | Predecessoras | Duração (d.u.) | Início | Fim | Responsável |
|---|---|---|---|---:|---|---|---|
| A01 | 1.1.1 | Elaborar e aprovar o TAP | — | 5 | 03/08 | 07/08 | Victor Hugo Geroto Toledo |
| **M1** | — | **TAP aprovado** | A01 | 0 | 07/08 | 07/08 | — |
| A02 | 1.1.2 | Declaração de escopo e EAP | A01 | 10 | 10/08 | 21/08 | Giovani Miamoto |
| A03 | 1.1.4 | Backlog e quadro Kanban (GitHub Projects 3) | A01 | 5 | 10/08 | 14/08 | Giovani Miamoto |
| A04 | 1.1.3 | Cronograma, custos e recursos | A01 | 10 | 10/08 | 21/08 | Victor Hugo Geroto Toledo |
| A05 | 1.1.6 | Acordos de equipe, DoR e DoD | A01 | 3 | 10/08 | 12/08 | Giovani Miamoto |
| A06 | 1.4.1 | Contrato OpenAPI e estratégia de migração | A03 | 5 | 17/08 | 21/08 | Luciano Junior |
| **M2** | — | **Escopo/EAP em linha de base** | A02, A04 | 0 | 21/08 | 21/08 | — |
| A07 | 1.4.3 | Entidades e migrations PostgreSQL | A06 | 10 | 24/08 | 04/09 | Luciano Junior |
| A08 | 1.4.4 | Autenticação JWT e perfis de acesso | A06 | 10 | 24/08 | 04/09 | Luciano Junior |
| A09 | 1.7.1 | Padronização de tópicos e payloads MQTT | A06 | 5 | 24/08 | 28/08 | Luciano Junior |
| A10 | 1.7.3 | Simulador de telemetria (Node-RED + Python) | A09 | 9 | 31/08 | 11/09 | Luciano Junior |
| A11 | 1.4.8 | Ingestão MQTT e motor de alertas | A07, A10 | 10 | 14/09 | 25/09 | Luciano Junior |
| A12 | 1.5.1 | Cliente HTTP, sessão e rotas web | A06 | 10 | 24/08 | 04/09 | Tobias Perasi |
| A13 | 1.5.2 | Dashboard industrial em tempo real | A08, A12 | 14 | 08/09 | 25/09 | Tobias Perasi |
| A14 | 1.5.3 | Planta baixa interativa | A12 | 15 | 14/09 | 02/10 | Tobias Perasi |
| A15 | 1.6.1–1.6.2 | Cliente HTTP mobile e SecureStore | A06 | 10 | 24/08 | 04/09 | José Eduardo |
| A16 | 1.6.3 | Banco SQLite e fila offline | A15 | 14 | 08/09 | 25/09 | José Eduardo |
| A17 | 1.4.6 | Endpoint de sincronização idempotente | A08 | 10 | 28/09 | 09/10 | Luciano Junior |
| A19 | 1.7.4 | Docker Compose unificado | A11 | 5 | 28/09 | 02/10 | Luciano Junior |
| **M3** | — | **MVP integrado (IoT → API → Web/Mobile)** | A11, A13, A14, A19 | 0 | 02/10 | 02/10 | — |
| A18 | 1.6.4 | Sincronização e resolução de conflitos | A16, A17 | 9 | 13/10 | 23/10 | José Eduardo |
| A20 | 1.6.5–1.6.6 | Notificações push e deep link | A18 | 5 | 26/10 | 30/10 | José Eduardo |
| A21 | 1.5.4–1.5.5 | Central de alertas e histórico da planta | M3 | 14 | 05/10 | 23/10 | Tobias Perasi |
| A22 | 1.2.2, 1.2.4 | RACI, gestão de mudanças e CI | A03 | 9 | 05/10 | 16/10 | Giovani Miamoto |
| A23 | 1.2.6–1.2.7 | Observabilidade, runbooks e backup | A22 | 10 | 19/10 | 30/10 | Giovani Miamoto |
| A24 | 1.3.2 | Modelagem de ameaças STRIDE | M3 | 5 | 05/10 | 09/10 | Giovani Miamoto |
| A25 | 1.3.4 | DAST autenticado (OWASP ZAP) | A24 | 9 | 13/10 | 23/10 | Giovani Miamoto |
| A26 | 1.3.5 | Pentest — exploração controlada | A25 | 5 | 26/10 | 30/10 | Victor Hugo Geroto Toledo |
| A27 | 1.3.6 | Correção e reteste dos achados | A26 | 4 | 03/11 | 06/11 | Luciano Junior |
| **M4** | — | **Pentest e correções concluídos** | A27 | 0 | 06/11 | 06/11 | — |
| A28 | 1.8.4 | Homologação integrada ponta a ponta | A18, A20, A21 | 8 | 03/11 | 12/11 | Victor Hugo Geroto Toledo |
| A29 | 1.8.2 | Validação com usuários (sessão em 13/11) e análise | A28 | 5 | 13/11 | 19/11 | Victor Hugo Geroto Toledo |
| **M5** | — | **Validação com usuários concluída** | A29 | 0 | 20/11 | 20/11 | — |
| A31 | 1.1.7–1.1.8 | Relatório final consolidado | A29 | 9 | 16/11 | 27/11 | Victor Hugo Geroto Toledo |
| A30 | 1.8.5 | Release v4.0.0 e manifesto de entrega | M4, M5 | 5 | 23/11 | 27/11 | Giovani Miamoto |
| **M6** | — | **Release v4.0.0 e relatório final entregue** | A30, A31 | 0 | 27/11 | 27/11 | — |
| A32 | 1.8.3 | Pitch, roteiro e ensaio da banca | M6 | 6 | 30/11 | 07/12 | Victor Hugo Geroto Toledo |
| **M7** | — | **Banca final** | A32 | 0 | 08/12 | 08/12 | — |
| A33 | 1.1.8 | Encerramento formal e lições aprendidas | M7 | 3 | 09/12 | 11/12 | Victor Hugo Geroto Toledo |
| **M8** | — | **Encerramento formal** | A33 | 0 | 11/12 | 11/12 | — |

*O marco M5 cai no feriado de 20/11 e serve apenas como registro formal. A sessão de validação acontece em 13/11 e a análise termina em 19/11.*

## 3. Marcos

| Marco | Descrição | Data |
|---|---|---|
| M1 | TAP aprovado | 07/08/2026 |
| M2 | Escopo/EAP em linha de base | 21/08/2026 |
| M3 | MVP integrado (IoT → API → Web/Mobile) | 02/10/2026 |
| M4 | Pentest e correções concluídos | 06/11/2026 |
| M5 | Validação com usuários concluída | 20/11/2026 |
| M6 | Release v4.0.0 e relatório final entregue | 27/11/2026 |
| M7 | Banca final | 08/12/2026 |
| M8 | Encerramento formal | 11/12/2026 |

## 4. Gráfico de Gantt

```mermaid
gantt
    title LabControl 4.0 — PI-IV (03/08 a 11/12/2026)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    excludes weekends

    section F1 Planejamento
    A01 TAP                         :a01, 2026-08-03, 2026-08-07
    M1 TAP aprovado                 :milestone, m1, 2026-08-07, 0d
    A02 Escopo e EAP                :a02, 2026-08-10, 2026-08-21
    A03 Backlog e Kanban            :a03, 2026-08-10, 2026-08-14
    A04 Cronograma e custos         :a04, 2026-08-10, 2026-08-21
    A05 Acordos de equipe           :a05, 2026-08-10, 2026-08-12
    A06 Contrato OpenAPI            :crit, a06, 2026-08-17, 2026-08-21
    M2 Linha de base                :milestone, m2, 2026-08-21, 0d

    section F2 Backend e IoT
    A07 Entidades e migrations      :a07, 2026-08-24, 2026-09-04
    A08 Autenticacao JWT            :crit, a08, 2026-08-24, 2026-09-04
    A09 Topicos MQTT                :a09, 2026-08-24, 2026-08-28
    A10 Simulador IoT               :a10, 2026-08-31, 2026-09-11
    A11 Ingestao MQTT e alertas     :crit, a11, 2026-09-14, 2026-09-25
    A17 Sincronizacao idempotente   :a17, 2026-09-28, 2026-10-09
    A19 Docker Compose unificado    :crit, a19, 2026-09-28, 2026-10-02

    section F2 Web
    A12 Cliente HTTP web            :a12, 2026-08-24, 2026-09-04
    A13 Dashboard tempo real        :crit, a13, 2026-09-08, 2026-09-25
    A14 Planta baixa                :a14, 2026-09-14, 2026-10-02
    A21 Central de alertas          :a21, 2026-10-05, 2026-10-23
    M3 MVP integrado                :milestone, m3, 2026-10-02, 0d

    section F2 Mobile
    A15 HTTP e SecureStore          :a15, 2026-08-24, 2026-09-04
    A16 SQLite e fila offline       :a16, 2026-09-08, 2026-09-25
    A18 Sincronizacao e conflitos   :a18, 2026-10-13, 2026-10-23
    A20 Push e deep link            :a20, 2026-10-26, 2026-10-30

    section F3 Governanca e Seguranca
    A22 RACI, mudancas e CI         :a22, 2026-10-05, 2026-10-16
    A23 Runbooks e backup           :a23, 2026-10-19, 2026-10-30
    A24 STRIDE                      :a24, 2026-10-05, 2026-10-09
    A25 DAST OWASP ZAP              :a25, 2026-10-13, 2026-10-23
    A26 Pentest                     :a26, 2026-10-26, 2026-10-30
    A27 Correcao e reteste          :a27, 2026-11-03, 2026-11-06
    M4 Pentest concluido            :milestone, m4, 2026-11-06, 0d

    section F4 Homologacao
    A28 Homologacao integrada       :crit, a28, 2026-11-03, 2026-11-12
    A29 Validacao com usuarios      :crit, a29, 2026-11-13, 2026-11-19
    M5 Validacao concluida          :milestone, m5, 2026-11-20, 0d

    section F5 Encerramento
    A31 Relatorio final             :a31, 2026-11-16, 2026-11-27
    A30 Release v4.0.0              :crit, a30, 2026-11-23, 2026-11-27
    M6 Release e relatorio          :milestone, m6, 2026-11-27, 0d
    A32 Ensaio da banca             :crit, a32, 2026-11-30, 2026-12-07
    M7 Banca final                  :milestone, m7, 2026-12-08, 0d
    A33 Encerramento                :crit, a33, 2026-12-09, 2026-12-11
    M8 Encerramento formal          :milestone, m8, 2026-12-11, 0d
```

## 5. Caminho crítico

**TAP (A01) → EAP (A02) → contrato OpenAPI (A06) → autenticação JWT (A08) → ingestão MQTT (A11) → dashboard/planta em tempo real (A13/A14) → homologação integrada (A28) → validação (A29) → release (A30) → ensaio (A32) → banca (M7) → encerramento (A33)**

- Qualquer atraso no contrato OpenAPI (A06) ou na autenticação (A08) desloca as três frentes ao mesmo tempo (web, mobile e IoT). Por isso, o risco R01 tem a maior exposição (16).
- Folgas: a frente de governança (A22–A23) e a de push (A20) têm folga de cerca de uma semana até a homologação. A semana de 30/11 a 07/12 funciona como reserva de cronograma antes da banca (resposta ao risco R10).

## 6. Recursos

### 6.1 Recursos humanos

| Integrante | Papel | Dedicação | Frentes principais |
|---|---|---|---|
| Victor Hugo Geroto Toledo | Gerente do Projeto / Scrum Master | 10 h/semana (190 h) | GP, pentest, homologação, validação, relatório final, apoio ao mobile |
| Giovani Miamoto | Analista de Governança e Segurança | 10 h/semana (190 h) | EAP, Kanban, governança, STRIDE, DAST, release |
| Luciano Junior | Tech Lead Backend & IoT | 10 h/semana (190 h) | API .NET 9, PostgreSQL, MQTT, Docker, AWS, correções de segurança |
| José Eduardo | Desenvolvedor Mobile | 10 h/semana (190 h) | Expo/React Native, SecureStore, SQLite, sincronização, push |
| Tobias Perasi | Desenvolvedor Frontend Web / UX | 10 h/semana (190 h) | React, dashboard, planta baixa, Figma, Playwright |
| **Total** | | **950 h** | |

**Conflito de recurso identificado:** Luciano Junior concentra backend e IoT entre 24/08 e 02/10 (A07–A11, A19). Para não sobrecarregar, o simulador (A10) usa o publicador Python já existente do PI-III, e Victor Hugo Geroto Toledo apoia testes de integração. A partir de 05/10, as correções de segurança (A27) foram agendadas para depois do pentest, sem sobreposição com a sincronização (A17).

### 6.2 Recursos materiais

| Recurso | Uso |
|---|---|
| Notebooks pessoais dos integrantes | Desenvolvimento e testes |
| Smartphones Android pessoais | Testes do app Expo e do modo avião |
| Kit ESP32 + sensores (DHT22, PIR, SCT-013, LDR) | Bancada de demonstração na banca |
| Laboratório do SENAI (rede e projetor) | Sessões presenciais e banca |

### 6.3 Recursos tecnológicos

| Categoria | Ferramentas |
|---|---|
| Gestão | GitHub Projects 3, GitHub Issues, Discord/Meet, WhatsApp |
| Código e CI | GitHub (organização labControl4-0), GitHub Actions, branch protection |
| Backend | .NET 9, EF Core, Npgsql, PostgreSQL, JWT, BCrypt, Swagger, MQTTnet |
| Web | React 18, Vite, TypeScript, Tailwind, shadcn/ui, Playwright, Nginx |
| Mobile | Expo 54, React Native 0.81, expo-router, axios, expo-secure-store, SQLite |
| IoT | Docker Compose, Mosquitto, Node-RED, Python |
| Segurança | OWASP ZAP, modelagem STRIDE, secret scanning |
| Design e nuvem | Figma (Education), AWS (EC2, RDS, S3) |

## 7. Matriz RACI

**Legenda:** R = Responsável pela execução · A = Aprovador (um por linha) · C = Consultado · I = Informado.

| Pacote / entrega | Victor Hugo Geroto Toledo | Giovani Miamoto | Luciano Junior | José Eduardo | Tobias Perasi | Prof. Deivison / Banca |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| 1.1 TAP, cronograma, custos, relatório final | **A/R** | C | I | I | I | C |
| 1.1 EAP, backlog, acordos de equipe | A | **R** | C | C | C | I |
| 1.2 Governança de TI (RACI, CI, runbooks, backup) | A | **R** | C | I | I | I |
| 1.3 STRIDE, DAST e relatório de pentest | C | **A/R** | C | I | I | I |
| 1.3 Pentest (exploração controlada) | **R** | A | C | I | I | I |
| 1.3 Correção e reteste | I | A | **R** | C | C | I |
| 1.4 API .NET 9 (auth, CRUD, alertas, sync) | C | C | **A/R** | C | C | I |
| 1.5 Web (dashboard, planta baixa, alertas) | C | I | C | I | **A/R** | I |
| 1.6 Mobile (SecureStore, SQLite, sync, push) | C | I | C | **A/R** | I | I |
| 1.7 IoT (MQTT, Node-RED, Docker Compose) | I | C | **A/R** | I | I | I |
| 1.8 Homologação integrada | **A/R** | R | R | R | R | I |
| 1.8 Validação com usuários | **A/R** | C | I | C | R | I |
| 1.8 Release v4.0.0 e manifesto | A | **R** | C | C | C | I |
| 1.8 Banca final | **R** | R | R | R | R | **A** |
