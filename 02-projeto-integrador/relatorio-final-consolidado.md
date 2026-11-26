> **Versão oficial:** o relatório final no template do professor (Word) está em [`relatorio-final-labcontrol-4.0.docx`](relatorio-final-labcontrol-4.0.docx), nesta mesma pasta. Este arquivo é a versão em Markdown, para leitura no GitHub.

# CENTRO UNIVERSITÁRIO SENAI SÃO PAULO — UniSENAI-SP
## CAMPUS SOROCABA — SANTA ROSÁLIA
### TECNOLOGIA EM ANÁLISE E DESENVOLVIMENTO DE SISTEMAS

# LABCONTROL 4.0: PLANEJAMENTO E GERENCIAMENTO DE UMA PLATAFORMA DE MONITORAMENTO INDUSTRIAL INTELIGENTE

**Relatório Final do Projeto Integrador IV — Gestão de Projetos**

| | |
|---|---|
| **Autor** | Victor Hugo Geroto Toledo |
| **Turma** | TADS4 |
| **Equipe** | Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi |
| **Orientador** | Prof. Me. Deivison Takatu |
| **Repositórios do projeto** | https://github.com/labControl4-0 |

**SOROCABA — SP**
**2026**

---

## RESUMO

Este relatório apresenta o planejamento integrado do LabControl 4.0, plataforma de monitoramento industrial baseada em IoT desenvolvida no Projeto Integrador IV do curso de Análise e Desenvolvimento de Sistemas do UniSENAI-SP, Campus Sorocaba. O projeto consolida uma solução que coleta telemetria de máquinas via MQTT, processa os dados em uma API .NET 9 com PostgreSQL e os apresenta em uma planta baixa web interativa e em um aplicativo móvel com funcionamento offline. Com base no PMBOK, foram elaborados o termo de abertura, o registro das partes interessadas, o plano de comunicação, a declaração de escopo com EAP de 8 pacotes, o cronograma de 19 semanas, o orçamento (linha de base de R$ 47.850,00), os planos de qualidade e de riscos e os mecanismos de monitoramento, controle e encerramento. Na validação com usuários, o tempo médio de reconhecimento de falhas caiu de 18 a 25 minutos para 1 minuto e 12 segundos, e o pentest foi encerrado sem vulnerabilidades altas abertas.

**Palavras-chave:** Gestão de Projetos; PMBOK; Indústria 4.0; IoT; Monitoramento Industrial.

---

## 1. INTRODUÇÃO

Em plantas industriais e laboratórios, falhas de máquinas costumam ser percebidas por inspeção visual periódica, a localização dos equipamentos é feita por procura física e os apontamentos de manutenção são registrados em papel. Esse cenário gera atrasos de resposta, perda de dados e baixa visibilidade de consumo energético e de condições operacionais.

O LabControl 4.0 nasceu no PI-III (fevereiro a junho de 2026), que entregou um MVP com API, interface web, telas mobile e stack IoT. O Projeto Integrador IV, objeto deste relatório, é a fase de **continuidade e consolidação**: integrar as frentes ponta a ponta, formalizar a governança, validar a segurança e medir o valor com usuários reais.

**Objetivo geral:** consolidar e entregar, até 11/12/2026, a plataforma LabControl 4.0 integrada ponta a ponta (IoT → API → Web/Mobile), com governança de TI, segurança validada por pentest e validação com usuários, reduzindo o tempo de reconhecimento de falhas para menos de 2 minutos.

**Metodologia:** abordagem híbrida, com planejamento preditivo (PMBOK: TAP, EAP, cronograma, custos, riscos) e execução ágil (Scrum com sprints de 2 semanas e Kanban no GitHub Projects 3).

## 2. CARACTERIZAÇÃO DO PROJETO

| Item | Descrição |
|---|---|
| Período | 03/08/2026 a 11/12/2026 (19 semanas) |
| Patrocinador | Coordenação do curso de ADS / Banca docente do PI-IV |
| Gerente do Projeto | Victor Hugo Geroto Toledo |
| Usuários | Operadores industriais e supervisor de manutenção |
| API | ASP.NET Core .NET 9, EF Core + PostgreSQL, JWT, Swagger, MQTTnet |
| Web | React 18 + Vite + TypeScript + Tailwind + shadcn/ui, Playwright |
| Mobile | Expo 54 / React Native 0.81, SecureStore, SQLite offline |
| IoT | Docker Compose com Mosquitto, Node-RED e publicador Python |
| Governança | GitHub Actions, branch protection, Conventional Commits, PR review ≤ 24 h |

## 3. TERMO DE ABERTURA E INTEGRAÇÃO

Detalhamento: [01-termo-de-abertura-tap.md](avaliacao-1-planejamento-inicial/01-termo-de-abertura-tap.md).

