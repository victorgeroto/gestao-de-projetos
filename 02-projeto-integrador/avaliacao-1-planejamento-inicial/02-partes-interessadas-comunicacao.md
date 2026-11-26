# Partes Interessadas e Plano de Comunicação — LabControl 4.0

| Campo | Informação |
|---|---|
| **Projeto** | LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT) — PI-IV |
| **Disciplina / Turma** | Gestão de Projetos — TADS4 |
| **Autor** | Victor Hugo Geroto Toledo (Gerente do Projeto) |
| **Equipe** | Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi |
| **Orientador** | Prof. Me. Deivison Takatu |

---

## 1. Registro das partes interessadas

| ID | Parte interessada | Tipo | Papel no projeto | Interesses e expectativas | Poder | Interesse | Quadrante |
|---|---|---|---|---|---|---|---|
| S1 | Banca docente do PI-IV | Interno (acadêmico) | Patrocinador e avaliador final | Integração ponta a ponta funcionando ao vivo, aderência às rubricas, evidências nos repositórios | Alto | Alto | Gerenciar com atenção |
| S2 | Prof. Me. Deivison Takatu | Interno (acadêmico) | Orientador de Gestão de Projetos | Artefatos de GP coerentes (TAP, EAP, cronograma, custos, riscos), justificativa das decisões | Alto | Alto | Gerenciar com atenção |
| S3 | Equipe do projeto (5 integrantes) | Interno | Execução | Escopo claro, carga equilibrada, cumprimento de prazos, qualidade técnica e boa nota | Alto | Alto | Gerenciar com atenção |
| S4 | Supervisor de manutenção | Externo (usuário) | Usuário gestor e validador | Visão consolidada do status das máquinas, tempo de resposta a falhas, histórico de telemetria | Alto | Alto | Gerenciar com atenção |
| S5 | Coordenação do curso de ADS | Interno (institucional) | Patrocinador institucional | Projeto alinhado ao plano de ensino e à imagem do curso | Alto | Baixo | Manter satisfeito |
| S6 | Docente de Segurança / auditoria | Interno (acadêmico) | Avaliador de cibersegurança | Ausência de segredos no código, mitigação de vulnerabilidades, relatório de pentest | Alto | Médio | Manter satisfeito |
| S7 | TI/infraestrutura dos laboratórios SENAI | Interno (institucional) | Fornecedor de rede e ambiente da banca | Uso seguro da rede, sem portas abertas indevidas, agendamento prévio | Alto | Baixo | Manter satisfeito |
| S8 | Operadores industriais | Externo (usuário final) | Usuários do web e do mobile | Interface simples, alertas visíveis, funcionamento offline, uso com luvas | Baixo | Alto | Manter informado |
| S9 | Turma do 5º semestre / futuros mantenedores | Interno | Herdeiros do código | Documentação, débitos técnicos registrados, ambiente reproduzível | Baixo | Médio | Manter informado |
| S10 | Fornecedores de serviço (AWS, GitHub, Expo) | Externo | Provedores de infraestrutura e ferramentas | Uso conforme termos de serviço | Baixo | Baixo | Monitorar |

## 2. Matriz Poder × Interesse

```mermaid
quadrantChart
    title Matriz Poder x Interesse - LabControl 4.0
    x-axis Baixo Interesse --> Alto Interesse
    y-axis Baixo Poder --> Alto Poder
    quadrant-1 Gerenciar com atencao
    quadrant-2 Manter satisfeito
    quadrant-3 Monitorar
    quadrant-4 Manter informado
    S1 Banca PI-IV: [0.92, 0.95]
    S2 Prof. Deivison: [0.85, 0.88]
    S3 Equipe: [0.95, 0.75]
    S4 Supervisor: [0.78, 0.68]
    S5 Coordenacao: [0.2, 0.85]
    S6 Docente Seguranca: [0.45, 0.78]
    S7 TI Laboratorios: [0.15, 0.65]
    S8 Operadores: [0.85, 0.25]
    S9 5o semestre: [0.58, 0.18]
    S10 Fornecedores: [0.12, 0.12]
```

| Quadrante | Partes interessadas |
|---|---|
| **Gerenciar com atenção** (alto poder, alto interesse) | S1, S2, S3, S4 |
| **Manter satisfeito** (alto poder, interesse baixo/médio) | S5, S6, S7 |
| **Manter informado** (baixo poder, alto/médio interesse) | S8, S9 |
| **Monitorar** (baixo poder, baixo interesse) | S10 |

## 3. Estratégias de engajamento

| Quadrante | Estratégia | Ações concretas |
|---|---|---|
| Gerenciar com atenção | Envolvimento ativo e validação formal | Relatório de status quinzenal ao Prof. Deivison; demonstrações nas Sprint Reviews; supervisor participa da sessão de validação de 13/11; banca recebe release v4.0.0 e roteiro de demonstração antes de 08/12 |
| Manter satisfeito | Comunicação objetiva nos pontos de decisão | Coordenação recebe o resumo no M6; docente de Segurança recebe o relatório de pentest no M4; TI dos laboratórios recebe pedido formal de rede/portas com uma semana de antecedência da banca |
| Manter informado | Transparência e participação no desenho | Operadores participam dos testes de usabilidade (anônimos, com TCLE); a turma do 5º semestre recebe README, manifesto de entrega e lista de débitos técnicos |
| Monitorar | Acompanhamento passivo | Alertas de orçamento da AWS; acompanhamento das mudanças de termos e limites gratuitos (GitHub, Expo) |

