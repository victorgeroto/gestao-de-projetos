# Monitoramento, Controle e Encerramento — LabControl 4.0

- **Projeto:** LabControl 4.0 — Plataforma de Monitoramento Industrial Inteligente (IoT)
- **Disciplina:** Gestão de Projetos — Projeto Integrador IV (Avaliação 2)
- **Curso / Turma:** Tecnologia em Análise e Desenvolvimento de Sistemas — TADS4
- **Autor:** Victor Hugo Geroto Toledo (Gerente do Projeto)
- **Equipe:** Victor Hugo Geroto Toledo, Giovani Miamoto, Luciano Junior, José Eduardo, Tobias Perasi
- **Orientador:** Prof. Me. Deivison Takatu

---

## 1. Indicadores de acompanhamento

| Dimensão | Indicador | Fórmula / fonte | Meta | Valor em 20/11/2026 |
|---|---|---|---|---|
| Prazo | SPI | EV / PV | ≥ 0,95 | 0,98 |
| Custo | CPI | EV / AC | ≥ 0,95 | 1,01 |
| Escopo | % da EAP concluída | Cards *Done* / total (GitHub Projects 3) | 84% planejado | 82% |
| Prazo | Burndown da sprint | Pontos restantes por dia | Tendência até zero no fim da sprint | Dentro da faixa |
| Fluxo | Throughput | Cards concluídos por semana | ≥ 6 | 7 (média) |
| Fluxo | Lead time | Dias entre *Ready for Dev* e *Done* | ≤ 5 dias | 4,2 dias (média) |
| Fluxo | WIP | Cards em *In Progress* / *In Review* | ≤ 5 / ≤ 3 | Respeitado |
| Riscos | Riscos abertos por classe | Registro de riscos | Nenhum alto sem resposta | 1 alto ativo (R03) com resposta |
| Qualidade | CI verde na `main` | GitHub Actions | 100% | 100% |
| Qualidade | Revisão de PR | Tempo até a aprovação | ≤ 24 h | Dentro do SLA |
| Qualidade | Vulnerabilidades altas abertas | Relatório de pentest | 0 | 0 |
| Valor | MTTA / localização / acerto | Validação com usuários | < 2 min / < 1 min / > 90% | 1 min 12 s / 38 s / 96% |

## 2. Frequência de monitoramento

| Evento | Frequência | O que é verificado | Responsável |
|---|---|---|---|
| Check-in assíncrono no Kanban | Diário | Status dos cards, bloqueios, WIP | Cada integrante |
| Weekly Sync (45 min) | Semanal | Burndown, throughput, impedimentos, replanejamento | Victor Hugo Geroto Toledo |
| Checkpoint de riscos e custos (EVM) | Quinzenal | SPI, CPI, registro de riscos, reserva | Victor Hugo Geroto Toledo |
| Sprint Review + Retrospectiva | Quinzenal | Entregas vs critérios de aceite; melhorias de processo | Equipe |
| Relatório de status ao orientador | Quinzenal | Indicadores consolidados, marcos, riscos altos, mudanças | Victor Hugo Geroto Toledo |
| Revisão de marcos (M1 a M8) | Em cada marco | Cumprimento da data e dos critérios | Equipe + orientador |

## 3. Tratamento de desvios

| Tipo de desvio | Tolerância | Ação corretiva |
|---|---|---|
| **Escopo** | Nenhum item fora da EAP sem aprovação | Pedido vira solicitação de mudança; sem aprovação, vai para o backlog P2. |
| **Prazo** | SPI ≥ 0,95 ou marco atrasado até 3 dias | Abaixo disso: replanejar a sprint, aplicar *fast tracking* em atividades paralelas, redistribuir cards ou retirar itens P2. |
| **Custo** | CPI ≥ 0,95; gasto AWS ≤ R$ 250/mês | Abaixo disso: revisar horas por pacote, desligar recursos de nuvem e usar a reserva com aprovação. |
| **Qualidade** | 0 vulnerabilidade alta; CI verde; critérios de aceite atendidos | Não conformidade aberta como issue P0/P1, correção, reteste e lição registrada. |

## 4. Controle integrado de mudanças

Toda alteração na linha de base (escopo, cronograma, custo ou arquitetura) segue o fluxo abaixo.

```mermaid
flowchart LR
    A[Solicitação de mudança<br/>issue 'tipo: mudança'] --> B[Análise de impacto<br/>escopo, prazo, custo, risco, qualidade]
    B --> C{Nível de decisão}
    C -->|Nível 1 - operacional| D[Desenvolvedor responsável<br/>validação no code review]
    C -->|Nível 2 - arquitetura| E[2 aprovações no PR<br/>frentes envolvidas]
    C -->|Nível 3 - escopo/prazo| F[Equipe + Prof. Deivison Takatu]
    D --> G[Implementar e atualizar<br/>EAP, cronograma e orçamento]
    E --> G
    F -->|Aprovada| G
    F -->|Rejeitada| H[Backlog P2 / registro da decisão]
```

