# Termo de Abertura do Projeto (TAP) — LabControl 4.0

| Campo | Informação |
|---|---|
| **Projeto** | LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT) |
| **Contexto** | Projeto Integrador IV (PI-IV) — 4º semestre |
| **Disciplina** | Gestão de Projetos |
| **Curso / Turma** | Tecnologia em Análise e Desenvolvimento de Sistemas — Turma TADS4 |
| **Instituição** | Centro Universitário SENAI São Paulo — UniSENAI-SP, Campus Sorocaba (Santa Rosália) |
| **Autor** | Victor Hugo Geroto Toledo |
| **Equipe** | Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi |
| **Orientador** | Prof. Me. Deivison Takatu |
| **Repositórios do produto** | [github.com/labControl4-0](https://github.com/labControl4-0) |
| **Versão / Data** | 1.0 — 07/08/2026 |

> Versão Word deste termo, preenchida no **Modelo 4.1 — Termo de Abertura de Projeto** do professor: [`tap-labcontrol-4.0.docx`](../tap-labcontrol-4.0.docx).

---

## 1. Contexto

O **LabControl 4.0** é uma plataforma de monitoramento, telemetria em tempo real e controle de ativos para plantas industriais e laboratórios, alinhada à Indústria 4.0. A solução integra sensores (simulados via MQTT), uma API central, um dashboard web com planta baixa interativa e um aplicativo móvel para o chão de fábrica.

O projeto teve uma fase anterior no **PI-III (25/02/2026 a 18/06/2026)**, que entregou o MVP: API em .NET 9, interface web em React, telas de autenticação no mobile, stack IoT em Docker, o documento SAGA, a Sprint Review 1 (30/03/2026) e a arquitetura de referência na AWS (13/04/2026). A Retrospectiva da Sprint 1 apontou integração tardia entre frentes e falta de validação prática.

Este termo autoriza a fase de **continuidade e consolidação no PI-IV**, de **03/08/2026 a 11/12/2026** (19 semanas, sprints de 2 semanas).

## 2. Justificativa (problema de negócio)

| Situação atual (processo manual) | Impacto |
|---|---|
| Falhas percebidas por inspeção visual periódica | MTTA (tempo médio de reconhecimento) de 18 a 25 minutos |
| Localização do ativo com falha por procura física no galpão | 6 a 10 minutos por ocorrência |
| Apontamentos de manutenção em fichas de papel | ~40 min/dia por operador e apenas 72% de acerto |
| Áreas sem Wi-Fi | Impossibilidade de registro digital no local |
| Ausência de visão consolidada | Sem histórico de consumo energético, temperatura e status das máquinas |

A plataforma reduz o tempo de resposta a anomalias, digitaliza os registros (inclusive offline) e entrega dados para decisão gerencial, com segurança validada.

## 3. Objetivos

**Objetivo geral:** consolidar e entregar, até 11/12/2026, a plataforma LabControl 4.0 integrada ponta a ponta (IoT → API → Web/Mobile), com governança de TI, segurança validada por pentest e validação com usuários, reduzindo o tempo de reconhecimento de falhas para menos de 2 minutos.

**Objetivos específicos (SMART):**

| ID | Objetivo | Indicador / meta | Prazo |
|---|---|---|---|
| OE1 | Integrar a telemetria MQTT (Mosquitto/Node-RED) à API .NET 9 + PostgreSQL | Alertas exibidos em até 5 s | 02/10/2026 (M3) |
| OE2 | Entregar o app mobile Expo com SecureStore, fila offline SQLite e sincronização idempotente | Apontamento offline sincronizado sem perda nem duplicação | 30/10/2026 |
| OE3 | Entregar o dashboard web e a planta baixa interativa em tempo real (React + Vite + Tailwind/shadcn) | Status das máquinas atualizado na planta | 30/10/2026 |
| OE4 | Executar modelagem STRIDE, DAST (OWASP ZAP) e pentest | 0 vulnerabilidade alta/crítica aberta | 06/11/2026 (M4) |
| OE5 | Validar com usuários | MTTA < 2 min; localização < 1 min; tarefas sem erro > 90% | 20/11/2026 (M5) |

## 4. Resultados esperados

- Plataforma integrada e reproduzível via Docker Compose (IoT, API, Web), com release **v4.0.0**.
- App mobile operando em áreas sem conectividade.
- Plano de governança de TI e relatório de vulnerabilidades/pentest versionados no `labcontrol-docs`.
- Indicadores de negócio medidos com usuários (MTTA, tempo de localização, esforço administrativo, taxa de acerto).
- Relatório final consolidado e apresentação para a banca (08/12/2026).

## 5. Escopo resumido

**Dentro do escopo (8 pacotes da EAP):** 1.1 Gestão de Projetos · 1.2 Governança de TI · 1.3 Cibersegurança e Pentest · 1.4 Backend & APIs · 1.5 Frontend Web · 1.6 Mobile · 1.7 IoT & MQTT · 1.8 Negócio, Validação e Entrega.

**Fora do escopo:**
1. Hardware de sensores em produção real (telemetria por simuladores Docker; kit ESP32 apenas para a bancada da banca).
2. Alta disponibilidade multi-região.
3. Migração de dados reais de clientes (somente dados sintéticos / `dump.sql`).
4. Publicação nas lojas Apple/Google (build de desenvolvimento Expo).
5. Corte total da API para Spring Boot (estratégia mapeada em BE-01; corte no 5º semestre — DEBT-01).
6. Realidade aumentada e chat com IA avançado (backlog P2).

Detalhamento: [03-escopo-e-eap.md](03-escopo-e-eap.md).

## 6. Premissas

1. Cada integrante dedica **10 h/semana** durante 19 semanas (190 h por pessoa; 950 h no total).
2. O código e os artefatos do PI-III estão disponíveis e funcionais como ponto de partida.
3. Ferramentas gratuitas/educacionais permanecem disponíveis (GitHub Education, Figma Education, Expo, OWASP ZAP, Node-RED).
4. Os laboratórios do SENAI disponibilizam rede e projetor para a demonstração da banca.
5. Operadores e um supervisor de manutenção estarão disponíveis para a sessão de validação (13/11/2026), com participação anônima (LGPD).

## 7. Restrições

1. **Prazo fixo:** encerramento em 11/12/2026, banca em 08/12/2026 (calendário acadêmico).
2. **Equipe fixa:** 5 integrantes, sem possibilidade de contratação.
3. **Orçamento:** linha de base de R$ 47.850,00 e orçamento total de R$ 52.635,00 (com 10% de contingência). O desembolso efetivo limita-se aos itens não-pessoais (R$ 2.250,00).
4. **Tecnológica:** manter a stack existente (.NET 9, PostgreSQL, React, Expo, Mosquitto).
5. **Governança:** nenhum commit direto na `main`; todo código entra por Pull Request revisado.

## 8. Marcos principais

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

## 9. Riscos iniciais (alto nível)

| ID | Risco | Exposição (P×I) |
|---|---|---|
| R01 | Dependência entre frentes atrasar a integração API↔Web↔Mobile | 16 (Alto) |
| R02 | Vulnerabilidade crítica no pentest (BOLA/IDOR, sem rate limit) | 15 (Alto) |
| R03 | Rede instável do laboratório comprometer a demonstração na banca | 15 (Alto) |
| R04 | Indisponibilidade de integrante (trabalho/estágio) | 12 (Médio) |
| R05 | Segredos versionados (`.env`) expondo credenciais | 12 (Médio) |
| R06 | Aumento de escopo (AR, chat IA) | 12 (Médio) |

O registro completo (11 riscos) está no plano de riscos da Avaliação 2.

## 10. Visão geral do gerenciamento do projeto

| Aspecto | Abordagem adotada |
|---|---|
| Ciclo de vida | Híbrido: planejamento preditivo (TAP, EAP, cronograma, custos, riscos) com execução ágil (Scrum + Kanban, sprints de 2 semanas) |
| Ferramenta de controle | GitHub Projects 3 da organização `labControl4-0` (Kanban multi-repositório, WIP 5 em *In Progress* e 3 em *In Review*) |
| Ritos | Kick-off, check-in diário assíncrono, Weekly Sync (45 min), Sprint Review + Retrospectiva quinzenal |
| Qualidade | Definition of Ready/Done, PR revisado em até 24 h, CI no GitHub Actions, Conventional Commits |
| Mudanças | Solicitação via issue, análise de impacto pelo GP e decisão em três níveis (ver Avaliação 2) |
| Desempenho | SPI/CPI (valor agregado), burndown, % da EAP concluída, riscos abertos |
| Comunicação | Plano em [02-partes-interessadas-comunicacao.md](02-partes-interessadas-comunicacao.md) |

## 11. Equipe e autoridade do Gerente do Projeto

| Integrante | Papel |
|---|---|
| **Victor Hugo Geroto Toledo** | Gerente do Projeto / Scrum Master |
| Giovani Miamoto | Analista de Governança e Segurança |
| Luciano Junior | Tech Lead Backend & IoT |
| José Eduardo | Desenvolvedor Mobile |
| Tobias Perasi | Desenvolvedor Frontend Web / UX |

**Patrocinador:** Coordenação do curso de ADS / Banca docente do PI-IV. **Orientador de GP:** Prof. Me. Deivison Takatu.

**Autoridade do Gerente do Projeto (Victor Hugo Geroto Toledo):**
- Priorizar o backlog e redistribuir tarefas entre integrantes, respeitando os limites de WIP.
- Aprovar mudanças de Nível 1 e 2 (operacionais e de arquitetura) que não alterem marcos nem orçamento.
- Autorizar despesas não-pessoais previstas na linha de base; o uso da reserva de contingência exige consenso da equipe.
- Encaminhar mudanças de Nível 3 (escopo, marcos, exclusão de pacotes) para decisão da equipe com o orientador.

## 12. Aprovações

| Nome | Função | Data | Assinatura |
|---|---|---|---|
| Victor Hugo Geroto Toledo | Gerente do Projeto (elaborado por) | 07/08/2026 | |
| Prof. Me. Deivison Takatu | Orientador — Gestão de Projetos | 07/08/2026 | |
| Banca docente do PI-IV | Patrocinador | 07/08/2026 | |