**Engajamento atual × desejado (S1–S4, S8):**

| Parte interessada | Atual | Desejado | Ação para fechar a lacuna |
|---|---|---|---|
| Banca do PI-IV | Neutro | Apoiador | Evidências rastreáveis (issues, PRs, CI verde) e demonstração ensaiada |
| Prof. Deivison | Apoiador | Apoiador | Status quinzenal e entrega antecipada dos artefatos |
| Supervisor de manutenção | Desinformado | Apoiador | Convite para a validação e retorno com os indicadores medidos |
| Operadores | Resistente (mudança de rotina) | Neutro/Apoiador | Interface com toque ≥ 48 dp, alto contraste, registro offline |

## 4. Plano de comunicação

| Evento / artefato | Público | Informação | Frequência / momento | Responsável | Canal | Formato |
|---|---|---|---|---|---|---|
| Kick-off | Equipe, Prof. Deivison | TAP, objetivos, papéis, regras de trabalho | Único — 07/08/2026 | Victor Hugo Geroto Toledo | Presencial + Meet | Apresentação e ata em `labcontrol-docs` |
| Check-in assíncrono | Equipe | O que foi feito, próximo passo, bloqueios | Diário | Cada integrante | GitHub Projects 3 (comentário no card) | Texto curto |
| Weekly Sync | Equipe | Quadro Kanban, impedimentos, replanejamento, checkpoint de riscos (quinzenal) | Semanal, 45 min | Victor Hugo Geroto Toledo | Discord / Google Meet | Reunião com ata no README da sprint |
| Sprint Review | Equipe, Prof. Deivison, supervisor (quando possível) | Incremento entregue, demonstração, aceite dos cards | Quinzenal (fim da sprint) | Victor Hugo Geroto Toledo + dono de cada frente | Presencial / Meet | Demonstração + registro em `Sprints/` |
| Retrospectiva | Equipe | Pontos positivos, negativos e ações de melhoria | Quinzenal | Victor Hugo Geroto Toledo | Discord | Quadro de retrospectiva |
| Relatório de status | Prof. Deivison | % da EAP, SPI/CPI, marcos, riscos e mudanças | Quinzenal | Victor Hugo Geroto Toledo | GitHub (issue de status) / Teams | Relatório de uma página |
| Revisão de Pull Request | Equipe | Mudanças de código e documentação | Contínua, SLA de 24 h | Autor do PR + revisor | GitHub Pull Requests | Code review com checklist |
| Alertas urgentes | Equipe | PR bloqueado, quebra da `main`, incidente | Sob demanda | Quem identificar | WhatsApp / Discord | Mensagem curta com link da issue |
| Relatório de pentest | Docente de Segurança, banca | Achados, PoC, correções e reteste | Único — 06/11/2026 (M4) | Giovani Miamoto | `labcontrol-docs` (PDF) | Relatório técnico |
| Sessão de validação | Operadores, supervisor | Cenários de teste, TCLE, resultados | Única — 13/11/2026 | Victor Hugo Geroto Toledo + Tobias Perasi | Presencial | Roteiro + formulário anônimo |
| Relatório final | Prof. Deivison, banca, coordenação | Planejamento consolidado e resultados | Único — 27/11/2026 (M6) | Victor Hugo Geroto Toledo | Repositório + .docx | Relatório no template do professor |
| Banca final | Banca, coordenação | Demonstração ponta a ponta e defesa | Única — 08/12/2026 (M7) | Toda a equipe | Presencial | Apresentação + demonstração ao vivo |
| Termo de encerramento | Prof. Deivison, equipe, 5º semestre | Aceite, lições aprendidas, débitos técnicos | Único — 11/12/2026 (M8) | Victor Hugo Geroto Toledo | `labcontrol-docs` | Documento de encerramento |

**Regra de registro:** toda decisão de escopo, arquitetura ou prazo fica registrada em issue do GitHub. Mensagens em WhatsApp/Discord servem só para avisos e não valem como decisão.

## 5. Escalonamento de problemas

```mermaid
flowchart LR
    N1["Nível 1 — Dupla envolvida<br/>resolver em até 12 h"] -->|não resolvido| N2["Nível 2 — Equipe na Weekly Sync<br/>dono da entrega (A na RACI) desempata"]
    N2 -->|afeta escopo, marco ou orçamento| N3["Nível 3 — Equipe + Prof. Deivison<br/>decisão registrada em issue"]
```

| Nível | Quem decide | Exemplos | Prazo de resposta |
|---|---|---|---|
| 1 | Integrantes envolvidos | Biblioteca utilitária, ajuste de layout, divergência em PR | 12 h |
| 2 | Equipe (GP conduz; o responsável "A" na RACI desempata) | Contrato de API, modelo de dados, payload MQTT, estratégia de sincronização | Até a próxima Weekly Sync |
| 3 | Equipe + orientador | Alteração de marcos, inclusão/exclusão de pacotes da EAP, uso da reserva de contingência | 5 dias úteis |