| Nível | Exemplos | Quem aprova | Registro |
|---|---|---|---|
| 1 — Operacional | Biblioteca utilitária, ajuste de layout, refatoração interna | Desenvolvedor responsável + revisor do PR | PR |
| 2 — Arquitetura | Contrato de API, esquema do banco, payload MQTT, estratégia de sincronização | 2 aprovações de PR das frentes afetadas | Issue + PR |
| 3 — Escopo / prazo / custo | Incluir ou remover pacote da EAP, mudar marcos, usar a reserva | Consenso da equipe e alinhamento com o orientador | Issue + ata da Weekly + atualização da linha de base |

Mudanças emergenciais de segurança seguem como hotfix com revisão imediata e são registradas depois, como ocorreu nas correções do pentest.

**Mudanças registradas no PI-IV:**
1. Inclusão de rate limiting e autorização por setor após o pentest (Nível 2, emergencial).
2. Realidade aumentada e chat com IA avançado mantidos fora do escopo (Nível 3, rejeitada para o semestre).
3. Corte total para Spring Boot adiado para o 5º semestre (Nível 3, aprovada como DEBT-01).

## 5. Aceite das entregas e encerramento

### 5.1 Aceite

1. Cada entrega é verificada contra os critérios de aceite do documento de qualidade.
2. Evidências (PR, relatório de testes, vídeo ou PDF) são anexadas à issue correspondente.
3. O Gerente do Projeto faz o aceite interno; a homologação integrada (M5, 20/11) faz o aceite do conjunto.
4. O aceite final é dado pela banca docente do PI-IV (M7, 08/12/2026).

### 5.2 Processo de encerramento

| Passo | Data prevista | Responsável |
|---|---|---|
| Release v4.0.0 com manifesto de versões e entrega do relatório final | 27/11/2026 (M6) | Victor Hugo Geroto Toledo / Giovani Miamoto |
| Ensaio geral da demonstração | 01/12/2026 | Equipe |
| Banca final | 08/12/2026 (M7) | Equipe |
| Termo de encerramento, lições aprendidas e repasse dos débitos técnicos | 11/12/2026 (M8) | Victor Hugo Geroto Toledo |
| Arquivamento: repositórios congelados com tag v4.0.0 e Kanban fechado | 11/12/2026 | Giovani Miamoto |

### 5.3 Termo de encerramento (modelo)

| Campo | Conteúdo |
|---|---|
| Projeto | LabControl 4.0 — Projeto Integrador IV |
| Período | 03/08/2026 a 11/12/2026 |
| Gerente do Projeto | Victor Hugo Geroto Toledo |
| Objetivos atingidos | OE1 a OE5 atendidos (MTTA 1 min 12 s; 0 vulnerabilidade alta; integração ponta a ponta) |
| Desempenho | CPI 1,01; SPI 0,98 (em 20/11/2026); reserva de contingência não utilizada |
| Pendências | DEBT-01 a DEBT-04 repassados ao 5º semestre |
| Aceite | Banca docente do PI-IV — 08/12/2026 |
| Assinaturas | Equipe do projeto e Prof. Me. Deivison Takatu |

## 6. Lições aprendidas

| # | Lição | Recomendação |
|---|---|---|
| 1 | A governança automatizada (CI) substitui a revisão manual e torna cada commit auditável. | Criar o pipeline de CI na primeira sprint de qualquer projeto. |
| 2 | O pentest em ambiente próprio revelou falhas (BOLA/IDOR) que testes unitários não pegam. | Fazer a modelagem STRIDE antes de codar e incluir testes de autorização. |
| 3 | Offline-first é requisito primário na indústria, não opcional. | Tratar a conectividade como restrição desde a concepção. |
| 4 | Contrato de API congelado cedo evita retrabalho entre frentes (lição da Retrospectiva da Sprint 1 do PI-III). | Definir o OpenAPI antes do desenvolvimento das interfaces. |
| 5 | Limitar o WIP e manter a Weekly curta melhorou a previsibilidade (SPI 0,98). | Manter limites de WIP explícitos no quadro. |

## 7. Débitos técnicos e recomendações para o 5º semestre

| ID | Débito | Responsável | Prioridade | Recomendação |
|---|---|---|---|---|
| DEBT-01 | Corte total da API para Spring Boot | Luciano Junior | Alta | Manter testes de contrato (Swagger) durante a migração. |
| DEBT-02 | mTLS no tráfego MQTT | Luciano Junior | Média | Emitir certificados X.509 quando houver hardware físico. |
| DEBT-03 | Ampliar testes E2E com Playwright | Tobias Perasi | Média | Cobrir drag-and-drop de máquinas na planta baixa. |
| DEBT-04 | Modo de alto contraste | Tobias Perasi | Média | Tema escuro industrial para ambientes com luz intensa. |
