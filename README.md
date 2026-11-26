# Gestão de Projetos — Portfólio de Atividades e Projeto Integrador

**Repositório acadêmico da disciplina de Gestão de Projetos**  
**Instituição:** Centro Universitário SENAI São Paulo — UniSENAI-SP (Campus Sorocaba - Santa Rosália)  
**Curso:** Análise e Desenvolvimento de Sistemas (ADS)  
**Turma:** TADS4  
**Aluno:** Victor Hugo Geroto Toledo (`victorgeroto`)  
**Orientador / Docente:** Prof. Me. Deivison Takatu  
**Ano:** 2026  

---

## Equipe

As atividades semanais e o Projeto Integrador foram desenvolvidos em grupo, com a mesma composição durante todo o semestre (conforme a atividade da Aula 01).

| Integrante | Papel no Projeto Integrador (LabControl 4.0) |
|---|---|
| **Victor Hugo Geroto Toledo** — autor deste repositório | Gerente do Projeto / Scrum Master |
| Giovani Miamoto | Analista de Governança e Segurança |
| José Eduardo | Desenvolvedor Mobile |
| Luciano Junior | Tech Lead Backend & IoT |
| Tobias Perasi | Desenvolvedor Frontend Web / UX |

---

## Apresentação do repositório

Este repositório reúne todas as atividades práticas, estudos de caso e avaliações da disciplina de **Gestão de Projetos**, elaboradas a partir das diretrizes, modelos e requisitos do [repositório da disciplina](https://github.com/deivisontakatu/aula-gestao-projetos).

O repositório está organizado em três partes:

1. **Desafio de Gestão de Portfólio e Programas (MetalTech S.A.):** estudo de caso do professor. Inclui análise multicritério de 8 projetos industriais, estruturação de programas, distribuição do orçamento de R$ 2,5 milhões, nivelamento de recursos, roadmap de 12 meses e slide executivo para a diretoria.
2. **Projeto Integrador — LabControl 4.0 (Avaliações 1 e 2):** planejamento integrado do projeto real do grupo no Projeto Integrador IV, desenvolvido na organização [**labControl4-0**](https://github.com/labControl4-0). O LabControl 4.0 é uma plataforma de monitoramento industrial com IoT/MQTT, API .NET 9 + PostgreSQL, dashboard web com planta baixa interativa e app mobile offline-first. Os artefatos cobrem TAP, partes interessadas e comunicação, escopo e EAP, cronograma e RACI, custos e EVM, qualidade, riscos, monitoramento e encerramento. O relatório final foi produzido em Word no template oficial do professor.
3. **Atividades das Aulas 01 a 08 — Projeto FieldOps:** resolução das atividades do final de cada PDF de aula, aplicadas ao Projeto FieldOps (plataforma offline-first de inspeções técnicas em campo). Inclui TAP, EAP, cronograma (56 itens), orçamento (35 itens com PERT), Sete Ferramentas da Qualidade, RACI, plano de comunicação, riscos, aquisições e matriz Poder × Interesse.

---

## Estrutura do repositório

```text
gestao-de-projetos/
│
├── README.md                                              # Visão geral, equipe e índice
│
├── 01-desafio-portfolio/                                # Desafio de Portfólio MetalTech S.A. (estudo de caso do professor)
│   ├── README.md                                          # Visão geral do caso
│   ├── 01-analise-portfolio.md                            # Etapa 1: análise multicritério e priorização (P1 a P8)
│   ├── 02-programas-e-governanca.md                       # Etapa 2: programas e governança
│   ├── 03-orcamento-e-recursos.md                         # Etapas 3 e 4: orçamento (R$ 2,5M) e recursos
│   ├── 04-roadmap-12-meses.md                             # Etapa 5: roadmap trimestral (T1 a T4)
│   └── 05-slide-executivo-diretoria.md                    # Entrega final: slide executivo e roteiro de 3 min
│
├── 02-projeto-integrador/                                 # Projeto Integrador — LabControl 4.0
│   ├── avaliacao-1-planejamento-inicial/                  # Avaliação 1 (5,0 pontos)
│   │   ├── 01-termo-de-abertura-tap.md                    # Termo de Abertura do Projeto
│   │   ├── 02-partes-interessadas-comunicacao.md          # Partes interessadas, Poder × Interesse e plano de comunicação
│   │   ├── 03-escopo-e-eap.md                             # Escopo, requisitos, EAP (8 pacotes) e critérios de aceitação
│   │   └── 04-cronograma-recursos-raci.md                 # Cronograma (03/08 a 11/12/2026), Gantt, recursos e RACI
│   │
│   ├── avaliacao-2-planejamento-complementar/             # Avaliação 2 (5,0 pontos)
│   │   ├── 01-custos-e-orcamento.md                       # Custos, orçamento e EVM
│   │   ├── 02-qualidade-e-criterios-aceite.md             # Qualidade e critérios de aceitação
│   │   ├── 03-gerenciamento-de-riscos.md                  # Registro, matriz P × I e respostas aos riscos
│   │   ├── 04-monitoramento-controle-encerramento.md      # Indicadores, controle de mudanças e encerramento
│   │   └── 05-apresentacao-final-projeto.md               # Apresentação final para a banca
│   │
│   ├── relatorio-final-consolidado.md                     # Relatório final consolidado (versão Markdown)
│   ├── relatorio-final-labcontrol-4.0.docx                # Relatório final em Word, no template oficial do professor
│   ├── relatorio-final-labcontrol-4.0.pdf                 # Mesmo relatório exportado em PDF
│   ├── tap-labcontrol-4.0.docx                            # TAP em Word, no Modelo 4.1 do professor
│   └── tap-labcontrol-4.0.pdf                             # Mesmo TAP exportado em PDF
│
├── 03-atividades-aulas-fieldops/                          # Atividades das Aulas 01 a 08 — Projeto FieldOps
│   ├── README.md                                          # Índice do módulo por aula
│   ├── 01-resumo-aula-01.md                               # Aula 01: resumo — fundamentos de GP e PMBOK
│   ├── 02-tap-fieldops.md                                 # Aula 02: TAP do FieldOps
│   ├── 03-eap-e-requisitos-fieldops.md                    # Aula 03: EAP, dicionário e requisitos
│   ├── 04-cronograma-fieldops-50-itens.md                 # Aula 04: cronograma com 56 itens
│   ├── 05-orcamento-e-qualidade-fieldops.md               # Aula 05: orçamento (35 itens) + 7 ferramentas da qualidade
│   ├── 06-recursos-humanos-e-comunicacao-fieldops.md      # Aula 06: organograma, RACI e plano de comunicação
│   ├── 07-gerenciamento-de-riscos-fieldops.md             # Aula 07: análise de riscos
│   └── 08-aquisicoes-e-stakeholders-fieldops.md           # Aula 08: aquisições e Poder × Interesse
│
├── assets/                                                # Modelos de EAP e cronograma do professor
│
└── docs/
    └── relatorio-atividades.md                            # Relatório de conformidade e rastreabilidade das entregas
```

---

## Resumo das atividades

| Identificador | Atividade | Entregável | Status |
|:---:|---|---|:---:|
| **DESAFIO-01** | Desafio de Portfólio — análise | Classificação estratégica dos 8 projetos da MetalTech S.A. | Concluído |
| **DESAFIO-02** | Estruturação de programas | Programas "Excelência Operacional" e "Qualidade 4.0" | Concluído |
| **DESAFIO-03** | Alocação orçamentária | R$ 2,1M em 5 projetos + R$ 400k de reserva | Concluído |
| **DESAFIO-04** | Alocação de recursos | Nivelamento de engenheiros, analistas e especialistas | Concluído |
| **DESAFIO-05** | Roadmap de 12 meses | Planejamento em 4 trimestres | Concluído |
| **DESAFIO-06** | Slide executivo e pitch | Slide sintético e roteiro de 3 minutos | Concluído |
| **AVAL-01** | Avaliação 1: TAP e integração | TAP do LabControl 4.0: contexto PI-III → PI-IV, 5 objetivos SMART, premissas, restrições, marcos M1–M8 | Concluído |
| **AVAL-02** | Avaliação 1: partes interessadas e comunicação | Registro de 10 partes interessadas, matriz Poder × Interesse, engajamento e plano de comunicação | Concluído |
| **AVAL-03** | Avaliação 1: escopo e EAP | Requisitos RF/RNF da stack real, EAP com 8 pacotes e 60 sub-pacotes rastreáveis no GitHub, critérios de aceitação | Concluído |
| **AVAL-04** | Avaliação 1: cronograma e RACI | 33 atividades e 8 marcos (03/08 a 11/12/2026), Gantt, caminho crítico, recursos e RACI | Concluído |
| **AVAL-05** | Avaliação 2: custos | BAC de R$ 47.850,00, orçamento total de R$ 52.635,00 e EVM (CPI 1,01 / SPI 0,98) | Concluído |
| **AVAL-06** | Avaliação 2: qualidade | ISO/IEC 25010, OWASP, LGPD, DoD e indicadores validados com usuários | Concluído |
| **AVAL-07** | Avaliação 2: riscos | 11 riscos em matriz P × I com respostas e donos | Concluído |
| **AVAL-08** | Avaliação 2: controle e encerramento | Indicadores, controle de mudanças, aceite, lições aprendidas e débitos técnicos | Concluído |
| **REL-FINAL** | Relatório final consolidado | `relatorio-final-labcontrol-4.0.docx`, preenchido no template oficial do professor (`Template - Relatório Final.docx`) | Concluído |
| **AULA-01** | Resumo da Aula 01 | Resumo em Markdown: PMBOK, ciclo de vida, portfólio, programas e estratégia | Concluído |
| **AULA-02** | TAPs (PII e FieldOps) | TAP do FieldOps + TAP do LabControl 4.0 (PII) em Markdown e Word | Concluído |
| **AULA-03** | EAP e requisitos do FieldOps | EAP hierárquica, dicionário e requisitos classificados | Concluído |
| **AULA-04** | Cronograma do FieldOps | 56 atividades, marcos, dependências, Gantt e caminho crítico | Concluído |
| **AULA-05** | Orçamento + qualidade | PERT de 35 itens + Sete Ferramentas da Qualidade | Concluído |
| **AULA-06** | RACI + comunicação | Organograma, matriz RACI e plano de comunicação | Concluído |
| **AULA-07** | Riscos do FieldOps | EAR, matriz 5x5 e 16 riscos com respostas | Concluído |
| **AULA-08** | Aquisições + partes interessadas | Tabela de aquisições e matriz Poder × Interesse | Concluído |

---

## Ferramentas e referências

- **Metodologias:** PMBOK, Scrum e Kanban.
- **Diagramas:** Mermaid (Gantt, fluxogramas, EAP e matrizes).
- **Documentos:** Markdown e Word (templates oficiais da disciplina).
- **Controle de versão:** Git e GitHub.
- **Projeto Integrador:** [github.com/labControl4-0](https://github.com/labControl4-0) — repositórios `labcontrol-docs`, `labcontrol-api`, `labcontrol-web`, `labcontrol-mobile` e `labcontrol-iot`.

---

Trabalho acadêmico da disciplina de **Gestão de Projetos** do curso de **Análise e Desenvolvimento de Sistemas** do **Centro Universitário SENAI São Paulo — UniSENAI-SP, Campus Sorocaba**. Orientador: **Prof. Me. Deivison Takatu**.
