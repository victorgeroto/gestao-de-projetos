# Relatório de Execução das Atividades e Conformidade

**Repositório de destino:** `https://github.com/victorgeroto/gestao-de-projetos`  
**Autor:** Victor Hugo Geroto Toledo (`victorgeroto`) — Turma TADS4  
**Equipe:** Victor Hugo Geroto Toledo, Giovani Miamoto, José Eduardo, Luciano Junior, Tobias Perasi  
**Data:** 26/11/2026  
**Status:** Concluído e publicado  

---

## 1. Resumo da análise do repositório da disciplina

O repositório da disciplina (`https://github.com/deivisontakatu/aula-gestao-projetos`), do Prof. Me. Deivison Takatu no Centro Universitário SENAI São Paulo (UniSENAI-SP, Campus Sorocaba - Santa Rosália), reúne a ementa, as apresentações de aula, as referências e os exercícios práticos de **Gestão de Projetos**.

A análise identificou:
* **Materiais teóricos:** 13 arquivos em Markdown, da introdução ao PMBOK até as áreas de conhecimento (integração, escopo, tempo, custos, qualidade, recursos, comunicações, riscos, aquisições e partes interessadas).
* **Aulas e referências:** 8 apresentações em PDF, cada uma com atividade final, e referências (Scrum Guide 2020, PMBOK e apostilas SENAI).
* **Modelos oficiais:** Termo de Abertura (`Modelo - 4.1`, .docx), EAP (`Modelo - 5.1`), cronograma (`Modelo - 6.1`) e `Template - Relatório Final.docx`.
* **Avaliações:** na pasta `Atividade/`:
  1. `Atividade/Desafio de Gestão.md` — Desafio de Portfólio e Programas, estudo de caso MetalTech S.A. (10,0 pontos).
  2. `Atividade/Projeto.md` — Projeto Integrador em duas avaliações de 5,0 pontos, aplicado ao projeto real do grupo: **LabControl 4.0** ([github.com/labControl4-0](https://github.com/labControl4-0)).

---

## 2. Relação das atividades

| Código | Atividade | Origem | Requisitos |
|:---:|---|---|---|
| **ATIV-01** | Desafio de Gestão de Portfólio MetalTech S.A. | `Atividade/Desafio de Gestão.md` | Analisar 8 projetos (P1 a P8), estruturar programas, respeitar o orçamento de R$ 2,5M, nivelar recursos, criar roadmap de 12 meses e um slide executivo com pitch de 3 minutos. |
| **ATIV-02** | Avaliação 1 — Definição e Planejamento Inicial (LabControl 4.0) | `Atividade/Projeto.md` (Parte 1) | TAP, partes interessadas, plano de comunicação, escopo, EAP, critérios de aceitação, cronograma, recursos e RACI (5,0 pontos). |
| **ATIV-03** | Avaliação 2 — Planejamento Complementar e Entrega Final (LabControl 4.0) | `Atividade/Projeto.md` (Parte 2) | Custos e orçamento, qualidade, riscos, monitoramento e controle, encerramento e apresentação final (5,0 pontos). |
| **ATIV-04** | Relatório final consolidado (LabControl 4.0) | `Template/Template - Relatório Final.docx` | Relatório preenchido no template oficial do professor, consolidando as duas avaliações. |
| **AULA-01 a 08** | Atividades das aulas | `Aulas/*.pdf` | Resumo da Aula 01, TAPs (PII e FieldOps), EAP, cronograma (≥ 50 itens), orçamento (≥ 30 itens), 7 ferramentas da qualidade, organograma/RACI, plano de comunicação, riscos, aquisições e Poder × Interesse. |

---

## 3. O que foi desenvolvido em cada atividade

### 3.1 Desafio MetalTech S.A.
- **Análise multicritério:** matriz ponderada dos 8 projetos. Seleção de P1, P2, P4, P5 e P6 (R$ 2.100.000,00), com R$ 400.000,00 (16%) de reserva.
- **Programas:** "Excelência Operacional" e "Qualidade 4.0"; P7 e P3 postergados para o Ano 2.
- **Recursos:** disputa por engenheiros de automação e pelo especialista em qualidade resolvida por escalonamento em 4 trimestres.
- **Roadmap e slide:** Gantt em Mermaid e slide executivo com roteiro de 3 minutos.

### 3.2 Avaliação 1 — LabControl 4.0
- **TAP:** contexto (MVP do PI-III → consolidação no PI-IV, de 03/08 a 11/12/2026), justificativa com indicadores do processo manual, 5 objetivos SMART, premissas, restrições, marcos M1–M8 e autoridade do Gerente do Projeto (Victor Hugo Geroto Toledo). Versão Word no Modelo 4.1 do professor.
- **Partes interessadas e comunicação:** 10 partes interessadas, matriz Poder × Interesse nos quatro quadrantes, engajamento atual × desejado, plano de comunicação com 13 eventos e escalonamento em 3 níveis.
- **Escopo e EAP:** 12 requisitos funcionais e 7 não funcionais baseados na stack real (.NET 9, PostgreSQL, MQTT, React, Expo); EAP com 8 pacotes e 60 sub-pacotes rastreáveis no GitHub Projects 3; dicionário, critérios de aceitação, exclusões e fluxo de mudança de escopo.
- **Cronograma e RACI:** 33 atividades com predecessoras e durações em dias úteis, 8 marcos, Gantt, caminho crítico, recursos (950 h de equipe) e matriz RACI.

### 3.3 Avaliação 2 — LabControl 4.0
- **Custos:** linha de base de R$ 47.850,00 (pessoal R$ 45.600,00 + itens não-pessoais R$ 2.250,00), contingência de 10% e orçamento total de R$ 52.635,00. EVM em 20/11/2026: CPI 1,01 e SPI 0,98.
- **Qualidade:** ISO/IEC 25010, OWASP Top 10/ASVS, LGPD e DoD; indicadores validados com usuários (MTTA de 1 min 12 s, localização em 38 s, 96% de tarefas sem erro).
- **Riscos:** 11 riscos em matriz probabilidade × impacto (1 a 5), com estratégias, respostas e donos. R02 (BOLA/IDOR) e R05 (`.env` versionado) ocorreram e foram tratados.
- **Monitoramento e encerramento:** SPI/CPI, burndown, controle de mudanças em 3 níveis, aceite pela banca, lições aprendidas e débitos técnicos (DEBT-01 a 04).
- **Apresentação final:** roteiro de defesa para a banca de 08/12/2026.

### 3.4 Relatório final consolidado
- `02-projeto-integrador/relatorio-final-labcontrol-4.0.docx`: relatório do LabControl 4.0 preenchido no **template oficial do professor**, com capa, folha de rosto, resumo/abstract, listas, sumário e os capítulos de integração, escopo, tempo, custos, qualidade, recursos humanos, comunicações, riscos, aquisições, partes interessadas, resultados e considerações finais. A versão Markdown está em `relatorio-final-consolidado.md`.

### 3.5 Atividades das Aulas 01 a 08
- Resolvidas sobre o Projeto FieldOps em `03-atividades-aulas-fieldops/`. O TAP do PII pedido na Aula 02 é o TAP do LabControl 4.0 (`02-projeto-integrador/`).

---

## 4. Arquivos e finalidades

```text
gestao-de-projetos/
├── README.md                                          # Visão geral, equipe e índice
├── 01-desafio-portfolio/                            # Desafio de Portfólio MetalTech S.A. (estudo de caso do professor)
│   ├── README.md
│   ├── 01-analise-portfolio.md
│   ├── 02-programas-e-governanca.md
│   ├── 03-orcamento-e-recursos.md
│   ├── 04-roadmap-12-meses.md
│   └── 05-slide-executivo-diretoria.md
├── 02-projeto-integrador/                             # Projeto Integrador — LabControl 4.0
│   ├── avaliacao-1-planejamento-inicial/
│   │   ├── 01-termo-de-abertura-tap.md
│   │   ├── 02-partes-interessadas-comunicacao.md
│   │   ├── 03-escopo-e-eap.md
│   │   └── 04-cronograma-recursos-raci.md
│   ├── avaliacao-2-planejamento-complementar/
│   │   ├── 01-custos-e-orcamento.md
│   │   ├── 02-qualidade-e-criterios-aceite.md
│   │   ├── 03-gerenciamento-de-riscos.md
│   │   ├── 04-monitoramento-controle-encerramento.md
│   │   └── 05-apresentacao-final-projeto.md
│   ├── relatorio-final-consolidado.md                 # Relatório final (Markdown)
│   ├── relatorio-final-labcontrol-4.0.docx            # Relatório final no template oficial do professor
│   └── tap-labcontrol-4.0.docx                        # TAP no Modelo 4.1 do professor
├── 03-atividades-aulas-fieldops/                      # Atividades das Aulas 01 a 08 (FieldOps)
└── docs/
    └── relatorio-atividades.md                        # Este relatório
```

---

## 5. Dificuldades e limitações

1. **Recursos especializados no Desafio MetalTech:** só 2 engenheiros de automação e 1 especialista em qualidade. Resolvido com escalonamento em ondas (T1 a T4).
2. **Dados de custo do LabControl 4.0:** por ser um projeto acadêmico, o custo de pessoal foi estimado como custo de oportunidade (hora-equivalente de mercado). As premissas estão explícitas no plano de custos.
3. **Concentração técnica no backend/IoT:** Luciano Junior acumula as duas frentes entre agosto e outubro. Mitigado com reaproveitamento do simulador do PI-III e apoio do Gerente do Projeto nos testes de integração.

---

## 6. Publicação no GitHub

* **Repositório:** `gestao-de-projetos`
* **Conta:** `victorgeroto`
* **Visibilidade:** público
* **URL:** [https://github.com/victorgeroto/gestao-de-projetos](https://github.com/victorgeroto/gestao-de-projetos)
* **Projeto Integrador:** [https://github.com/labControl4-0](https://github.com/labControl4-0)