**Objetivos específicos (SMART):**
1. **OE1:** integrar a telemetria MQTT à API com alertas exibidos em até 5 s, até 02/10/2026.
2. **OE2:** entregar o app mobile com SecureStore, fila offline SQLite e sincronização idempotente, até 30/10/2026.
3. **OE3:** entregar o dashboard web e a planta baixa interativa em tempo real, até 30/10/2026.
4. **OE4:** executar STRIDE, DAST e pentest, encerrando com 0 vulnerabilidade alta/crítica aberta, até 06/11/2026.
5. **OE5:** validar com usuários o MTTA < 2 min, a localização < 1 min e o acerto > 90%, até 20/11/2026.

**Premissas:** dedicação de 10 h/semana por integrante; telemetria simulada; ferramentas gratuitas ou educacionais.

**Restrições:** calendário acadêmico (banca em 08/12/2026); equipe de 5 pessoas; sem hardware em produção.

**Integração:** a integração entre áreas é feita pelo ciclo quinzenal de sprint, pelo checkpoint de riscos e custos e pelo controle integrado de mudanças em três níveis.

## 4. PARTES INTERESSADAS E COMUNICAÇÃO

Detalhamento: [02-partes-interessadas-comunicacao.md](avaliacao-1-planejamento-inicial/02-partes-interessadas-comunicacao.md).

| Quadrante | Partes interessadas |
|---|---|
| Gerenciar com atenção | Banca docente do PI-IV; Prof. Me. Deivison Takatu; equipe do projeto; supervisor de manutenção |
| Manter satisfeito | Coordenação do curso de ADS; docente de Segurança; TI dos laboratórios SENAI |
| Manter informado | Operadores industriais; turma do 5º semestre (futuros mantenedores) |
| Monitorar | Fornecedores de serviço (AWS, GitHub, Expo) |

**Comunicação:**
- kick-off (07/08);
- check-in diário no Kanban;
- Weekly Sync semanal de 45 min;
- Sprint Review e Retrospectiva quinzenais;
- relatório de status quinzenal ao orientador;
- revisão de PR contínua (SLA de 24 h);
- sessão de validação com usuários (13/11);
- entrega do relatório (27/11);
- banca (08/12).

## 5. GERENCIAMENTO DO ESCOPO E EAP

Detalhamento: [03-escopo-e-eap.md](avaliacao-1-planejamento-inicial/03-escopo-e-eap.md).

```mermaid
flowchart TD
    P[LabControl 4.0 - PI-IV] --> GP[1.1 Gestão de Projetos]
    P --> GOV[1.2 Governança de TI]
    P --> SEC[1.3 Cibersegurança e Pentest]
    P --> BE[1.4 Backend & APIs]
    P --> WEB[1.5 Frontend Web]
    P --> MOB[1.6 Mobile]
    P --> IOT[1.7 IoT & MQTT]
    P --> NEG[1.8 Negócio, Validação e Entrega]
```

**Exclusões de escopo:**
- hardware de sensores em produção real;
- alta disponibilidade multi-região;
- migração de dados reais;
- publicação nas lojas de aplicativos;
- corte total da API para Spring Boot;
- realidade aumentada e chat com IA avançado.

## 6. CRONOGRAMA, RECURSOS E RESPONSABILIDADES

Detalhamento: [04-cronograma-recursos-raci.md](avaliacao-1-planejamento-inicial/04-cronograma-recursos-raci.md).

| Fase | Período |
|---|---|
| F1 Iniciação e Planejamento | 03/08 – 21/08/2026 |
| F2 Desenvolvimento e Integração (Sprints 2 a 6) | 24/08 – 30/10/2026 |
| F3 Governança e Segurança (paralela) | 05/10 – 06/11/2026 |
| F4 Homologação e Validação com Usuários | 02/11 – 20/11/2026 |
| F5 Encerramento e Banca | 23/11 – 11/12/2026 |

**Marcos:**
- M1 TAP aprovado (07/08);
- M2 escopo/EAP em linha de base (21/08);
- M3 MVP integrado (02/10);
- M4 pentest e correções concluídos (06/11);
- M5 validação com usuários (20/11);
- M6 release v4.0.0 e relatório (27/11);
- M7 banca (08/12);
- M8 encerramento (11/12).

| Integrante | Papel |
|---|---|
| Victor Hugo Geroto Toledo | Gerente do Projeto / Scrum Master |
| Giovani Miamoto | Analista de Governança e Segurança |
| Luciano Junior | Tech Lead Backend & IoT |
| José Eduardo | Desenvolvedor Mobile |
| Tobias Perasi | Desenvolvedor Frontend Web / UX |

## 7. CUSTOS E ORÇAMENTO

Detalhamento: [01-custos-e-orcamento.md](avaliacao-2-planejamento-complementar/01-custos-e-orcamento.md).

| Componente | Valor (R$) |
|---|---:|
| Pessoal (950 h, custo de oportunidade) | 45.600,00 |
| Não-pessoal (AWS, domínio, kit ESP32, validação, banca) | 2.250,00 |
| **Linha de base (BAC)** | **47.850,00** |
| Reserva de contingência (10%) | 4.785,00 |
| **Orçamento total** | **52.635,00** |

**EVM em 20/11/2026:**
- PV = R$ 40.194,00;
- EV = R$ 39.237,00;
- AC = R$ 38.900,00;
- CPI = 1,01 e SPI = 0,98;
- EAC = R$ 47.376,00.

## 8. QUALIDADE E CRITÉRIOS DE ACEITAÇÃO

Detalhamento: [02-qualidade-e-criterios-aceite.md](avaliacao-2-planejamento-complementar/02-qualidade-e-criterios-aceite.md).

**Padrões:** ISO/IEC 25010, OWASP Top 10/ASVS, LGPD, DoR/DoD e Conventional Commits.

| Indicador | Meta | Resultado |
|---|---|---|
| MTTA | < 2 min | 1 min 12 s |
| Localização do ativo | < 1 min | 38 s |
| Esforço administrativo | < 10 min/dia | 5 min/dia |
| Tarefas sem erro | > 90% | 96% |
| Vulnerabilidades altas abertas | 0 | 0 |

## 9. GERENCIAMENTO DOS RISCOS

Detalhamento: [03-gerenciamento-de-riscos.md](avaliacao-2-planejamento-complementar/03-gerenciamento-de-riscos.md).

Foram registrados 11 riscos, com probabilidade e impacto em escala de 1 a 5. Os de maior exposição:

| Risco | Exposição | Resposta principal |
|---|---|---|
| R01 Atraso na integração entre frentes | 16 | Contrato OpenAPI congelado e mocks |
| R02 Vulnerabilidade crítica no pentest | 15 | STRIDE antecipado e autorização por recurso |
| R03 Rede instável na banca | 15 | Stack local offline e vídeo de backup |

Dois riscos ocorreram e foram tratados:
- **R02:** BOLA/IDOR e falta de rate limit, corrigidos e retestados (HTTP 403 e 429).
- **R05:** `.env` versionado, com rotação de credenciais e secret scanning no CI.

A reserva de contingência não foi acionada.

## 10. MONITORAMENTO, CONTROLE E ENCERRAMENTO

Detalhamento: [04-monitoramento-controle-encerramento.md](avaliacao-2-planejamento-complementar/04-monitoramento-controle-encerramento.md).

- **Indicadores:** SPI, CPI, % da EAP, burndown, throughput, lead time, riscos abertos e métricas de qualidade.
- **Frequência:** check-in diário, Weekly Sync semanal e checkpoint de EVM e riscos quinzenal.
- **Mudanças:** controladas em três níveis (operacional, arquitetura, escopo/prazo/custo).
- **Encerramento:** release v4.0.0, banca e termo de encerramento em 11/12/2026, com débitos técnicos DEBT-01 a DEBT-04 repassados ao 5º semestre.

Apresentação final: [05-apresentacao-final-projeto.md](avaliacao-2-planejamento-complementar/05-apresentacao-final-projeto.md).

## 11. CONSIDERAÇÕES FINAIS

O planejamento integrado permitiu conduzir o LabControl 4.0 com previsibilidade (CPI 1,01; SPI 0,98) e com resultados de negócio mensuráveis: redução de cerca de 94% no tempo de reconhecimento de falhas e aumento da taxa de acerto de 72% para 96%.

As principais lições aprendidas foram:
- automatizar a governança com CI desde o início;
- modelar ameaças antes de codar;
- tratar o funcionamento offline como requisito primário;
- congelar cedo o contrato da API;
- limitar o trabalho em andamento.

Para o 5º semestre, recomenda-se concluir a migração para Spring Boot, adotar mTLS no MQTT, ampliar os testes E2E e implementar o modo de alto contraste.

## REFERÊNCIAS

- CARVALHO, Fábio Câmara Araújo de. **Gestão de projetos**. 2. ed. São Paulo: Pearson, 2018.
- PROJECT MANAGEMENT INSTITUTE. **Um guia do conhecimento em gerenciamento de projetos (Guia PMBOK)**. 6. ed. Newtown Square: PMI, 2017.
- SCHWABER, Ken; SUTHERLAND, Jeff. **O Guia do Scrum**. 2020.
- SOUZA, Carla Patricia da Silva. **Gestão de projetos**. Curitiba: Contentus, 2020.
- ASSOCIAÇÃO BRASILEIRA DE NORMAS TÉCNICAS. **NBR ISO/IEC 25010**: engenharia de sistemas e software — requisitos e avaliação da qualidade. Rio de Janeiro: ABNT, 2011.
- OWASP FOUNDATION. **OWASP Top 10**. Disponível em: https://owasp.org/www-project-top-ten/. Acesso em: 26 nov. 2026.
- BRASIL. **Lei nº 13.709, de 14 de agosto de 2018**. Lei Geral de Proteção de Dados Pessoais (LGPD).
- LABCONTROL 4.0. **Documentação oficial do projeto**. Disponível em: https://github.com/labControl4-0/labcontrol-docs. Acesso em: 26 nov. 2026.
